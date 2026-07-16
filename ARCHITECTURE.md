# Architecture Documentation

## System Overview

A social media platform built with a **microservices architecture** using Node.js/Express. The system is designed around domain-driven services that communicate via an API Gateway (synchronous) and RabbitMQ (asynchronous event-driven messaging).

---

## High-Level Architecture Diagram

```
                          ┌─────────────────────┐
                          │      Client App      │
                          └──────────┬───────────┘
                                     │
                                     ▼
                          ┌─────────────────────┐
                          │    API Gateway       │
                          │    (Port 3000)       │
                          │  - JWT Auth          │
                          │  - Rate Limiting     │
                          │  - Request Proxy     │
                          └──┬───┬───┬───┬──────┘
                             │   │   │   │
              ┌──────────────┘   │   │   └──────────────┐
              ▼                  ▼   ▼                  ▼
   ┌──────────────────┐ ┌────────────────┐ ┌────────────────┐ ┌──────────────────┐
   │  User Service    │ │  Post Service  │ │  Media Service │ │  Search Service  │
   │  (Port 3001)     │ │  (Port 3002)   │ │  (Port 3003)  │ │  (Port 3004)     │
   │                  │ │                │ │                │ │                  │
   │  - Register      │ │  - Create Post │ │  - Upload      │ │  - Full-text     │
   │  - Login         │ │  - Get Posts   │ │  - Get Media   │ │    Search        │
   │  - Refresh Token │ │  - Delete Post │ │  - Delete      │ │  - Event-driven  │
   │  - Logout        │ │                │ │    (via event) │ │    Indexing      │
   └────────┬─────────┘ └───────┬────────┘ └───────┬────────┘ └────────┬─────────┘
            │                    │                   │                   │
            ▼                    ▼                   ▼                   ▼
   ┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
   │   MongoDB    │    │   MongoDB    │    │   MongoDB    │    │   MongoDB    │
   │  (users db)  │    │  (posts db)  │    │  (media db)  │    │  (search db) │
   └──────────────┘    └──────────────┘    └──────────────┘    └──────────────┘
                                │                   │                   │
                                ▼                   ▼                   ▼
                       ┌─────────────────────────────────────────────────────┐
                       │              RabbitMQ Message Broker                 │
                       │         Exchange: facebook_events (topic)            │
                       │                                                     │
                       │  Events:                                             │
                       │   • post.created  →  Search Service (index post)    │
                       │   • post.deleted  →  Search Service (remove index)  │
                       │   • post.deleted  →  Media Service (cleanup files)  │
                       └─────────────────────────────────────────────────────┘
                                            │
                       ┌────────────────────┼────────────────────┐
                       ▼                    ▼                    ▼
              ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
              │    Redis     │    │  Cloudinary  │    │   Winston    │
              │              │    │  (CDN/Media  │    │   Logging    │
              │ - Rate Limit │    │   Storage)   │    │              │
              │ - Caching    │    │              │    │ - Console    │
              └──────────────┘    └──────────────┘    │ - File       │
                                                      └──────────────┘
```

---

## Service Details

### 1. API Gateway (Port 3000)

The single entry point for all client requests. Handles cross-cutting concerns before routing to downstream services.

**Responsibilities:**
- JWT token validation (authentication)
- IP-based rate limiting (100 requests / 15 minutes via Redis-backed store)
- Request proxying with path rewriting (`/v1/*` → `/api/*`)
- User identity propagation via `x-user-id` header
- Security headers (Helmet)
- Request/response logging

**Route Mapping:**

| Gateway Route | Target Service | Auth Required |
|---|---|---|
| `/v1/auth/*` | User Service (3001) | ❌ No |
| `/v1/posts/*` | Post Service (3002) | ✅ Yes |
| `/v1/media/*` | Media Service (3003) | ✅ Yes |
| `/v1/search/*` | Search Service (3004) | ✅ Yes |

**Key Dependencies:** `express-http-proxy`, `jsonwebtoken`, `ioredis`, `express-rate-limit`, `rate-limit-redis`

---

### 2. User Service (Port 3001)

Handles user identity, authentication, and token lifecycle.

**Endpoints:**

| Method | Path | Description |
|---|---|---|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | Login with credentials |
| POST | `/api/auth/refresh-token` | Refresh expired access token |
| POST | `/api/auth/logout` | Invalidate refresh token |

**Data Model – User:**
```
{
  username:        String (unique, trimmed)
  email:           String (unique, lowercase, validated)
  password:        String (Argon2 hashed, min 8 chars)
  fullName:        String (required)
  profilePicture:  String (auto-generated avatar URL)
  createdAt:       Date
}
```

