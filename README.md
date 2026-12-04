<div align="center">

# Gabriel Silva de Castro

### Backend Engineer · Distributed Systems · Software Architecture · Applied AI (RAG & Multi-Agent)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-gabrielcastroo-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/gabrielcastroo/)
[![Email](https://img.shields.io/badge/Email-gabrielcastrog2%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:gabrielcastrog2@gmail.com)
[![Location](https://img.shields.io/badge/Brasília%2C%20Brazil-24292F?style=for-the-badge&logo=googlemaps&logoColor=white)](#)

</div>

---

### About Me

Backend Developer with **5+ years of experience** designing and scaling **RESTful APIs**, **asynchronous event-driven architectures**, **high-volume data pipelines**, and **AI-powered applications**.

- **Core Stack:** TypeScript, Node.js, NestJS, Python, and FastAPI.
- **Distributed Systems & Performance:** BullMQ, RabbitMQ, Redis (TTL & cache invalidation), MongoDB (`bulkWrite`, compound indexing, N+1 elimination), PostgreSQL, and Apache Cassandra.
- **Applied AI Engineering:** LLMs, Hybrid RAG pipelines (`pgvector` + BM25), Intelligent Document Processing, Embeddings, and Multi-Agent Systems (**Agno**).
- **Real-World Scale:** Built ingestion pipelines processing **30M+ records** (including public datasets from Receita Federal) and automated document evaluation workflows serving **30,000+ applicants**.
- **Education:** B.Sc. in Computer Science (IESB) · Postgraduate Specialization in **Software Architecture** (Unyleya, in progress).

---

### Featured Portfolio Projects

| Project | Focus | Highlights & Stack |
| --- | --- | --- |
| **[documind-rag-agents](https://github.com/gabdecastro/documind-rag-agents)** | **Applied AI · Hybrid RAG · Multi-Agent** | Document Intelligence & Hybrid RAG platform combining **`pgvector` HNSW + BM25 (RRF)**, **Retriever → Extractor → Analyst** multi-agent orchestration (**Agno**-compatible), SHA-256 idempotent ingestion, Redis tag-based cache invalidation, and **Hexagonal Architecture**.<br/>`Python` `FastAPI` `PostgreSQL/pgvector` `Redis` `Agno` `Docker` `Nginx` `pytest` |
| **[flowqueue-engine](https://github.com/gabdecastro/flowqueue-engine)** | **Backend · Queues · Messaging · High-Throughput** | Distributed job orchestration & bulk ingestion engine using dual-broker messaging (**BullMQ + RabbitMQ Topic/DLX**), exponential backoff with jitter, DLQ replay, chunked **MongoDB `bulkWrite`**, N+1 query elimination, Redis stampede-safe caching, and load-balanced **Nginx**.<br/>`TypeScript` `Node.js` `NestJS` `BullMQ` `RabbitMQ` `MongoDB` `Redis` `Docker` `Jest` |

---

### Tech Stack

**Languages & Frameworks**  
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)

**Messaging, Queues & Caching**  
![BullMQ](https://img.shields.io/badge/BullMQ-D92B2B?style=flat-square&logo=redis&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

**Databases**  
![PostgreSQL](https://img.shields.io/badge/PostgreSQL%20%2F%20pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Apache Cassandra](https://img.shields.io/badge/Apache%20Cassandra-1287B1?style=flat-square&logo=apachecassandra&logoColor=white)

**Applied AI**  
![LLMs & RAG](https://img.shields.io/badge/LLMs%20%26%20Hybrid%20RAG-6E40C9?style=flat-square)
![Multi-Agent Systems](https://img.shields.io/badge/Multi--Agent%20Systems%20(Agno)-0F172A?style=flat-square)
![Document Intelligence](https://img.shields.io/badge/Document%20Intelligence-0284C7?style=flat-square)

**Cloud, DevOps & Architecture**  
![AWS](https://img.shields.io/badge/AWS%20(EC2%2C%20S3%2C%20Lambda)-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![GCP](https://img.shields.io/badge/Google%20Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Hexagonal Architecture](https://img.shields.io/badge/Hexagonal%20Architecture%20%7C%20SOLID-4F46E5?style=flat-square)

---

### Engineering Principles

- **Clean & Hexagonal Architecture** — keeping business rules decoupled from frameworks, brokers, and storage engines.
- **Resilience by Design** — idempotency keys, exponential backoff with jitter, dead-letter queues, and graceful degradation.
- **Data-Driven Performance** — bulk operations (`bulkWrite`), compound indexing, N+1 elimination, and tag-based cache invalidation.
- **Automated Quality** — unit, integration, and regression test suites running on every push via GitHub Actions.
