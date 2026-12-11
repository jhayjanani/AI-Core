# AI-Core – AI & LLM Training Exercises

This repository contains the assignments, practical implementations, experiments, and outputs completed during a four-day AI and Large Language Model (LLM) training program.

The training covers Groq API, Ollama, Prompt Engineering, Retrieval-Augmented Generation (RAG), Tool Calling, and Model Context Protocol (MCP) using Python and open-source AI models.

## Folder Structure

```text
AI-Core/
│
├── Day-01/
│   └── Groq API and Ollama exercises
│
├── Day-02/
│   └── Zero-Shot and Few-Shot Prompting
│
├── Day-03/
│   └── session_3_rag.ipynb
│
├── Day-04/
│   ├── session_4.ipynb
│   └── README.md
│
├── Day-05/
│
└── README.md
```

---

## DAY-01: Environment Setup, Groq API & Ollama

Explored Large Language Models and learned how to interact with cloud-based and locally running AI models.

### Topics Covered

- Introduction to Large Language Models (LLMs).
- Groq API integration using Python.
- Making API requests using the `requests` library.
- System prompts and user prompts.
- Independent API calls.
- Local LLM execution using Ollama.
- Running the Llama 3.2 model.

### Practical Implementation

- Set up the Python development environment.
- Connected to Groq using API authentication.
- Implemented basic prompt-response interactions.
- Explored stateless and independent LLM calls.
- Installed and executed Llama 3.2 using Ollama.
- Tested local model interaction through CLI and API.

---

## DAY-02: Prompt Engineering – Zero-Shot & Few-Shot Prompting

Explored prompt engineering techniques to understand how different prompting strategies influence LLM responses.

### Topics Covered

- Prompt Engineering.
- Zero-Shot Prompting.
- Few-Shot Prompting.
- System Instructions.
- Prompt Design and Evaluation.
- Comparing LLM responses.

### Practical Implementation

- Implemented zero-shot prompting.
- Implemented few-shot prompting using examples.
- Compared model responses using different prompting techniques.
- Observed how examples and instructions influence model output.

---

## DAY-03: Retrieval-Augmented Generation (RAG)

Explored Retrieval-Augmented Generation (RAG), a technique that connects LLMs with external knowledge sources to generate more relevant and context-based responses.

### Topics Covered

- Introduction to RAG.
- Document Processing.
- Text Chunking.
- Embeddings.
- Semantic Search.
- Vector Similarity.
- Information Retrieval.
- Context Grounding.
- Top-K Retrieval.

### Practical Implementation

- Implemented a RAG workflow using policy documents and sample customer support tickets.
- Compared responses with and without retrieval.
- Compared naive chunking and section-aware chunking.
- Evaluated keyword-based and dense vector retrieval.
- Used Sentence Transformers for embedding generation.
- Compared retrieval results using different Top-K settings.
- Evaluated grounded responses using retrieved policy information.

### Technologies Used

- Python
- Google Colab
- Hugging Face Transformers
- Qwen2.5 Instruct
- Sentence Transformers
- MiniLM

---

## DAY-04: Tool Calling & Model Context Protocol (MCP)

Explored how Large Language Models interact with external tools and services through Function Calling and Model Context Protocol (MCP).

### Topics Covered

- Tool Calling.
- Function Calling.
- Model Context Protocol (MCP).
- MCP Client and Server.
- Tool Discovery and Execution.
- MCP Tools, Resources and Prompts.
- JSON Schema Validation.
- Authorization and Security.

### Practical Implementation

- Built an AcmeCloud customer-support assistant.
- Implemented direct function calling using Python.
- Parsed model-generated tool requests and JSON arguments.
- Validated tool names and argument schemas.
- Created an MCP server using Python.
- Connected an MCP client to discover and execute tools.
- Explored MCP resources and reusable prompts.
- Integrated MCP tools with an LLM.
- Implemented host-level authorization for tool execution.

### Technologies Used

- Python
- Google Colab
- Qwen2.5 Instruct
- Hugging Face Transformers
- MCP Python SDK
- JSON Schema

---

## Technologies & Tools

- **Programming Language:** Python
- **LLM Platforms:** Groq, Ollama
- **AI Models:** Llama 3.2, Qwen2.5
- **Libraries:** Requests, Hugging Face Transformers, Sentence Transformers
- **AI Concepts:** Prompt Engineering, RAG, Function Calling, MCP
- **Development Environment:** VS Code, Google Colab, Jupyter Notebook
- **Version Control:** Git and GitHub

---

## Repository Purpose

This repository documents the practical exercises and implementations completed during the AI and LLM training program. It demonstrates hands-on exploration of LLM integration, prompt engineering, knowledge retrieval, and external tool interaction.
