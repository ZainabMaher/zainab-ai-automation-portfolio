<div align="center">

# 🧠 RAG with n8n

### Build a Knowledge Pipeline & RAG AI Agent

*From Documents → Embeddings → Vector Database → Retrieval → AI Agent → Grounded Answer*

**Built with n8n + Supabase Vector Store (pgvector) + OpenAI Embeddings + Google Gemini** · **Unit 7 — Reliability & Production Thinking**

</div>

---

## 🎯 Problem

In Unit 4, RAG was built inside Dify, where most details hide behind a ready interface. That is fast, but it does not teach how documents enter the system, how chunking and embeddings work, or how retrieval actually finds the right context.

This project rebuilds RAG by hand with n8n and Supabase, so every step is visible, testable and reusable inside real automation solutions.

## 💡 Solution

The system has two parts:

1. **Knowledge Ingestion Pipeline** — prepare the knowledge: a PDF in Google Drive becomes searchable chunks with embeddings in Supabase.
2. **RAG AI Agent** — use the knowledge: the agent searches the vector store for relevant chunks and answers from them.

## 📥 Part 1: Knowledge Ingestion Pipeline

The knowledge source is **The AI Automation Starter Guide (2026 Edition)** PDF, stored in a Google Drive folder named `Knowledge-Base`.

<p align="center">
  <img src="Screenshots/knowledge-base-drive.jpg" alt="Knowledge base in Google Drive" width="900"><br>
  <sub>Google Drive Knowledge-Base folder with the source PDF</sub>
</p>

```text
Google Drive Trigger (file created)
  → Edit Fields
  → Download file
  → Extract from File (PDF text)
  → Default Data Loader + Recursive Character Text Splitter (chunking)
  → Embeddings OpenAI
  → Supabase Vector Store
```

<p align="center">
  <img src="Screenshots/ingestion-workflow.jpg" alt="Ingestion workflow" width="900"><br>
  <sub>Project 7 ingestion workflow in n8n</sub>
</p>

## 🗄️ Vector Database

Supabase project **AI Automation RAG** stores the chunks in a `documents` table: `id`, `content`, `metadata` (jsonb, including line locations) and `embedding` (vector, pgvector).

<p align="center">
  <img src="Screenshots/documents-schema.jpg" alt="documents schema" width="900"><br>
  <sub>Schema Visualizer: documents table</sub>
</p>

Ingestion produced **58 records**, each chunk stored with its content, metadata and embedding.

<p align="center">
  <img src="Screenshots/documents-table.jpg" alt="documents table" width="900"><br>
  <sub>Table Editor: 58 chunk records with content, metadata and embeddings</sub>
</p>

## 🤖 Part 2: RAG AI Agent

```text
Chat message
  → AI Agent (Google Gemini Chat Model + Simple Memory)
  → Supabase Vector Store tool (Embeddings OpenAI)
  → similarity search returns relevant chunks
  → grounded answer
```

<p align="center">
  <img src="Screenshots/rag-agent-workflow.jpg" alt="RAG agent workflow" width="900"><br>
  <sub>My workflow 2: chat trigger, AI Agent, Gemini, memory and Supabase Vector Store tool</sub>
</p>

## 🧪 Testing

Test question: **"Whats the name of Course?"**

The agent searched the vector store and answered honestly from the retrieved material: the course focuses on **Workflow Automation, specifically using n8n**, and while no specific official title is listed in the provided sections, the curriculum is structured around Introduction to Automation, n8n Core Concepts and Nodes, Building and Managing Workflows, and AI in Automation. The execution succeeded and the logs show the agent calling the Supabase Vector Store tool with OpenAI embeddings.

<p align="center">
  <img src="Screenshots/agent-test.jpg" alt="Agent test" width="900"><br>
  <sub>Chat test with execution logs showing vector retrieval</sub>
</p>

## 🧩 Key Concepts

- **Chunking:** splitting text so retrieval returns focused pieces, not whole documents.
- **Embeddings:** turning text into vectors so meaning can be searched by similarity.
- **Retrieval vs Generation:** first find relevant knowledge, then let the model write from it.
- **Knowledge vs Memory:** the vector store is external knowledge; Simple Memory only holds conversation context.
- **Grounding:** the answer stays inside the retrieved chunks and says when a title is not explicitly listed instead of inventing one.

## ⚠️ Known Limitations

- The `documents` table currently has RLS disabled, which is acceptable for a learning project but must be fixed before production use.
- Chunk quality depends on the splitter settings; very small chunks can return fragments.

## 📚 What I Learned

Building RAG manually makes the invisible visible: ingestion, chunking, embeddings, vector storage, similarity search and grounded generation are separate engineering decisions, each affecting answer quality. That understanding transfers to any production RAG system, with or without a ready platform.