**Data Model – RefreshToken:**
```
{
  token:     String (unique, crypto random 64 bytes hex)
  user:      ObjectId → User
  expiresAt: Date (7 days TTL, auto-deleted via MongoDB TTL index)
}
```

**Security:**
- Password hashing with **Argon2** (via pre-save hook)
- JWT access tokens (1 hour expiry)
- Cryptographic refresh tokens (7 day expiry, stored in DB)
- DDoS protection via `rate-limiter-flexible` (100 req/sec per IP)
- Sensitive endpoint rate limiting on `/api/auth/register`
- Input validation with **Joi** schemas

---

### 3. Post Service (Port 3002)

Manages post CRUD operations with caching and event publishing.

**Endpoints:**

| Method | Path | Description |
|---|---|---|
| POST | `/api/posts/create` | Create new post |
| GET | `/api/posts/` | Get all posts (paginated) |
| GET | `/api/posts/:id` | Get single post by ID |
| DELETE | `/api/posts/delete/:id` | Delete own post |

**Data Model – Post:**
```
{
  user:      ObjectId → User (required)
  content:   String (required, min 10 chars)
  mediaIds:  [String] (optional, references media objects)
  createdAt: Date
}
```

**Features:**
- **Redis Caching:** Paginated list results cached for 300s; individual posts cached for 3600s
- **Cache Invalidation:** On create/delete, related cache keys are purged
- **Event Publishing:** Publishes `post.created` and `post.deleted` events to RabbitMQ
- **Authorization:** Users can only delete their own posts (filtered by `user` field + `x-user-id`)
- Input validation with **Joi**

**Published Events:**

| Event | Payload | Consumers |
|---|---|---|
| `post.created` | `{ postId, userId, content, createdAt }` | Search Service |
| `post.deleted` | `{ postId, userId, mediaIds }` | Search Service, Media Service |

---

### 4. Media Service (Port 3003)

Handles file uploads to Cloudinary and media lifecycle management.

**Endpoints:**

| Method | Path | Description |
|---|---|---|
| POST | `/api/media/upload` | Upload file (multipart/form-data) |
| GET | `/api/media/get` | Get all media for current user |

**Data Model – Media:**
```
{
  publicId:     String (Cloudinary public ID)
  originalName: String (original filename)
  mimeType:     String (file MIME type)
  url:          String (Cloudinary secure URL)
  userId:       ObjectId → User
}
```

**Features:**
- File upload via **Multer** (memory storage, 5MB limit)
- Cloud storage via **Cloudinary** (auto resource type detection)
- Event-driven cleanup: listens for `post.deleted` → deletes associated media from Cloudinary and DB
- Rate limiting: 50 requests/minute per IP

**Consumed Events:**

| Event | Action |
|---|---|
| `post.deleted` | Delete all media referenced in `mediaIds` from Cloudinary and MongoDB |

---

### 5. Search Service (Port 3004)

Maintains a search-optimized index of posts, updated via events.

**Endpoints:**

| Method | Path | Description |
|---|---|---|
| GET | `/api/search/posts?query=...` | Full-text search across posts |

**Data Model – Search:**
```
{
  postId:    String (unique, references Post)
  userId:    String (indexed)
  content:   String (text-indexed for full-text search)
  createdAt: Date (indexed, descending)
}
```

**Features:**
- MongoDB text index on `content` field for full-text search
- Results ranked by `textScore` relevance
- Limited to top 10 results
- Event-driven index management (no direct DB coupling with Post Service)

**Consumed Events:**

| Event | Action |
|---|---|
| `post.created` | Create search index entry |
| `post.deleted` | Remove search index entry |

---

## Infrastructure Components

### RabbitMQ

- **Exchange:** `facebook_events` (type: `topic`, durable)
- **Pattern:** Publisher-Subscriber with topic routing
- **Routing Keys:** `post.created`, `post.deleted`
- **Queues:** Exclusive, auto-generated per consumer (ephemeral)
- **Acknowledgment:** Manual (`channel.ack`)

### Redis

- **Rate Limiting:** Used as backing store for `express-rate-limit` and `rate-limiter-flexible` across all services
- **Caching:** Post Service uses Redis for response caching (paginated lists: 5min TTL, single posts: 1hr TTL)
- **Shared State:** Enables rate limiting to work correctly across multiple instances

### MongoDB

- Each service connects to its own database/collection (via per-service `MONGO_URI`)
- TTL indexes used for automatic refresh token expiration
- Text indexes for search functionality

### Cloudinary

- Cloud-based media storage and CDN
- Supports auto resource type detection
- Upload via stream (buffer-based)
- Programmatic deletion via `public_id`

---

## Authentication & Authorization Flow

