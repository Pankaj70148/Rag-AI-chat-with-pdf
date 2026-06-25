# RAG PDF Application

A full-stack Retrieval Augmented Generation (RAG) application that enables users to upload PDF files, process them using AI embeddings, and interact with the content through a intelligent chat interface.

## 🌟 Features

- **PDF Upload & Processing**: Upload PDF documents that are automatically processed and indexed
- **Vector Database**: Store document embeddings in Qdrant for efficient similarity search
- **AI-Powered Chat**: Interactive chat interface powered by OpenAI embeddings and LangChain
- **Authentication**: Secure user authentication via Clerk
- **Job Queue Processing**: Asynchronous PDF processing using BullMQ
- **Modern UI**: Beautiful, responsive interface built with Next.js and Shadcn/UI components
- **Docker Support**: Complete Docker Compose setup for easy deployment

## 🏗️ Project Structure

```
rag-pdf/
├── client/                 # Next.js frontend application
│   ├── app/               # Next.js app directory
│   │   ├── components/    # React components (chat, file-upload)
│   │   ├── layout.tsx     # Root layout
│   │   └── page.tsx       # Home page
│   ├── components/        # Shadcn UI components
│   ├── lib/              # Utility functions
│   ├── public/           # Static assets
│   ├── package.json      # Frontend dependencies
│   └── tsconfig.json     # TypeScript configuration
│
├── server/               # Node.js backend server
│   ├── index.js         # Express server entry point
│   ├── worker.js        # BullMQ worker for PDF processing
│   ├── uploads/         # Uploaded PDF files storage
│   └── package.json     # Backend dependencies
│
├── docker-compose.yml   # Docker services configuration
└── README.md           # This file
```

## 🚀 Tech Stack

### Frontend
- **Framework**: Next.js 16.2.9
- **UI Library**: React 19.2.4
- **Authentication**: Clerk
- **Styling**: Tailwind CSS 4
- **Component Library**: Shadcn/UI, Radix UI
- **Language**: TypeScript

### Backend
- **Runtime**: Node.js
- **Server**: Express.js 5.2.1
- **AI/ML**: LangChain, OpenAI API
- **Vector Database**: Qdrant
- **Job Queue**: BullMQ 5.79.1
- **File Processing**: Multer, PDF-Parse
- **Database**: Valkey (Redis)
- **Language**: JavaScript (ES Modules)

### Infrastructure
- **Containerization**: Docker & Docker Compose
- **Vector Store**: Qdrant
- **Cache/Queue**: Valkey (Redis-compatible)

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- Node.js (v18 or higher)
- Docker & Docker Compose
- OpenAI API Key
- npm or yarn package manager

## 🔧 Installation & Setup

### 1. Clone the Repository

```bash
git clone <repository-url>
cd rag-pdf
```

### 2. Install Dependencies

#### Frontend
```bash
cd client
npm install
cd ..
```

#### Backend
```bash
cd server
npm install
cd ..
```

### 3. Environment Variables

Create a `.env.local` file in the `server` directory:

```env
OPENAI_API_KEY=your_openai_api_key_here
CLERK_SECRET_KEY=your_clerk_secret_key
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
```

### 4. Start Docker Services

```bash
docker-compose up -d
```

This will start:
- **Valkey** (Redis): Port 6379
- **Qdrant**: Port 6333

### 5. Start the Backend Server

```bash
cd server
npm run dev
```

The server will start on `http://localhost:3001` (default Express port)

### 6. Start the Frontend Application

In a new terminal:

```bash
cd client
npm run dev
```

The application will be available at `http://localhost:3000`

## 📝 Available Scripts

### Frontend (Client)
```bash
npm run dev      # Start development server
npm run build    # Build for production
npm run start    # Start production server
npm run lint     # Run ESLint
```

### Backend (Server)
```bash
npm run dev           # Start development server with hot reload
npm run dev:worker    # Start BullMQ worker with hot reload
npm run test         # Run tests (placeholder)
```

## 🔄 How It Works

### PDF Upload Flow
1. User uploads a PDF through the client UI
2. File is sent to the server and stored in `server/uploads/`
3. Upload event triggers a BullMQ job
4. Worker process:
   - Parses the PDF document
   - Chunks the content into manageable pieces
   - Generates OpenAI embeddings for each chunk
   - Stores embeddings in Qdrant vector database

### Chat/Query Flow
1. User sends a query through the chat interface
2. Query is converted to embeddings using OpenAI
3. Qdrant performs similarity search on stored documents
4. Relevant chunks are retrieved and used as context
5. OpenAI generates a response using the context
6. Response is streamed back to the client

## 🗄️ Database Configuration

### Qdrant Vector Store
- **Collection Name**: `langchainjs-testing`
- **Embedding Model**: `text-embedding-3-small`
- **URL**: `http://localhost:6333`

### Valkey/Redis
- **Host**: `localhost`
- **Port**: `6379`
- **Queue**: `file-upload-queue`

## 🔐 Authentication

The application uses Clerk for authentication:
- Secure user authentication
- Social login support
- User management dashboard
- Session management

Configure your Clerk keys in environment variables for both frontend and backend.

## 📦 Docker Compose Services

### Valkey
- Image: `valkey/valkey`
- Port: `6379`
- Purpose: Caching and job queue storage

### Qdrant
- Image: `qdrant/qdrant`
- Port: `6333`
- Purpose: Vector database for embeddings storage

## 🐛 Troubleshooting

### PDF Processing Issues
- Ensure the PDF path is correctly set
- Check OpenAI API key is valid
- Verify Qdrant is running: `curl http://localhost:6333/health`

### Connection Issues
- Verify all Docker services are running: `docker-compose ps`
- Check port availability (3000, 3001, 6379, 6333)
- Ensure firewall allows the required ports

### Worker Not Processing Jobs
- Check BullMQ worker is running: `npm run dev:worker`
- Verify Valkey connection
- Check job queue in Redis: `redis-cli LLEN rsmq:file-upload-queue:msgs`

## 📚 Environment Variables Reference

```env
# OpenAI Configuration
OPENAI_API_KEY=sk_...

# Clerk Authentication
CLERK_SECRET_KEY=sk_live_...
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_live_...

# Qdrant Vector DB
QDRANT_URL=http://localhost:6333
QDRANT_COLLECTION=langchainjs-testing

# Redis/Valkey
REDIS_HOST=localhost
REDIS_PORT=6379
```

## 🚀 Deployment

### Using Docker Compose
```bash
docker-compose up -d
npm install
# Start backend server
cd server && npm run dev
# In another terminal, start frontend
cd client && npm run build && npm start
```

### Production Deployment
1. Build frontend: `npm run build`
2. Set production environment variables
3. Deploy using your preferred hosting (Vercel, AWS, Azure, etc.)
4. Ensure Qdrant and Valkey are running in production

## 📄 License

ISC

## 👨‍💻 Author

Pankaj Singh

## 📞 Support & Contributions

For issues, questions, or contributions, please open an issue or submit a pull request.

## 🔗 Related Resources

- [LangChain Documentation](https://js.langchain.com/)
- [Qdrant Vector Database](https://qdrant.tech/)
- [OpenAI API](https://platform.openai.com/)
- [Next.js Documentation](https://nextjs.org/docs)
- [Express.js Documentation](https://expressjs.com/)
- [BullMQ Documentation](https://docs.bullmq.io/)

---

**Last Updated**: June 2026
