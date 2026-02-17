<!-- 🌐 Website RAG Chatbot (Local LLM + ChromaDB) --> --> -->

This project builds a complete **Retrieval-Augmented Generation (RAG)** pipeline:

- Scrapes a website
- Extracts clean content
- Chunks text
- Creates embeddings using Hugging Face model
- Stores vectors in ChromaDB
- Uses a local LLM (Llama3 via Ollama)
- Runs an interactive CLI chatbot

---

##  Architecture

User Question  
↓  
Embedding (SentenceTransformer)  
↓  
Vector Search (ChromaDB)  
↓  
Top-K Relevant Chunks  
↓  
LLM (Llama3 via Ollama)  
↓  
Final Answer  

---


- Python
- SentenceTransformers (Hugging Face)
- ChromaDB (Vector Database)
- Ollama (Local LLM Runner)
- Llama3
- BeautifulSoup
- Trafilatura

---

