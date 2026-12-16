# U7 — MAKE IT RELIABLE

## Reliability & Production Thinking

> From documents to embeddings to retrieval to a grounded answer — built by hand, not hidden behind an interface.

In this unit, I rebuild RAG with n8n and Supabase Vector Store to understand how knowledge pipelines work in production: ingestion, chunking, embeddings, vector search and grounded generation.

---

## 🎯 Capability

**Reliability & Production Thinking**

The ability to build AI systems whose answers are grounded in retrieved evidence, with visible, testable steps instead of a black box.

---

## 🧠 What I Learned

- **Knowledge Ingestion:** Documents become searchable knowledge through extraction and chunking.
- **Embeddings:** Meaning becomes vectors that can be searched by similarity.
- **Vector Databases:** Supabase with pgvector stores chunks, metadata and embeddings.
- **Retrieval vs Generation:** Find first, write second.
- **Knowledge vs Memory:** External knowledge is not conversation memory.

---

## 🛠️ Projects

### 01 — Guided Project

**RAG with n8n: Knowledge Pipeline & RAG AI Agent**

- **System:** Google Drive PDF ingested into Supabase Vector Store, queried by an n8n AI Agent with Gemini.
- **Reliability Focus:** Grounded answers, honest knowledge gaps, visible retrieval logs.
- **Tools:** n8n, Supabase pgvector, OpenAI Embeddings, Google Gemini

[Explore the Project](./Course-Project/)

### 02 — Independent Project

In progress.

---

## 🔍 Engineering Focus

1. How does a document become searchable knowledge?
2. How do chunk size and embeddings affect retrieval quality?
3. How does the agent decide when to search?
4. What should happen when retrieval finds nothing relevant?
5. What must change before this is production-ready?

---

## 📌 Key Takeaway

**Reliable AI is engineered step by step: ingestion, chunking, embeddings, retrieval, then generation.**
