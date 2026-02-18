# 🐝 Beeez Clean — RAG-Based Beekeeping Consultant

## Overview

This Jupyter Notebook (`beeez_clean.ipynb`) demonstrates a **practical assignment** for building a **neuro-assistant** — a virtual beekeeping consultant — using a **Retrieval-Augmented Generation (RAG)** approach with Russian-language Large Language Models (LLMs).

The system is designed to:

- Answer questions **only from uploaded documents**
- Avoid using unrelated external knowledge
- Prevent hallucinations
- Refuse to answer questions when information is not present in the knowledge base

The notebook focuses on building a **safe and accurate RAG pipeline**.

---

## Capabilities

This notebook provides an **end-to-end example** of a RAG system:

1. **Environment Setup**  
   Installs necessary Python packages like `llama-index`, `transformers`, and related utilities.

2. **Library & Model Imports**  
   Uses Transformers, PEFT, and Llama Index for embeddings, indexing, and language model integration.

3. **Model Configuration**  
   Loads a Russian-language causal LLM (`sberbank-ai/rugpt3medium_based_on_gpt2`) and sets generation parameters.

4. **File Upload & Data Ingestion**  
   Handles document uploads (e.g., ZIP files with texts about bees) for indexing and retrieval.

5. **Indexing & Querying**  
   Constructs document indices with `LlamaIndex` and prepares for RAG-based queries.


