# 2026 Project 04 — RAG System

## Purpose

This project is part of the `AI-Engineering-Lab` learning roadmap.

It introduces a basic Retrieval Augmented Generation system. The goal is to make documents searchable and usable as grounded context for an LLM.

This project should stay simple and explicit. It is not yet an enterprise RAG platform.

## Why this project exists

After learning workflow automation, I need to understand how an LLM can answer from external documents instead of relying only on its internal knowledge.

The core pipeline is:

```text
documents
  ↓
chunking
  ↓
embeddings
  ↓
vector index
  ↓
retrieval
  ↓
context injection
  ↓
answer with sources
```

This project teaches the minimum viable RAG loop.

## Learning focus

This project focuses on:

- document loading;
- chunking strategies;
- embeddings;
- vector databases;
- top-k retrieval;
- prompt construction with retrieved context;
- source citation;
- refusal when context is insufficient;
- simple RAG evaluation.

## Minimal milestone

Load a small Markdown document, split it into chunks, embed the chunks, retrieve the most relevant chunks for a question, and display them.

## Final deliverable

A small document question-answering prototype able to:

- ingest a few documents;
- chunk them;
- create embeddings;
- retrieve relevant chunks;
- answer with citations;
- say that it does not know when the answer is not present.

## Repository structure

Recommended structure:

```text
data/raw/        original documents
data/processed/  cleaned documents or chunks
notes/           RAG concept notes
src/             ingest, chunk, embed, retrieve, answer
evaluations/     test questions and observations
MENTORING.md     guided exercises and validation checklist
learning_log.md  session-by-session observations
```

## Success criteria

By the end of this project, I should be able to explain:

- why chunking matters;
- how embeddings are used for retrieval;
- what top-k retrieval means;
- why citations are important;
- how to detect an unsupported answer;
- why RAG is not the same thing as fine-tuning.

## Relation to the next project

This project prepares `2026_project_05--rag_enterprise`.

Once the basic RAG loop works, the next step is to make it more robust with metadata, filtering, permissions, incremental indexing, and evaluation.
