# Documind

Documind is a powerful RAG (Retrieval-Augmented Generation) application that allows you to chat with your documents and generate quizzes from them. Built with Flask, LangChain, OpenAI, and Pinecone, it transforms your static documents into interactive knowledge bases.

## 🚀 Features

- **Document Chat**: Upload PDF or TXT files and have natural conversations with your documents.
- **Intelligent RAG**: Uses advanced Retrieval-Augmented Generation to provide accurate answers based *only* on your uploaded content.
- **Streaming Responses**: Real-time streaming of AI responses for a smooth user experience.
- **Quiz Generation**: Automatically generate 5-question quizzes to test your understanding of the document material.
- **User Authentication**: Secure signup and login system with session management.
- **Vector Search**: High-performance vector similarity search using Pinecone.
- **Conversation Memory**: Remembers your chat history for context-aware follow-up questions.
- **Multi-format Support**: Handles both PDF and TXT file parsing.

## 🛠️ Tech Stack

- **Backend Framework**: Flask
- **LLM & Embeddings**: OpenAI (GPT-4 / Embeddings)
- **Orchestration**: LangChain
- **Vector Database**: Pinecone
- **Frontend**: HTML/CSS/JavaScript (Jinja2 Templates)

## 📋 Prerequisites

- Python 3.10+
- OpenAI API Key
- Pinecone API Key

## ⚙️ Installation & Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Documind
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   # Windows
   venv\Scripts\activate
   # macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure Environment Variables**
   Create a `.env` file in the root directory with the following credentials:
   ```env
   # Flask Config
   SECRET_KEY=your_secret_key_here
   UPLOAD_FOLDER=uploads
   MAX_CONTENT_LENGTH=16777216

   # OpenAI Config
   OPENAI_API_KEY=sk-...

   # Pinecone Config
   PINECONE_API_KEY=your_pinecone_api_key
   PINECONE_ENV=your_pinecone_environment (e.g., us-east-1)
   PINECONE_INDEX_NAME=your_index_name
   ```

5. **Run the Application**
   ```bash
   python run.py
   ```

6. **Access the App**
   Open your browser and navigate to `http://localhost:5000`

## 📂 Project Structure

```
Documind/
├── routes/             # Flask Blueprints
│   ├── auth.py         # Authentication logic
│   └── chat.py         # Main chat & upload logic
├── templates/          # HTML templates
├── uploads/            # Temporary storage for uploaded files
├── rag_service.py      # Core RAG engine & Quiz generation logic
├── vector_db.py        # Pinecone vector store wrapper
├── run.py              # Application entry point
├── requirements.txt    # Python dependencies
└── users.json          # Simple file-based user store
```

## 🛡️ License

[MIT](LICENSE)
