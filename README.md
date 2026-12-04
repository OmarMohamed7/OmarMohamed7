<div align="center">
# Hi, I'm Omar Mohamed 👋
 
### AI Engineer | LLM & Agentic Systems (LangGraph, MCP, RAG) | Senior Mobile Engineer, 5+ yrs | M.Sc. ML & Data Science (in progress), Cairo University
 
I build production software — from mobile applications serving millions of users to AI-powered systems using LLMs, retrieval, and scalable backend infrastructure.
 
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/omar-mohamed-476963112/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/OmarMohamed7)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:engomar.mohamed7@gmail.com)
 
</div>
---
 
## 🚀 What I Do
 
- 📱 Build and maintain production mobile applications with Flutter
- 🤖 Use AI tools and LLMs in daily engineering workflows
- 🧠 Build AI systems with RAG, agents, hybrid retrieval, and structured LLM pipelines
- ⚙️ Develop scalable backend services and APIs
- 🔎 Work with embeddings, vector databases, semantic search, and retrieval optimization
> Currently pursuing an **M.Sc. in Data Science at Cairo University** while expanding my work into AI systems, machine learning, and production AI infrastructure.
 
---
 
# ⭐ Featured Projects
 
## 🧾 Insurance Claims Triage — Multi-Agent Pipeline
 
