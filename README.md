





 <div align="center">

# Karthik Kalikivayi

### GenAI Engineer · Agentic AI · RAG · Applied Machine Learning

Building intelligent systems, autonomous agents, and practical AI applications.

<br/>

<a href="mailto:karthikkalikivayi2206@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
<a href="https://github.com/The-Name-is-Karthik"><img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white" /></a>
<a href="https://linkedin.com/in/karthik-kalikivayi-34a669215"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>

<br/><br/>

**I turn ideas into working AI systems — from LLM-powered applications to the infrastructure that makes autonomous agents useful.**

</div>

---

## About Me

I'm an AI engineer interested in building reliable, useful systems at the intersection of **Generative AI, Agentic Systems, Information Retrieval, and Machine Learning**.

- Graduated with a **B.S. in Physics from IIT Kanpur**.
- Build multi-agent applications, RAG pipelines, and autonomous coding agents.
- Interested in the engineering behind AI systems: retrieval quality, evaluation, tool orchestration, reliability, and deployment.
- Enjoy building things from scratch, experimenting with models, and turning research ideas into practical software.

---

## Featured Projects

A few projects that represent what I enjoy building.

### 01. ResearchPaL
**Multi-Agent Academic Research Assistant**

<a href="https://github.com/The-Name-is-Karthik/ResearchPaL"><img src="https://img.shields.io/badge/Explore_Project-181717?style=flat-square&logo=github" /></a>

A multi-agent research assistant that helps users explore scientific literature and generate citation-grounded answers across research papers.

- Built a **LangGraph multi-agent workflow** for intent routing, retrieval, reranking, and answer synthesis.
- Implemented hybrid retrieval with dense vectors, **Reciprocal Rank Fusion (RRF)**, and Jina AI reranking.
- Developed layout-aware PDF ingestion to preserve tables, figures, text, and reading order.
- Added citation verification, asynchronous provider failover, and streaming responses.

<sub>**Evaluation:** 0.556 F1 · 0.927 Context Recall · 646 ms median retrieval latency</sub>

`Python` `LangGraph` `RAG` `FastAPI` `PostgreSQL` `pgvector` `Jina AI` `React` `Docker`

---

### 02. py-harness
**Python Coding Agent Runtime**

<a href="https://github.com/The-Name-is-Karthik/py-harness"><img src="https://img.shields.io/badge/Explore_Project-181717?style=flat-square&logo=github" /></a>

A Python coding-agent runtime built from scratch, designed to execute tasks through LLMs, tools, and controlled execution workflows.

- Implemented an asynchronous agent loop, persistent sessions, and model-provider abstraction.
- Supports **OpenAI, Anthropic, Gemini, and NVIDIA NIM**.
- Integrated shell execution, file operations, search, browser automation, and **Model Context Protocol (MCP)**.
- Added approval workflows, execution safety modes, automated tests, and evaluation capabilities.

`Python` `AsyncIO` `LLM APIs` `MCP` `Tool Calling` `Browser Automation`

---

### 03. slate
**AI Video Planning & Production Studio**

<a href="https://github.com/The-Name-is-Karthik/Slate"><img src="https://img.shields.io/badge/Explore_Project-181717?style=flat-square&logo=github" /></a>

A full-stack video production workspace powered by a human-in-the-loop LangGraph workflow, moving creators from trending topics to scripts, titles, and thumbnails.

- Built a **6-stage stateful LangGraph** pipeline with **PostgreSQL** checkpointing for stage-level feedback and resume.
- Offloaded LLM research and image-generation jobs to asynchronous **Celery + Redis workers** across **3 Dockerized services**.
- Added atomic SQL quota tracking (reserve -> record -> release) and Supabase Storage for media asset management.
- Developed a Next.js 15 / React 19 workspace with 5+ standalone creator tools, 7 pytest suites, and GitHub Actions CI.

`Next.js` `FastAPI` `LangGraph` `Celery` `Redis` `Supabase`


---
### 04. Document Packet Intelligence
**Resource-Efficient Document AI Pipeline**

<a href="https://github.com/The-Name-is-Karthik/Document-Packet-Intelligence"><img src="https://img.shields.io/badge/Explore_Project-181717?style=flat-square&logo=github" /></a>

A document intelligence pipeline that transforms mixed page streams into structured, searchable documents with evidence-backed retrieval.

- Combined multilingual **MiniLM** embeddings and **MobileNetV3-Small** visual features into 388-dimensional page-pair representations.
- Implemented document boundary detection using HistGradientBoosting, isotonic calibration, and Viterbi decoding.
- Achieved **0.64 segmentation F1**, improving to **0.68** with optional Qwen-based boundary verification.
- Built hybrid evidence retrieval using BM25, dense embeddings, Qdrant, and Reciprocal Rank Fusion.

`Python` `MiniLM` `MobileNetV3` `Scikit-learn` `Qdrant` `BM25` `FastAPI` `Docker`

---

## Tech Stack

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

**AI / Machine Learning**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Scikit Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)

**LLM & Agent Engineering**

![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square)
![RAG](https://img.shields.io/badge/RAG-6C5CE7?style=flat-square)
![MCP](https://img.shields.io/badge/MCP-5A45FF?style=flat-square)
![LlamaIndex](https://img.shields.io/badge/LlamaIndex-7B61FF?style=flat-square)

**Backend, Databases & Infrastructure**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

## Achievements

- **Top 10 Finalist — SARCathon 2025 (PAN-IIT AI Hackathon)**  
  Built a multilingual semantic FAQ system using Sentence Transformers, Pinecone, and FastAPI. Selected among the top 10 teams from 300+ participants.

- **Google Cloud Study Jam**  
  Hands-on training in Google Cloud fundamentals, Generative AI, and cloud deployment.

---

## Currently Interested In

- Building reliable autonomous agents and coding-agent runtimes.
- Improving RAG evaluation, retrieval quality, and document understanding.
- Exploring efficient multimodal and agentic AI architectures.
- Turning experimental AI workflows into robust, deployable systems.

---

<div align="center">

### Let's Build Something Interesting.

**Open to connecting with people working on GenAI, LLM infrastructure, and Agentic AI.**

<a href="mailto:karthikkalikivayi2206@gmail.com">Get in touch</a>

</div>
