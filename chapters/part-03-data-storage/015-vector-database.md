# Chapter 15: Vector Database

*Part 3 · Data Storage*

![Vector Database diagram](../../assets/diagrams/015-vector-database.svg)

## Overview

A vector database stores and indexes high-dimensional vectors (embeddings) and enables fast similarity search — finding the nearest neighbors to a query vector. Machine learning models convert text, images, and audio into embedding vectors (e.g., 1536 floats). Vector databases let you search by meaning ("find articles similar to this one") rather than exact keywords, powering semantic search, recommendation engines, and RAG (Retrieval-Augmented Generation) for LLMs.

## Analogy

> A librarian who understands meaning — instead of searching by exact title or keyword, you describe what you want ("a mystery novel set in Tokyo with a female detective") and the librarian finds the closest matches based on the story essence, not just word matching.

## Key Points

- Embeddings: ML models (OpenAI, BERT, CLIP) convert data into dense vectors where similar items are geometrically close in vector space
- Similarity search: find the K nearest neighbors using distance metrics — cosine similarity, Euclidean distance, or dot product
- Indexing algorithms: ANN (Approximate Nearest Neighbor) indexes like HNSW and IVF trade small accuracy loss for 100x speed improvement over brute-force
- Hybrid search: combine vector similarity with traditional filters (metadata, date ranges, categories) for precise results
- RAG pattern: embed documents → store in vector DB → on query, retrieve relevant chunks → feed to LLM as context for grounded answers
- Examples: Pinecone (managed), Weaviate (open-source), pgvector (PostgreSQL extension), Milvus, Qdrant, Amazon OpenSearch with k-NN

---

[← Time-Series Database](014-time-series-database.md) · [Contents](../../README.md#contents) · [Graph Database →](016-graph-database.md)
