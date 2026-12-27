# TanyaTA-AI
### AI Chatbot for Final Thesis Writing Guidelines

An AI-powered chatbot built using **Retrieval-Augmented Generation (RAG)** to help university students find and understand information from their Final Thesis Writing Guidelines.

The system retrieves relevant information from a document knowledge base and generates contextual responses through an AI agent.

---

## Overview

TanyaTA-AI was developed to make academic guidance more accessible through conversational interaction.

Instead of manually searching through lengthy documents, students can ask questions and receive answers based on the provided academic guidelines.

The project combines document processing, vector-based retrieval, and generative AI into a single workflow.

## System Architecture

The system follows a Retrieval-Augmented Generation (RAG) pipeline:

1. **Document Ingestion** — Processes the academic guideline document.
2. **Text Processing** — Extracts and prepares document content for retrieval.
3. **Vector Storage** — Stores document embeddings in Supabase Vector Store.
4. **Information Retrieval** — Retrieves relevant context based on user queries.
5. **AI Generation** — Google Gemini generates responses using the retrieved information.
6. **Conversation Memory** — Maintains conversational context through PostgreSQL Chat Memory.

For a more detailed explanation, see [System Architecture](docs/architecture.md).

## Key Features

- Document-based question answering.
- Retrieval-Augmented Generation (RAG).
- Semantic information retrieval.
- AI-powered conversational responses.
- Persistent conversation memory.
- Web-based chat interface.

## Technology Stack

| Category | Technologies |
|---|---|
| Workflow Automation | n8n |
| AI Model | Google Gemini |
| RAG Framework | Retrieval-Augmented Generation |
| Vector Database | Supabase Vector Store |
| Conversation Memory | PostgreSQL |
| Interface | Web Chat |

## Repository Structure

```text
TanyaTA-AI/
│
├── docs/
│   ├── architecture.md
│   ├── implementation.md
│   └── Project Guide
│
├── screenshots/
│   ├── 01-workflow-overview.png
│   ├── 02-document-ingestion.png
│   ├── 03-ai-agent-configuration.png
│   ├── 04-supabase-vector-store.png
│   ├── 05-chat-memory.png
│   ├── 06-web-chat-interface.png
│   └── 07-testing-results.png
│
└── README.md
```

## Implementation Documentation

Detailed technical documentation is available in the following files:

- [System Architecture](docs/architecture.md)
- [Implementation Details](docs/implementation.md)
- [Project Guide](docs/)

## Project Screenshots

### 01. Workflow Overview

![Workflow Overview](screenshots/01-workflow-overview.png)

### 02. Document Ingestion

![Document Ingestion](screenshots/02-document-ingestion.png)

### 03. AI Agent Configuration

![AI Agent Configuration](screenshots/03-ai-agent-configuration.png)

### 04. Supabase Vector Store

![Supabase Vector Store](screenshots/04-supabase-vector-store.png)

### 05. Chat Memory

![Chat Memory](screenshots/05-chat-memory.png)

### 06. Web Chat Interface

![Web Chat Interface](screenshots/06-web-chat-interface.png)

### 07. Testing Results

![Testing Results](screenshots/07-testing-results.png)

---

## Project Scope

This project focuses on developing a document-grounded academic assistant using RAG technology. The responses are generated based on the information available in the provided knowledge base.

The project is an academic implementation and is intended as a learning and development portfolio.

## Author

**Meisha Bongi Teluma**

Information Technology Student  
STT Terpadu Nurul Fikri, Indonesia

- GitHub: [@Meisha1605](https://github.com/Meisha1605)
- LinkedIn: [Meisha Bongi Teluma](https://www.linkedin.com/in/meisha-bongi-teluma-9a577630a/)

---

*Developed as an academic project exploring Artificial Intelligence, RAG, and workflow automation.*
