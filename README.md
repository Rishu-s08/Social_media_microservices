# Social Media Microservices

A scalable social media backend built with a microservices architecture. Features user authentication, post management, media uploads, and full-text search — all connected via event-driven messaging.

## 🏗️ Architecture

```
Client → API Gateway (3000) → User Service (3001)
                             → Post Service (3002)
                             → Media Service (3003)
                             → Search Service (3004)
                             
Post Service ──events──→ RabbitMQ ──→ Search Service (indexing)
                                  ──→ Media Service (cleanup)
```

For detailed architecture documentation, see [ARCHITECTURE.md](./ARCHITECTURE.md).

## 🛠️ Tech Stack

- **Runtime:** Node.js 20
- **Framework:** Express.js 5
- **Database:** MongoDB (Mongoose)
- **Cache:** Redis
- **Message Broker:** RabbitMQ
- **Media Storage:** Cloudinary
- **Auth:** JWT + Argon2
- **Containerization:** Docker & Docker Compose

## 📁 Project Structure

```
social_media_microservices/
├── api-gateway/          # Entry point — auth, rate limiting, proxying
├── user-services/        # Registration, login, token management
├── post-service/         # Post CRUD with caching & event publishing
├── media-service/        # File upload to Cloudinary, event-driven cleanup
├── search-service/       # Full-text search, event-driven indexing
├── docker-compose.yml    # Orchestration for all services + infra
└── ARCHITECTURE.md       # Detailed system design docs
```

