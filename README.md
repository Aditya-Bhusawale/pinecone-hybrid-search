# Hybrid-RAG-Pinecone-LangChain

A Production-Ready Hybrid Search RAG (Retrieval-Augmented Generation) system built using LangChain, Pinecone, BM25 Sparse Retrieval, and Dense Embeddings.

## Overview

This project demonstrates how to combine:

* Dense Vector Search (Semantic Search)
* BM25 Sparse Search (Keyword Search)
* Pinecone Hybrid Search

Hybrid retrieval improves search accuracy by combining exact keyword matching with semantic understanding.

## Features

* Hybrid Search (Dense + Sparse Retrieval)
* Pinecone Vector Database
* BM25 Keyword Retrieval
* Semantic Search using Embeddings
* LangChain Integration
* Top-K Document Retrieval
* Production-Ready RAG Pipeline
* Fast and Scalable Search

## Tech Stack

* Python
* LangChain
* Pinecone
* Sentence Transformers
* BM25 Encoder
* Hugging Face Embeddings

## Architecture

User Query
↓
BM25 Sparse Encoding
↓
Dense Embedding Generation
↓
Pinecone Hybrid Search
↓
Top-K Relevant Documents
↓
LLM
↓
Final Response


## Environment Variables

Create a `.env` file:

```env
PINECONE_API_KEY=your_api_key
```


## Example Query

```python
query = "What is hybrid search?"
```

Output:

```text
Hybrid search combines semantic vector search and keyword-based retrieval to improve document relevance.
```

## Learning Outcomes

* Retrieval-Augmented Generation (RAG)
* Pinecone Vector Databases
* Hybrid Search
* Semantic Search
* BM25 Ranking
* LangChain Pipelines
* Enterprise Search Systems

## Future Improvements

* PDF Upload Support
* Conversational Memory
* Cross-Encoder Re-ranking
* Multi-Document QA
* Streamlit UI
* Groq LLM Integration
* Evaluation Metrics

## Author

Aditya Gangadhar Bhusawale
Computer Engineering Student
AI | Machine Learning | Generative AI
