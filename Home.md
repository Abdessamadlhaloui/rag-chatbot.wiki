# RAG Chatbot Project Wiki

## Home
Welcome to the RAG Chatbot documentation wiki. This intelligent conversational platform combines Retrieval-Augmented Generation with modern web technologies to deliver contextual, source-backed responses.




## Installation Guide

### Prerequisites
- Python 3.8+
- Node.js 16+
- PostgreSQL 12+
- Git

### Backend Installation
```bash
# Clone repository
git clone https://github.com/Abdessamadlhaloui/rag-chatbot.git
cd rag-chatbot/backend

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Setup database
alembic upgrade head
```

### Frontend Installation
```bash
cd ../frontend
npm install
npm run build
```

---

## System Architecture

### 3-Tier Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                           Presentation Layer                        │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐     │
│  │   Chat UI       │  │  Upload UI      │  │   Admin UI      │     │
│  │  (React/TS)     │  │  (React/TS)     │  │  (React/TS)     │     │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘     │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                               HTTP/WebSocket
                                    │
┌─────────────────────────────────────────────────────────────────────┐
│                            Business Layer                           │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐     │
│  │  Auth Service   │  │   RAG Service   │  │  Document Svc   │     │
│  │   (FastAPI)     │  │   (FastAPI)     │  │   (FastAPI)     │     │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘     │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                            SQL/Vector Queries
                                    │
┌─────────────────────────────────────────────────────────────────────┐
│                             Data Layer                              │
│  ┌─────────────────┐              ┌─────────────────┐               │
│  │   PostgreSQL    │              │    ChromaDB     │               │
│  │  (User Data,    │              │  (Embeddings,   │               │
│  │   Metadata)     │              │   Vector Index) │               │
│  └─────────────────┘              └─────────────────┘               │
└─────────────────────────────────────────────────────────────────────┘
```

### Key Components

#### Backend Services
- **Authentication Service**: JWT-based user management
- **RAG Service**: Document retrieval and response generation
- **Document Service**: File processing and metadata management
- **Chat Service**: Conversation handling and WebSocket support

#### Frontend Components
- **ChatInterface**: Real-time conversation UI
- **DocumentUploader**: File management interface
- **AdminDashboard**: System administration panel

---

## RAG Pipeline

### Document Processing Pipeline

```
Document Upload
       │
       ▼
┌─────────────────┐
│  File Validation │
│  (PDF/DOCX/TXT) │
└─────────────────┘
       │
       ▼
┌─────────────────┐
│ Content Extract │
│  (PyPDF2, etc.) │
└─────────────────┘
       │
       ▼
┌─────────────────┐
│  Text Cleaning  │
│  & Preprocessing│
└─────────────────┘
       │
       ▼
┌─────────────────┐
│ Smart Chunking  │
│ (200-1000 tokens)│
└─────────────────┘
       │
       ▼
┌─────────────────┐
│ Generate        │
│ Embeddings      │
│ (Transformers)  │
└─────────────────┘
       │
       ▼
┌─────────────────┐
│ Store in        │
│ ChromaDB        │
└─────────────────┘
```

### Query Processing Pipeline

```
User Query
    │
    ▼
┌─────────────────┐
│ Query Analysis  │
│ & Preprocessing │
└─────────────────┘
    │
    ▼
┌─────────────────┐
│ Generate Query  │
│ Embedding       │
└─────────────────┘
    │
    ▼
┌─────────────────┐
│ Vector Search   │
│ (Similarity)    │
└─────────────────┘
    │
    ▼
┌─────────────────┐
│ Retrieve & Rank │
│ Top-K Documents │
└─────────────────┘
    │
    ▼
┌─────────────────┐
│ Context         │
│ Construction    │
└─────────────────┘
    │
    ▼
┌─────────────────┐
│ LLM Generation  │
│ with Context    │
└─────────────────┘
    │
    ▼
┌─────────────────┐
│ Response with   │
│ Source Citations│
└─────────────────┘
```

---

## API Reference

### Authentication Endpoints

#### POST /auth/register
Register a new user account.

**Request Body:**
```json
{
  "email": "user@example.com",
  "username": "username",
  "password": "securepassword"
}
```

**Response:**
```json
{
  "access_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...",
  "token_type": "bearer",
  "user": {
    "id": 1,
    "email": "user@example.com",
    "username": "username"
  }
}
```

#### POST /auth/login
Authenticate user and receive JWT token.

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "securepassword"
}
```

### Document Endpoints

#### POST /documents/upload
Upload and process a document.

**Request:** Multipart form data with file

