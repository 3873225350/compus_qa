# Compus QA Standalone Editions

This repository contains six standalone Campus/Compus QA editions. Each folder is a complete Spring Boot + Vue + Docker Compose project that can be opened and run independently.

## Editions

| Folder | Edition | Main idea |
| --- | --- | --- |
| `rag_qa` | RAG QA | Base document upload, vector retrieval, and LLM answer generation. |
| `llm_wiki_qa` | LLM Wiki QA | Wiki-style knowledge memory on top of uploaded documents. |
| `gbrain_qa` | GBrain QA | Wiki memory plus a first skill system concept. |
| `rag_agent_qa` | RAG Agent QA | RAG plus an agent that can call tools. |
| `llm_wiki_agent_qa` | LLM Wiki Agent QA | Agent-oriented QA with LLM Wiki memory available. |
| `gbrain_agent_qa` | GBrain Agent QA | Agent-oriented QA with GBrain skill endpoints available. |

## Common Stack

- Java 17
- Spring Boot 3.3.0
- LangChain4j
- MySQL
- Redis
- Milvus
- MinIO
- Vue 3
- Vite
- Docker Compose

## Run One Edition

Pick one folder and run it from that folder:

```bash
docker compose up -d
```

The frontend is exposed on `http://localhost:3000` and the backend on `http://localhost:8080`.

Only run one edition at a time unless you change ports, because every edition uses the same default service ports.

## API Key

The sample configuration uses `OPENAI_API_KEY=dummy`. Replace it with a real key in `docker-compose.yml` or `backend/src/main/resources/application.yml` before expecting meaningful model responses.

