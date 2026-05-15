# Retrieval-Augmented Generation (RAG) with Unsloth 4-bit Quantized LLM

## Objective
To build a Retrieval-Augmented Generation system using a memory-efficient 4-bit quantized LLM.

## Tools Used
Python, Google Colab, Unsloth, FAISS / ChromaDB, Transformers, PyTorch

## Methodology
- Loaded 4-bit quantized LLM using Unsloth
- Preprocessed and chunked documents
- Generated embeddings for document chunks
- Stored embeddings in vector database (FAISS/ChromaDB)
- Retrieved relevant chunks based on user query
- Combined retrieved context with LLM prompt
- Generated grounded responses using quantized model

## Workflow
Query → Embedding Search → Context Retrieval → Prompt Augmentation → LLM Response

## Results
The system produces accurate and context-grounded responses using efficient memory-optimized inference.

## Key Learnings
- RAG architecture design
- Vector embeddings and similarity search
- Efficient inference with quantized models
- Context-aware prompt engineering
