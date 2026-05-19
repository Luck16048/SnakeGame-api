# 🐍 Snake Game Leaderboard API

Backend service for the Snake Game that stores player scores and provides a global leaderboard.

## 🛠️ Tech Stack

- **Java** + **Spring Boot**
- **JOOQ** — database queries
- **Supabase** (PostgreSQL) — cloud database
- **Redis** — leaderboard caching
- **Azure** — cloud deployment

## 📋 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/scores` | Save player score |
| GET | `/api/leaderboard` | Get top 10 players |

## ▶️ How it works

1. Player finishes the game 🎮
2. Score is sent to the API
3. API saves it to Supabase
4. Leaderboard is cached in Redis ⚡
5. Top 10 players are returned to the game

## 🚀 Running locally

```bash
git clone https://github.com/твій_юзернейм/leaderboard-api.git
cd leaderboard-api
./mvnw spring-boot:run
```

## ☁️ Deployment

Deployed on **Azure App Service**.