```
1. Client → POST /v1/auth/login → API Gateway → User Service
   ← { accessToken (JWT, 1hr), refreshToken (7 days) }

2. Client → GET /v1/posts (Authorization: Bearer <accessToken>)
   → API Gateway validates JWT
   → Extracts userId from token payload
   → Proxies to Post Service with x-user-id header

3. Post/Media/Search Services:
   → Read x-user-id from request headers
   → Attach to req.user.userId
   → Use for authorization checks
```

**Token Lifecycle:**
- Access Token: JWT, 1 hour, contains `{ userId, username, fullName, email }`
- Refresh Token: Cryptographic random hex (64 bytes), 7 days, stored in MongoDB with TTL auto-delete

---

## Event-Driven Communication

```
Post Service                     RabbitMQ                    Consumers
─────────────                   ─────────                   ─────────
                                                            
createPost() ──publish──►  post.created  ──consume──► Search Service
                           (topic exchange)              → creates search index
                                                            
deletePost() ──publish──►  post.deleted  ──consume──► Search Service
                           (topic exchange)              → removes search index
                                         ──consume──► Media Service
                                                        → deletes media from
                                                          Cloudinary + DB
```

---

## Security Measures

| Layer | Mechanism |
|---|---|
| Transport | HTTPS (expected at deployment) |
| Headers | Helmet.js (XSS, CSP, HSTS, etc.) |
| Authentication | JWT (RS256/HS256) at API Gateway |
| Rate Limiting | Redis-backed, per-IP (gateway: 100/15min, services: varies) |
| DDoS Protection | `rate-limiter-flexible` (100 req/sec) on User Service |
| Password Storage | Argon2 hashing |
| Input Validation | Joi schema validation on all inputs |
| CORS | Enabled via `cors` middleware |
| File Upload | Size limit (5MB), memory storage (no disk write) |

---

## Deployment Architecture (Docker)

All services are containerized using **Node.js 20 Alpine** images.

```yaml
Services:
  - api-gateway     (port 3000, exposed)
  - user-service    (port 3001, internal)
  - post-service    (port 3002, internal)
  - media-service   (port 3003, internal)
  - search-service  (port 3004, internal)
  - redis           (port 6379, Alpine image)
  - rabbitmq        (ports 5672 + 15672 management UI)
```

**Docker Compose Features:**
- Health checks on Redis (`redis-cli ping`) and RabbitMQ (`rabbitmq-diagnostics ping`)
- Service dependencies with `condition: service_healthy`
- Environment variable injection via `.env` files + `environment` overrides
- Internal Docker networking (services communicate by service name)

**Dockerfile Pattern (all services):**
```dockerfile
FROM node:20-alpine
WORKDIR /usr/src/app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE <port>
CMD ["node", "src/server.js"]
```

---

## Logging

All services use **Winston** with:
- Console transport (colorized, simple format in dev)
- File transports: `error.log` (errors only) + `combined.log` (all levels)
- JSON format with timestamps and stack traces
- Service-specific metadata (`defaultMeta: { service: '<name>' }`)
- Log level: `debug` in development, `info` in production

---

## Data Flow Examples

### Creating a Post with Media

```
1. Client uploads media:
   POST /v1/media/upload (multipart/form-data)
   → Media Service uploads to Cloudinary
   ← Returns { media: { _id, url, ... } }

2. Client creates post with media reference:
   POST /v1/posts/create { content: "...", mediaIds: ["<media_id>"] }
   → Post Service saves post
   → Publishes post.created event
   → Invalidates Redis cache
   ← Returns { success: true, data: post }

3. Search Service receives post.created event:
   → Creates search index entry with { postId, userId, content, createdAt }

4. Post is now searchable via:
   GET /v1/search/posts?query=<term>
```

### Deleting a Post

```
1. Client deletes post:
   DELETE /v1/posts/delete/:id
   → Post Service verifies ownership (user === x-user-id)
   → Deletes from DB
   → Publishes post.deleted event { postId, userId, mediaIds }
   → Invalidates Redis cache

2. Search Service receives post.deleted:
   → Removes search index entry

3. Media Service receives post.deleted:
   → For each mediaId: deletes from Cloudinary + removes DB record
```

---

## Technology Stack Summary

| Category | Technology |
|---|---|
| Runtime | Node.js 20 |
| Framework | Express.js 5 |
| Database | MongoDB (Mongoose ODM) |
| Cache | Redis (ioredis) |
| Message Broker | RabbitMQ (amqplib) |
| Media Storage | Cloudinary |
| Authentication | JWT + Argon2 |
| Validation | Joi |
| Logging | Winston |
| Security | Helmet, CORS, express-rate-limit |
| File Upload | Multer (memory storage) |
| Containerization | Docker (Node 20 Alpine) |
| Orchestration | Docker Compose v3.8 |
| Proxy | express-http-proxy |
