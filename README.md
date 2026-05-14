# Enterprise Agentic RAG & Semantic Search Intelligence Pipeline

<p align="center">
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Vector_Search-FAISS-0A66C2?style=for-the-badge" alt="FAISS">
  <img src="https://img.shields.io/badge/GenAI-Gemini%20%2F%20OpenAI-EA4335?style=for-the-badge" alt="GenAI">
</p>

## Overview
A secure, scalable **Retrieval-Augmented Generation (RAG)** framework engineered to perform deterministic semantic search and conversational generation across dense, unstructured banking compliance guidelines and financial data archives.

Designed specifically to address complex regulatory search workloads by mapping custom embedded vector representations to Agentic LangChain retrieval steps, eliminating hallucinatory artifacts during real-time intelligence delivery.

---

## Author & Project Configuration
- **Developer**: Gopu Abhinav Vamsi
- **Contact**: abhinavvamsi2004@gmail.com ~|~ Phone: 8977243888
- **Institution**: Gokaraju Rangaraju Institute of Engineering and Technology (GRIET), Hyderabad
- **Target Context**: Optimized for core quantitative analytics, feature extraction support, and automated document search systems.

---

## Technical Stack & Capabilities
- **Semantic Vector Storage**: Leverages advanced chunking techniques and FAISS-based vector spaces to execute sub-millisecond similarity lookups.
- **Agentic Orchestration**: Integrated **LangChain** tool configurations allowing autonomous context-routing decisions based on user query intent.
- **Compliance & Tracing**: Every generated answer contains precise document metadata sourcing to guarantee institutional audit consistency.

---

## Core System Architecture

```
User Intent Payload ──► [ LangChain Router Agent ]
                              │
                              ├─► Exact Matching ──► SQL DB Search
                              │
                              └─► Ambiguous Search ──► Semantic Vector Embeddings (FAISS)
                                                              │
                                                      [ Context Retrieval ]
                                                              │
                                                      [ LLM Generation ] ──► Audited Final Answer
```

---

## Getting Started

### Installation
```bash
git clone https://github.com/Abhinavvamsi/financial-rag-agent.git
cd financial-rag-agent
pip install -r requirements.txt
```

### Execution Example
```bash
python rag_agent.py --query "What are the updated client risk threshold conditions under current speculative asset policy?"
```
