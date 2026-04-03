# 🤖 Langchain RAG Bot

A professional Retrieval-Augmented Generation (RAG) chatbot built with **LangChain**, **ChromaDB**, and **Ollama**. This application allows users to upload PDF documents and have context-aware conversations with a local Large Language Model (LLM).

![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=Streamlit&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-4E73DF?style=for-the-badge&logo=chroma&logoColor=white)

---

## 🌟 Features

- **📄 PDF Document Ingestion**: Upload and process PDF files seamlessly.
- **🧠 Local LLM Integration**: Leverages **Ollama** (Llama 3) for privacy-focused, local inference.
- **🔍 Intelligent Retrieval**: Uses **ChromaDB** for efficient vector storage and Approximate Nearest Neighbor (ANN) search.
- **💬 History-Aware Chat**: Maintains conversation context for more natural and accurate interactions.
- **🎨 Modern UI**: Clean and intuitive interface built with **Streamlit**.

---

## 🛠️ Tech Stack

- **Framework**: [LangChain](https://www.langchain.com/)
- **Vector Database**: [ChromaDB](https://www.trychroma.com/)
- **LLM & Embeddings**: [Ollama](https://ollama.com/) (Model: `llama3`)
- **Frontend**: [Streamlit](https://streamlit.io/)
- **Dependency Management**: [Poetry](https://python-poetry.org/)

---

## 🚀 Getting Started

### Prerequisites

1.  **Ollama**: Ensure you have [Ollama](https://ollama.com/) installed and running on your machine.
2.  **Download Llama 3**:
    ```bash
    ollama pull llama3
    ```
3.  **Poetry**: Install Poetry for dependency management.

### Installation

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/shanishah215/Langchain-RAG-Bot
    cd langchain-rag-bot
    ```

2.  **Install dependencies**:
    ```bash
    poetry install
    ```

### Running the App

Start the Streamlit server using the following command:

```bash
poetry run streamlit run langchain-rag-bot/app.py
```

Alternatively, if you've configured the project script:

```bash
poetry run launch
```

---

## 📖 How it Works

1.  **Upload**: Provide a PDF document via the sidebar.
2.  **Process**: The app splits the document into chunks, generates embeddings using Ollama, and stores them in a local ChromaDB instance (`./langchain-rag-bot/db`).
3.  **Query**: Type your question in the chat interface.
4.  **Retrieve**: The system identifies the most relevant sections of your document based on your query and chat history.
5.  **Answer**: Llama 3 generates a context-aware response based on the retrieved information.

---

## 📁 Project Structure

```text
.
├── langchain-rag-bot/
│   ├── app.py          # Main Streamlit application logic
│   ├── data/           # Directory for uploaded PDFs (auto-created)
│   └── db/             # ChromaDB vector store persistence (auto-created)
├── pyproject.toml      # Poetry configuration and dependencies
└── README.md           # Project documentation
```