**Response:**
```json
{
  "id": 1,
  "filename": "document.pdf",
  "processing_status": "completed",
  "chunk_count": 25,
  "metadata": {
    "pages": 10,
    "language": "en"
  }
}
```

#### GET /documents/
List all uploaded documents.

**Response:**
```json
{
  "documents": [
    {
      "id": 1,
      "filename": "document.pdf",
      "uploaded_at": "2024-01-15T10:30:00Z",
      "processing_status": "completed"
    }
  ]
}
```

### Chat Endpoints

#### POST /chat/send
Send a message and receive AI response.

**Request Body:**
```json
{
  "message": "What is the main topic of the uploaded document?",
  "session_id": 1
}
```

**Response:**
```json
{
  "response": "The main topic is...",
  "sources": [
    {
      "document": "document.pdf",
      "page": 1,
      "relevance_score": 0.85
    }
  ],
  "message_id": 123
}
```

#### WebSocket /ws/chat/{connection_id}
Real-time chat connection for streaming responses.

---

## Configuration Reference

### Backend Environment Variables

```env
# Database Configuration
DATABASE_URL=postgresql://user:pass@localhost/ragchat
POSTGRES_DB=ragchat
POSTGRES_USER=raguser
POSTGRES_PASSWORD=ragpassword

# Security
SECRET_KEY=your-super-secret-key-here
ACCESS_TOKEN_EXPIRE_MINUTES=30
BCRYPT_ROUNDS=12

# AI Services
HUGGINGFACE_API_KEY=hf_xxxxxxxxxxxxxxxxxxxx
EMBEDDING_MODEL=sentence-transformers/all-MiniLM-L6-v2
CHUNK_SIZE=512
CHUNK_OVERLAP=50

# Application
DEBUG=False
HOST=0.0.0.0
PORT=8000
LOG_LEVEL=INFO

# ChromaDB
CHROMA_DB_PATH=./chroma_db
COLLECTION_NAME=documents

# File Upload
MAX_FILE_SIZE=50MB
ALLOWED_EXTENSIONS=pdf,docx,txt
UPLOAD_DIR=./uploads
```

### Frontend Environment Variables

```env
# API Configuration
VITE_API_URL=http://localhost:8000/api/v1
VITE_WS_URL=ws://localhost:8000/ws

# Development
VITE_DEV_PORT=5173
VITE_USE_BACKEND_PROXY=true

# Features
VITE_ENABLE_FILE_UPLOAD=true
VITE_MAX_MESSAGE_LENGTH=1000
```

---

## Troubleshooting

### Common Issues

#### Database Connection Issues
**Problem:** `psycopg2.OperationalError: could not connect to server`

**Solutions:**
1. Verify PostgreSQL is running: `sudo systemctl status postgresql`
2. Check connection string in `.env`
3. Ensure database exists: `createdb ragchat`

#### Vector Search Performance
**Problem:** Slow query responses

**Solutions:**
1. Reduce chunk size in configuration
2. Implement caching layer
3. Optimize embedding model choice
4. Consider index optimization

#### Memory Issues
**Problem:** High memory usage during document processing

**Solutions:**
1. Process documents in batches
2. Increase system memory
3. Use streaming processing for large files
4. Implement cleanup routines

#### WebSocket Connection Issues
**Problem:** Chat not updating in real-time

**Solutions:**
1. Check firewall settings
2. Verify WebSocket URL configuration
3. Enable CORS for WebSocket connections
4. Check browser console for errors

### Performance Optimization

#### Backend Optimizations
- Enable response compression
- Implement Redis caching
- Use connection pooling
- Optimize database queries
- Implement background job processing

#### Frontend Optimizations
- Enable code splitting
- Implement lazy loading
- Use React.memo for expensive components
- Optimize bundle size
- Enable service worker caching

---

## Development Workflow

### Setting up Development Environment

1. **Fork the repository**
2. **Clone your fork**
3. **Create feature branch**
4. **Set up local environment**
5. **Make changes**
6. **Run tests**
7. **Submit pull request**

### Code Style Guidelines

#### Python (Backend)
- Follow PEP 8
- Use type hints
- Write docstrings for functions
- Use pytest for testing

#### TypeScript (Frontend)
- Use ESLint configuration
- Follow React best practices
- Write unit tests with Jest
- Use meaningful variable names

### Testing Strategy

#### Backend Testing
```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=.

# Run specific test file
pytest tests/test_rag_service.py
```

#### Frontend Testing
```bash
# Run unit tests
npm test

# Run integration tests
npm run test:integration

# Run E2E tests
npm run test:e2e
```