[![Live Demo](https://img.shields.io/badge/%E2%96%B6%20LIVE%20DEMO-Open%20the%20App-2EA44F?style=for-the-badge&logo=googlecloud&logoColor=white)](https://claims-ui-359388058343.europe-west1.run.app/)
[![GitHub Repo](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/OmarMohamed7/claims-triage)
 
A multi-agent pipeline that triages insurance claims: it extracts structured data from raw submissions, scores fraud risk, checks policy coverage, and routes each claim to an automated decision or a human reviewer.
 
`Python` · `LangGraph` · `FastAPI` · `Streamlit` · `Qdrant` · `BM25` · `XGBoost` · `Supabase` · `Google Cloud Run`
 
### Highlights
 
- LangGraph pipeline with five agents: Intake, Fraud Risk, Policy Retrieval, Adjudication, and Human Escalation
- Fraud risk and policy retrieval run in parallel over a shared Pydantic state
- Hybrid policy retrieval with Qdrant vector search and BM25
- XGBoost fraud classifier that scores risk without an LLM
- Adjudication applies deterministic rules first and uses the LLM only for ambiguous cases
- Failures and low-confidence extractions go to a human reviewer with an audit-ready escalation packet
- FastAPI backend and Streamlit UI deployed on Google Cloud Run, with Supabase as the database
---
 
## 🎯 Learning Coach — Multi-Agent Learning Assistant
 
[![Live Demo](https://img.shields.io/badge/%E2%96%B6%20LIVE%20DEMO-Open%20the%20App-2EA44F?style=for-the-badge&logo=render&logoColor=white)](https://learning-coach-g7go.onrender.com/)
[![GitHub Repo](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/OmarMohamed7/Learning-Coach)
 
*Free hosting: the first load can take about a minute to wake up.*
 
A multi-agent learning assistant that plans a curriculum, explains the material, quizzes the learner one question at a time, and coaches progress.
 
`Python` · `LangGraph` · `CrewAI` · `MCP` · `A2A` · `Chainlit` · `PostgreSQL` · `Langfuse`
 
### Highlights
 
- LangGraph workflow of five agents: Curriculum Planner, Human Approval, Explainer, Quiz Generator, and Progress Coach
- PostgreSQL checkpointing so sessions can pause and resume, plus agent versioning
- Human approval step and one-question-at-a-time quizzes built on LangGraph interrupts
- MCP tool servers for filesystem and memory access
- A2A delegation of quiz generation to a CrewAI agent over JSON-RPC 2.0
- Langfuse tracing of LLM calls, tool calls, and graph nodes
- Chainlit chat UI deployed on Render, with Supabase PostgreSQL
---
 
## 🎓 E-Learning Video Platform
 
An end-to-end video learning platform built around **video processing and adaptive streaming**.
 
`Flutter` · `FastAPI` · `PostgreSQL` · `FFmpeg` · `HLS`
 
### Highlights
 
- Video upload and processing pipeline
- Automatic video conversion to HLS
- Multiple video quality variants
- Adaptive video streaming
- REST APIs with FastAPI
- PostgreSQL for application data
- Flutter mobile application for the learning experience
**Repository:** [View on GitHub](https://github.com/OmarMohamed7/e-learning-app)
 
---
 
## 🤖 AI Retail Agent
 
Multi-agent analytics system that dynamically routes questions between SQL, semantic search, and hybrid retrieval workflows.
 
`Python` · `FastAPI` · `LangGraph` · `Ollama` · `PostgreSQL`
 
### Highlights
 
- Intelligent query routing based on intent and complexity
- SQL and semantic retrieval workflows
- Agent orchestration using LangGraph
- Offline LLM inference with Ollama
- Retrieval and caching optimization
**Repository:** [View on GitHub](https://github.com/OmarMohamed7/retail-ai-agent)
 
---
 
## 🔍 Production RAG System
 
A document question-answering system built around semantic retrieval and LLM generation.
 
`Python` · `FastAPI` · `Qdrant` · `Pinecone` · `OpenAI`
 
### Highlights
 
- End-to-end RAG pipeline
- Semantic chunking
- Dynamic retrieval strategies
- Vector search experimentation
- Retrieval optimization and ranking
**Repository:** [View on GitHub](https://github.com/OmarMohamed7/mini-rag)
 
---
 
## 📊 Customer Churn Prediction
 
End-to-end machine learning pipeline for predicting customer churn with explainability and interactive analytics.
 
`Scikit-learn` · `XGBoost` · `SHAP` · `Streamlit`
 
### Highlights
 
- Exploratory data analysis and feature engineering
- Ensemble model training
- Model evaluation and optimization
- SHAP explainability
- Interactive prediction dashboard
**Repository:** [View on GitHub](https://github.com/OmarMohamed7/Churn)  
**Demo:** [Live Demo](https://churnn.streamlit.app/)
 
---
 
# 💼 Professional Experience
 
## Senior Software Engineer — Rasan
 
**Dec 2024 – Present**
 
Building and maintaining production fintech and insurance applications, including **Tameeni**, serving millions of users.
 
- Building cross-platform Flutter applications for iOS and Android
- Working on production systems serving **4M+ active users**
- API and third-party service integrations
- Performance optimization and production support
- Improving build and release workflows using CI/CD
- Reducing average release time from **60 minutes to 20 minutes**
I also actively use **AI tools and LLMs in my daily engineering workflow** for research, problem-solving, code analysis, documentation, and improving development productivity.
 
---
 
## Software Engineer — Shelter Technology
 
**May 2021 – Dec 2024**
 
Worked on large-scale software systems and government-related platforms.
 
- Backend and database optimization
- Large-scale data processing
- System design and technical planning
- Mentoring engineers on architecture and testing practices
---
 
# 🛠️ Core Stack
 
### 📱 Mobile Development
 
`Flutter` · `Dart` · `BLoC` · `Riverpod` · `Provider` · `Firebase`
 
`REST APIs` · `GraphQL` · `WebSockets` · `CI/CD` · `iOS` · `Android`
 
### 🤖 AI & Machine Learning
 
`Python` · `LLMs` · `RAG` · `LangGraph` · `LangChain` · `DSPy`
 
`Hugging Face` · `Scikit-learn` · `XGBoost` · `MLflow`
 
### 🔎 Retrieval & Data
 
`Qdrant` · `Pinecone` · `BM25` · `Embeddings` · `PostgreSQL` · `Redis`
 
`Pandas` · `Apache Spark` · `Databricks`
 
### ⚙️ Backend & Infrastructure
 
`FastAPI` · `Docker` · `AWS` · `OpenAPI` · `REST APIs` · `CI/CD`
 
---
 
# 🎓 Education
 
- **M.Sc. in Data Science** — Cairo University *(In Progress)*
- **B.Sc. in Computer Engineering** — Modern Academy for Engineering, Cairo
### Additional Training
 
- Data Science Nanodegree — Udacity
- Data Science Internship — DEPI
- Data Science Program — ALX
- Android Nanodegree — Udacity
---
 
<div align="center">
### Currently Exploring
 
**Agentic AI · Hybrid Retrieval · Retrieval Evaluation · Production ML · MLOps**
 
<br/>
**Building reliable mobile and AI systems — from the user interface to the intelligence behind it. 🚀**
 
</div>
 
