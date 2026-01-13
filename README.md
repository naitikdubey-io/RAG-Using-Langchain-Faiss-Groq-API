

# Lightning-Fast RAG System: LangChain + FAISS + Groq

This repository contains a Jupyter Notebook implementing a **Retrieval-Augmented Generation (RAG)** pipeline. By combining the speed of the **Groq LPU Inference Engine** with **LangChain’s** orchestration and **FAISS** vector search, this system provides near-instant, context-aware answers grounded in custom data.

## 🚀 Overview

Standard Large Language Models (LLMs) are limited by their training data "cutoff" dates. This project implements a RAG system that allows an LLM to "look up" information from a private knowledge base (like PDFs or text files) before generating a response, significantly reducing hallucinations.

### The Tech Stack

* **LangChain:** The framework used to stitch together the document loaders, vector stores, and LLM chains.
* **FAISS (Facebook AI Similarity Search):** A high-performance library for efficient similarity search and clustering of dense vectors.
* **Groq API:** Used to access state-of-the-art models (like Llama 3 or Mixtral) with record-breaking inference speeds.
* **Embeddings:** ( HuggingFace ) Used to convert text into numerical vectors for semantic search.

---

## 🛠️ How it Works

1. **Ingestion:** Documents are loaded and split into smaller, overlapping chunks using `RecursiveCharacterTextSplitter`.
2. **Indexing:** Each chunk is converted into a vector embedding and stored in a **FAISS** index for rapid retrieval.
3. **Retrieval:** When a user asks a question, the system searches the FAISS index for the most semantically relevant text chunks.
4. **Augmentation & Generation:** These chunks are "stuffed" into a prompt as context and sent to the **Groq API**. The LLM then generates an answer based *only* on that provided context.

---

## 📋 Prerequisites

To run this implementation, you will need a **Groq API Key** and the following libraries:

```bash
pip install langchain langchain-groq langchain-community faiss-cpu sentence-transformers

```

## 📂 Project Structure

* `RAG_Using_Langchain&FAISS.ipynb`: The main notebook containing the full pipeline.
* `data_science_course.txt`: Data which is used for ingestion.
* `README.md`: Project documentation.

## 📈 Performance Highlights

* **Speed:** Groq’s LPU allows the system to generate responses at 200+ tokens per second.
* **Accuracy:** By restricting the LLM to the retrieved context, the system provides factual, evidence-based answers.
* **Scalability:** FAISS efficiently handles thousands of document chunks with sub-millisecond search times.

---

## 🤝 Contributing

If you'd like to add support for multiple document types or implement a **Re-ranker** to improve retrieval quality, feel free to open a pull request!

---

