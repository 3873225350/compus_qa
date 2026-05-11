# Operations Guide

Each folder is a standalone Docker Compose project. Pick one edition to run unless you change ports in that edition's `.env`.

```bash
cd rag_qa
cp .env.example .env
docker compose up -d --build
```

Open:

- Frontend: `http://localhost:3000`
- Backend health: `http://localhost:8080/actuator/health`

## Port Conflicts

All editions default to the same ports. To run more than one at the same time, change `.env` values such as:

```text
FRONTEND_PORT=3001
BACKEND_PORT=8081
REDIS_PORT=6380
```

Database, MinIO, and Milvus exposed ports should also be adjusted when needed.

