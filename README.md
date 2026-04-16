# 🚀 DriveIntelligence: AI-Powered Document Assistant

[![n8n](https://img.shields.io/badge/Workflow-n8n-FF6C37?style=for-the-badge&logo=n8n)](https://n8n.io/)
[![Google Gemini](https://img.shields.io/badge/AI-Google%20Gemini-4285F4?style=for-the-badge&logo=google-gemini)](https://ai.google.dev/)
[![Pinecone](https://img.shields.io/badge/Vector%20DB-Pinecone-262626?style=for-the-badge&logo=pinecone)](https://www.pinecone.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

**DriveIntelligence** is a sophisticated Retrieval-Augmented Generation (RAG) system built on **n8n**. It transforms your Google Drive folders into an intelligent, searchable knowledge base. By automatically indexing documents as they are created or updated, it provides a seamless "Chat with your Docs" experience powered by **Google Gemini** and **Pinecone**.

---

## ✨ Key Features

-   **🔄 Real-time Automated Indexing**: Automatically detects new or modified files in Google Drive and updates the vector database.
-   **💬 Knowledge-Aware Chat**: A chatbot that doesn't just guess—it retrieves relevant facts from your specific company documents.
-   **🧠 Contextual Memory**: Uses window buffer memory to maintain flow and context during long conversations.
-   **⚡ High-Performance RAG**: Leverages Pinecone's vector search and Gemini's state-of-the-art embedding models (`text-embedding-004`).
-   **🛠️ Zero-Maintenance Pipeline**: Once configured, the workflow handles everything from document loading to chunking and vectorization.

---

## 🛠️ Tech Stack

-   **Workflow Engine**: [n8n](https://n8n.io/)
-   **Storage**: [Google Drive](https://www.google.com/drive/)
-   **Vector Database**: [Pinecone](https://www.pinecone.io/)
-   **AI Foundation**: [Google Gemini (Vertex AI)](https://cloud.google.com/vertex-ai)
-   **Embeddings Model**: `text-embedding-004`
-   **LLM Model**: `gemini-pro`

## 📊 Complete Workflow

Below is the conceptual architecture of how your company documents are handled from discovery to response.

![n8n Workflow Screenshot](./images/workflow.png)

---

## 📄 The Lifecycle of a Document

1. **Ingestion**: Triggered by new or updated files in your designated Google Drive folder.
2. **Processing**: Documents are automatically downloaded and parsed into text.
3. **Chunking**: The text is split into logical segments using a Recursive Character Text Splitter.
4. **Vectorization**: Google Gemini (`text-embedding-004`) generates unique embeddings for each chunk.
5. **Indexing**: The embeddings and metadata are stored in Pinecone for lightning-fast retrieval.
6. **Interaction**: When a user asks a question, the AI Agent retrieves relevant chunks and synthesizes an answer using Gemini Pro.

---

## 🚀 Setup Steps

### 1. Google Cloud & Vertex AI
-   Create a **Google Cloud Project**.
-   Enable the **Vertex AI API** in the Google Cloud Console.
-   Obtain a **Google AI API Key** from [Google AI Studio](https://aistudio.google.com/).

### 2. Pinecone Configuration
-   Create a free account on [Pinecone](https://www.pinecone.io/).
-   Obtain your **API Key** from the dashboard.
-   Create an index named `company-files`. (Recommended dimensions: 768 for `text-embedding-004`).

### 3. Google Drive Preparation
-   Create a dedicated folder in your Google Drive for company documents.
-   Ensure you have proper sharing permissions.

### 4. n8n Credentials
Configure the following in your n8n environment:
-   **Google Drive OAuth2**: For connecting to your drive.
-   **Google Gemini(PaLM) API**: Using your Google AI API key.
-   **Pinecone API**: Using your Pinecone API key.

---

## 📥 Import & Configuration

1.  **Import Workflow**: Download the `.json` workflow file and import it into your n8n instance.
2.  **Configure Triggers**:
    -   Update both **Google Drive Trigger** nodes to watch your specific folder.
    -   Set the "Event" to "File Created" for one and "File Updated" for the other.
3.  **Configure Vector Store**:
    -   Update the **Pinecone Vector Store** nodes to use your `company-files` index.
    -   Ensure the embedding node is set to use `text-embedding-004`.

---


## 👨‍💻 Author

**Milon Mahmud**

*AI Automation Engineer • AI/ML Researcher*

[![GitHub](https://img.shields.io/badge/GitHub-milonmahmud--rm-181717?style=for-the-badge&logo=github)](https://github.com/milonmahmud-rm)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Milon%20Mahmud-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/milonmahmud/)

---

> [!TIP]
> DriveIntelligence is highly modular. You can easily extend this workflow to support additional data sources (like Notion or SharePoint) or connect the AI Agent to platforms like Slack and Microsoft Teams for company-wide document intelligence.

