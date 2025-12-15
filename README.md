# 🤖 RAG Agent with n8n

This Multi-Document RAG Agent is a sophisticated n8n workflow that combines document processing, vector embeddings, and conversational AI to create an intelligent document query system. Perfect for organizations looking to build AI-powered knowledge bases, customer support systems, or internal documentation assistants.

![Workflow Preview](assets/preview1.png)
![Chat Preview](assets/preview2.png)
![Database Structure](assets/preview3.png)

---

### Key Capabilities
- 📄 Automatic document ingestion from Google Drive
- 🧠 Vector-based semantic search using Supabase
- 💬 Context-aware conversations with memory persistence
- 🔄 Batch processing for multiple documents
- 🎯 Accurate responses with hallucination prevention

---

## ✨ Features

### 🚀 Core Features
- **Automated Document Processing**: Fetches and processes documents from specified Google Drive folders
- **Vector Embeddings**: Converts documents to searchable embeddings using OpenAI's embedding models
- **Intelligent Retrieval**: Uses semantic search to find relevant document sections
- **Conversational Memory**: Maintains conversation history using PostgreSQL
- **Agent-Based Response**: AI agent that retrieves information before responding
- **Hallucination Prevention**: Explicitly instructs AI not to fabricate answers

### 🛡️ Advanced Capabilities
- Batch processing of multiple documents
- Binary file support (PDFs, DOCX, etc.)
- Customizable retrieval parameters
- Session-based conversation tracking
- Scalable vector storage with Supabase

---

## 🏗️ Architecture

### Workflow Components

```
Google Drive → Document Loader → Vector Storage → AI Agent ← Chat Interface
                                        ↓                ↑
                                   Supabase DB    OpenAI GPT-4o-mini
                                                         ↓
                                                  PostgreSQL Memory
```

### Two Main Flows

#### 1. **Document Ingestion Flow** (Manual Trigger)
#### 2. **Query & Response Flow** (Chat Trigger)

---

## ⚙️ How It Works

### Document Processing Pipeline

1. **Trigger**: Manual execution starts the ingestion process
2. **File Discovery**: Searches specified Google Drive folder
3. **Download**: Retrieves files in binary format
4. **Batch Processing**: Loops through each document individually
5. **Document Loading**: Default data loader extracts content
6. **Embedding Generation**: OpenAI creates vector embeddings
7. **Storage**: Vectors stored in Supabase with `match_documents` query function

### Conversational AI Pipeline

1. **User Query**: Message received via chat webhook
2. **Context Retrieval**: AI agent calls Supabase vector store tool
3. **Semantic Search**: Finds most relevant document chunks
4. **Memory Check**: Retrieves conversation history from PostgreSQL
5. **Response Generation**: GPT-4o-mini generates informed response
6. **Memory Update**: Conversation saved for future context

---

## 📦 Prerequisites

- n8n instance (self-hosted or cloud)
- Google Drive account with API access
- Supabase account with project created
- PostgreSQL database (can use Supabase's built-in Postgres)
- OpenAI API account with credits

---

## 🔐 Required Credentials

You'll need to configure the following credentials in n8n:

### 1. **Google Drive OAuth2 API**
- Name: `Google Drive account`
- Scopes: Drive API read access
- Used for: File listing and downloading

### 2. **Supabase API**
- Name: `Supabase account`
- Service Role Key required
- Used for: Vector storage and retrieval

### 3. **OpenAI API**
- Name: `OpenAi account`
- API Key with access to:
  - Embedding models (text-embedding-ada-002)
  - GPT-4o-mini
- Used for: Embeddings and chat completions

### 4. **PostgreSQL Database**
- Name: `Postgres account`
- Connection details for memory storage
- Can use Supabase's built-in PostgreSQL

---

## 🛠️ Installation & Configuration

### Step 1: Import Workflow
*Note: The workflow JSON is proprietary.*

### Step 2: Configure Credentials
1. Add all required credentials in n8n's credential manager
2. Assign credentials to respective nodes

### Step 3: Update Google Drive Folder
1. Open "Search files and folders" node
2. Update `folderId` parameter to your target folder
3. Current value: `1dvnUf1J09-q0dJ4kdv_vGplD8J0Zwsx2`

### Step 4: Configure Supabase
1. Update Supabase connection details
2. Ensure `documents` table exists
3. Verify `match_documents` function is created

### Step 5: Test Document Ingestion
1. Execute workflow manually
2. Check Supabase table for embedded documents
3. Verify batch processing completed

### Step 6: Activate Chat Interface
1. Activate the workflow
2. Copy the chat webhook URL
3. Test with sample queries

---

## 💡 Usage

### Ingesting Documents

1. Place documents in the configured Google Drive folder
2. Execute the workflow manually using "Execute workflow" trigger
3. Monitor the batch processing loop
4. Verify documents appear in Supabase

### Querying Documents

1. Access the chat interface via the webhook URL
2. Ask questions about your documents
3. The AI agent will:
   - Search the vector database
   - Retrieve relevant chunks
   - Generate informed responses
   - Remember conversation context

### Example Queries

```
"What are the key features mentioned in the product documentation?"
"Summarize the financial report from Q3"
"What does the policy say about remote work?"
```

---

## 🛠️ Technical Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Orchestration | n8n | Workflow automation |
| Vector Database | Supabase (pgvector) | Embedding storage & retrieval |
| Memory Store | PostgreSQL | Conversation history |
| LLM | OpenAI GPT-4o-mini | Response generation |
| Embeddings | OpenAI text-embedding | Document vectorization |
| Document Source | Google Drive | File storage |
| Agent Framework | LangChain (via n8n) | AI agent orchestration |

---

## 📊 Node Configuration Details

### Key Node Settings

**Supabase Vector Store (Insert Mode)**
- Mode: Insert
- Table: `documents`
- Query: `match_documents`

**Supabase Vector Store (Retrieve Mode)**
- Mode: Retrieve as Tool
- Tool Description: "Call this tool to look up for the answers from pdfs, don't hallucinate in case you don't find any relevant answer then simply say 'I dont know'."

**OpenAI Chat Model**
- Model: gpt-4o-mini
- Optimized for cost and performance

**Embeddings**
- Model: text-embedding-ada-002 (default)
- Dimensions: 1536

---

## 📞 Contact & Purchase

This workflow is a premium solution designed for production environments. 

### Get Access

Interested in purchasing this workflow or need customization?

**📧 Email**: [adeelmemon096@yahoo.com](mailto:adeelmemon096@yahoo.com)  
**📱 WhatsApp**: +923147116890  
**💼 LinkedIn**: [linkedin.com/in/adeeliqbalmemon](https://linkedin.com/in/adeeliqbalmemon)  
**🐙 GitHub**: [@adeel-iqbal](https://github.com/adeel-iqbal)

### What's Included

- Complete n8n workflow JSON
- Database schema and setup scripts
- Configuration documentation
- Basic implementation support
- Update notifications for major improvements

### Custom Development

Need a tailored solution? I offer:
- Custom workflow development
- Integration with your existing systems
- Advanced RAG implementations
- Consultation and training
- Ongoing support packages

---

## 📄 License

This workflow is proprietary software. Unauthorized distribution or modification is prohibited.

© 2025 Adeel Iqbal Memon. All rights reserved.

---

## ⭐ Support

If you find this workflow valuable, please consider:
- Sharing with your network
- Providing feedback for improvements
- Leaving a testimonial

---

**Built with ❤️ using n8n, OpenAI, and Supabase**
