<p align="center">
  <a href="#readme">English</a>
</p>

<h1 align="center">Compus QA Standalone Editions</h1>

<p align="center">
  <em>"Six standalone QA editions for method-by-method experimentation."</em>
</p>

<p align="center">
  <img alt="Standalone" src="https://img.shields.io/badge/Type-Standalone%20Editions-111827">
  <img alt="RAG" src="https://img.shields.io/badge/RAG-3%20Editions-2563EB">
  <img alt="Agent" src="https://img.shields.io/badge/Agent-3%20Editions-7C3AED">
  <img alt="Docker" src="https://img.shields.io/badge/Run-Docker%20Compose-2496ED?logo=docker&logoColor=white">
</p>

| RAG baseline | Final UI reference |
| --- | --- |
| ![CampusRAG-QA](docs/assets/screenshots/campus-rag-dashboard.png) | ![HyperMemory UI](docs/assets/screenshots/hypermemory-dashboard.png) |

## Editions

| Folder | Edition | Main idea |
| --- | --- | --- |
| `rag_qa` | RAG QA | Base document upload, vector retrieval, and LLM answer generation. |
| `llm_wiki_qa` | LLM Wiki QA | Wiki-style knowledge memory over uploaded documents. |
| `gbrain_qa` | GBrain QA | Wiki memory plus a first skill-system concept. |
| `rag_agent_qa` | RAG Agent QA | RAG plus an agent that can call tools. |
| `llm_wiki_agent_qa` | LLM Wiki Agent QA | Agent-oriented QA with LLM Wiki memory available. |
| `gbrain_agent_qa` | GBrain Agent QA | Agent-oriented QA with GBrain skill endpoints available. |

All editions now share the upgraded RAG core: document chunks are persisted in MySQL, indexed by chunk ID in Milvus, and hydrated into real source text for direct QA and Agent QA.

## Run One Edition

```bash
cd rag_qa
cp .env.example .env
docker compose up -d --build
```

Open:

- Frontend: `http://localhost:3000`
- Backend health: `http://localhost:8080/actuator/health`

Only run one edition at a time unless ports are changed in `.env`.

## Common Stack

- Java 17
- Spring Boot 3.3
- LangChain4j
- MySQL
- Redis
- Milvus
- MinIO
- Vue 3
- Vite
- Docker Compose

## Engineering Notes

- Every edition is a complete runnable project folder.
- Vite entrypoints and nginx `/api` proxy configuration are included.
- Runtime settings are externalized in `.env.example`.
- Docker Compose health checks are included for key services.
- The code is still a prototype and should be hardened before production use.