## 🚀 Getting Started

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/) & Docker Compose
- [Node.js 20+](https://nodejs.org/) (for local development)
- MongoDB Atlas account (or local MongoDB instance)
- Cloudinary account (for media uploads)

### Environment Variables

Each service has its own `.env` file. Create them based on the following templates:

**api-gateway/.env**
```env
PORT=3000
NODE_ENV=development
USER_SERVICE_URL=http://localhost:3001
POST_SERVICE_URL=http://localhost:3002
MEDIA_SERVICE_URL=http://localhost:3003
SEARCH_SERVICE_URL=http://localhost:3004
JWT_SECRET=your_jwt_secret
REDIS_URL=redis://localhost:6379
```

**user-services/.env**
```env
PORT=3001
MONGO_URI=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/<dbname>
JWT_SECRET=your_jwt_secret
NODE_ENV=development
REDIS_URL=redis://localhost:6379
```

**post-service/.env**
```env
PORT=3002
MONGO_URI=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/<dbname>
JWT_SECRET=your_jwt_secret
NODE_ENV=development
REDIS_URL=redis://localhost:6379
RABBITMQ_URL=amqp://localhost:5672
```

**media-service/.env**
```env
PORT=3003
MONGO_URI=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/<dbname>
JWT_SECRET=your_jwt_secret
NODE_ENV=development
REDIS_URL=redis://localhost:6379
RABBITMQ_URL=amqp://localhost:5672
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

**search-service/.env**
```env
PORT=3004
MONGO_URI=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/<dbname>
JWT_SECRET=your_jwt_secret
NODE_ENV=development
REDIS_URL=redis://localhost:6379
RABBITMQ_URL=amqp://localhost:5672
```

### Run with Docker Compose

```bash
# Clone the repository
git clone https://github.com/your-username/social_media_microservices.git
cd social_media_microservices

# Create .env files for each service (see above)

# Start all services
docker-compose up --build

# Start in detached mode
docker-compose up --build -d

# Stop all services
docker-compose down
```

### Run Locally (Development)

```bash
# Start Redis and RabbitMQ (via Docker)
docker run -d --name redis -p 6379:6379 redis:alpine
docker run -d --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3-management

# Install dependencies for each service
cd api-gateway && npm install && cd ..
cd user-services && npm install && cd ..
cd post-service && npm install && cd ..
cd media-service && npm install && cd ..
cd search-service && npm install && cd ..

# Start each service in separate terminals
cd api-gateway && npm run dev
cd user-services && npm run dev
cd post-service && npm run dev
cd media-service && npm run dev
cd search-service && npm run dev
```

## 📡 API Endpoints

All requests go through the API Gateway at `http://localhost:3000`.

### Authentication (No token required)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/v1/auth/register` | Register a new user |
| POST | `/v1/auth/login` | Login and get tokens |
| POST | `/v1/auth/refresh-token` | Refresh access token |
| POST | `/v1/auth/logout` | Logout (invalidate refresh token) |

### Posts (Bearer token required)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/v1/posts/create` | Create a new post |
| GET | `/v1/posts/` | Get all posts (paginated) |
| GET | `/v1/posts/:id` | Get post by ID |
| DELETE | `/v1/posts/delete/:id` | Delete your own post |

### Media (Bearer token required)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/v1/media/upload` | Upload media file (multipart/form-data) |
| GET | `/v1/media/get` | Get all your uploaded media |

### Search (Bearer token required)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/v1/search/posts?query=<term>` | Full-text search across posts |

## 📋 API Usage Examples

### Register
```bash
curl -X POST http://localhost:3000/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "johndoe",
    "email": "john@example.com",
    "password": "securepass123",
    "fullName": "John Doe"
  }'
```

### Login
```bash
curl -X POST http://localhost:3000/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@example.com",
    "password": "securepass123"
  }'
```

### Create Post
```bash
curl -X POST http://localhost:3000/v1/posts/create \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <your_access_token>" \
  -d '{
    "content": "Hello world! This is my first post on the platform.",
    "mediaIds": []
  }'
```

### Upload Media
```bash
curl -X POST http://localhost:3000/v1/media/upload \
  -H "Authorization: Bearer <your_access_token>" \
  -F "file=@/path/to/image.jpg"
```

### Search Posts
```bash
curl -X GET "http://localhost:3000/v1/search/posts?query=hello" \
  -H "Authorization: Bearer <your_access_token>"
```

## 🔑 Key Design Decisions

- **Event-Driven Architecture:** Post creation/deletion triggers async events via RabbitMQ, keeping services decoupled. Search indexing and media cleanup happen independently.
- **Gateway Pattern:** Single entry point handles auth, rate limiting, and routing — downstream services trust the `x-user-id` header.
- **Redis Caching:** Post responses are cached to reduce DB load. Cache invalidation on writes ensures consistency.
- **Separate Search Index:** Search Service maintains its own optimized data store, updated via events. No direct coupling to the Post Service database.
- **Cloudinary for Media:** Offloads storage and CDN to a managed service. Files are streamed directly from memory (no temp disk writes).

## 🐇 Event System

| Event | Published By | Consumed By | Purpose |
|-------|-------------|-------------|---------|
| `post.created` | Post Service | Search Service | Index new post for search |
| `post.deleted` | Post Service | Search Service | Remove post from search index |
| `post.deleted` | Post Service | Media Service | Delete associated media from Cloudinary |

Exchange: `facebook_events` (topic type, durable)

## 🔒 Security

- JWT authentication at the API Gateway
- Argon2 password hashing
- Redis-backed rate limiting (100 req/15min at gateway)
- DDoS protection on sensitive routes
- Helmet.js security headers
- Input validation with Joi on all endpoints
- File upload size limits (5MB max)
- CORS enabled

## 🐳 Docker Services

| Service | Image | Ports |
|---------|-------|-------|
| api-gateway | node:20-alpine (custom) | 3000 |
| user-service | node:20-alpine (custom) | 3001 (internal) |
| post-service | node:20-alpine (custom) | 3002 (internal) |
| media-service | node:20-alpine (custom) | 3003 (internal) |
| search-service | node:20-alpine (custom) | 3004 (internal) |
| redis | redis:alpine | 6379 |
| rabbitmq | rabbitmq:3-management | 5672, 15672 |

## 📊 Monitoring

- **RabbitMQ Management UI:** http://localhost:15672 (guest/guest)
- **Logs:** Each service writes to `logs/combined.log` and `logs/error.log`
- **Winston:** Structured JSON logging with timestamps and stack traces

## 🗺️ Roadmap

- [ ] Add notification service (WebSocket/SSE)
- [ ] Implement user profile/follow system
- [ ] Add comment/like functionality
- [ ] Add API documentation (Swagger/OpenAPI)
- [ ] Add unit and integration tests
- [ ] CI/CD pipeline setup
- [ ] Kubernetes deployment manifests
- [ ] Add health check endpoints per service

## 📄 License

ISC

---

Built with ❤️ using Node.js microservices.
