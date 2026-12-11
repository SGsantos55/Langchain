# LangChain Learning Projects

Hands-on projects built while learning [LangChain](https://www.langchain.com/), covering prompt chains, serving LLMs as REST APIs, Retrieval-Augmented Generation (RAG), and tool-using agents. LLM inference is powered by **Groq** (`llama-3.3-70b-versatile`, `llama-3.1-8b-instant`).

## Tech Stack

Python · LangChain (core, community, text-splitters) · Groq · LangServe · FastAPI · Uvicorn · Streamlit · FAISS · HuggingFace Embeddings

## Project Structure

```
.
├── apps.py                          # Streamlit chatbot (prompt | LLM | parser chain)
├── api/
│   ├── app.py                       # LangServe + FastAPI server exposing LLM chains
│   └── client.py                    # Streamlit client that calls the API
├── RAG/
│   ├── rag.ipynb                    # RAG pipeline over a text file
│   ├── rag.md                       # My RAG study notes (concepts, pipeline, loaders)
│   └── machine.txt                  # Sample knowledge source
├── AdvanceRAG/
│   └── agents/advancerag.ipynb      # Agent with multiple tools (RAG + Wikipedia + arXiv)
└── requirements.txt
```

## What I Built

### 1. Streamlit Chatbot (`apps.py`)
A simple chatbot UI using an LCEL chain: `ChatPromptTemplate | ChatGroq | StrOutputParser`.

### 2. LLM as an API with LangServe (`api/`)
- `app.py` – FastAPI server using LangServe `add_routes` to expose:
  - `/groq-chat` – raw Groq chat model
  - `/poem` – chain that writes a rhyming poem on a topic
  - `/concept` – chain that explains a concept in simple terms
- `client.py` – Streamlit front end that calls the `/poem/invoke` and `/concept/invoke` endpoints.

### 3. RAG Pipeline (`RAG/`)
End-to-end retrieval-augmented generation:
1. Load documents (`TextLoader`)
2. Chunk with `RecursiveCharacterTextSplitter`
3. Embed with `sentence-transformers/all-MiniLM-L6-v2`
4. Store and search with **FAISS**
5. Retrieve top-k chunks, inject into a prompt template, and answer with Groq

`rag.md` contains detailed notes on RAG concepts, loaders, and best practices.

### 4. Multi-Source Agent (`AdvanceRAG/`)
A LangChain agent (`create_agent`) that picks between three tools:
- **Custom retriever tool** – FAISS index over a web article loaded with `WebBaseLoader`
- **Wikipedia** query tool
- **arXiv** query tool

## Getting Started

```bash
git clone <your-repo-url>
cd <repo-folder>
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
```

Create a `.env` file in the project root:

```
GROQ_API_KEY=your_groq_key
```

### Run

```bash
# Simple chatbot
streamlit run apps.py

# API server (terminal 1), then client (terminal 2)
python api/app.py                # docs at http://localhost:8000/docs
streamlit run api/client.py
```

RAG and agent examples are Jupyter notebooks: open `RAG/rag.ipynb` or `AdvanceRAG/agents/advancerag.ipynb` and run the cells.

## Key Concepts Practiced

- LCEL chain composition (`prompt | model | parser`)
- Prompt templates and output parsers
- Document loading, chunking, embeddings, and vector search
- Retrievers and `create_retriever_tool`
- Tool-calling agents
- Serving chains via REST with LangServe
