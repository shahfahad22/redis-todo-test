# Todo App with Redis Integration

## 🚀 Project Overview
This is a Todo application built with:
- Node.js
- Express.js
- MongoDB
- Redis (for caching)

It allows users to add, view, and manage todos efficiently, while improving performance using Redis caching.

---

## 🔥 Features
- Add new todos
- Get all todos
- Redis caching for GET /todos
- Cache invalidation on POST /add
- Fast response and reduced MongoDB load

---

## ⚡ Redis Integration
Redis is used to:
- Cache the todos list for 30 seconds
- Improve performance by reducing MongoDB queries
- Maintain consistency by invalidating cache on new todo

**Flow:**
1. First request → Data fetched from MongoDB → Stored in Redis
2. Second request → Data fetched from Redis cache
3. When new todo is added → Redis cache is deleted

---

## 📦 Installation

1. Clone the repository:
```bash
git clone <YOUR_REPO_LINK>
cd Redis-Integrate-main

Install dependencies:
npm install

Create a .env file in root directory:
PORT=3000
MONGO_URI=your_mongo_url
REDIS_URL=your_redis_url

Start the server:
npm run dev

🧪 API Endpoints
GET /

Check API status.
Response:
API is running 🚀

POST /add

Add a new todo.
Request Body (JSON):
{
  "title": "Learn Redis"
}

Response: Returns the created todo object.

GET /todos

Get all todos.

First fetch → From MongoDB, then cached in Redis

Subsequent fetch → From Redis cache
