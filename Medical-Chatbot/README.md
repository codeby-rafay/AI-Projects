# Medical Chatbot

An intelligent medical question-answering chatbot powered by Retrieval-Augmented Generation (RAG) technology. This application combines the capabilities of large language models with medical knowledge bases to provide accurate and context-aware medical information.

## Features

- **RAG-Based Architecture**: Retrieves relevant medical context before generating answers for improved accuracy
- **PDF Support**: Loads and processes medical documents in PDF format
- **Vector Embeddings**: Uses HuggingFace embeddings for semantic understanding
- **Real-time Chat Interface**: Interactive web-based chat interface for user queries
- **OpenAI Integration**: Leverages OpenAI's language models for natural language understanding and generation
- **Pinecone Vector Database**: Efficient semantic search through large medical document collections

## Technology Stack

- **Backend**: Flask
- **LLM Framework**: LangChain
- **Vector Database**: Pinecone
- **Language Model**: OpenAI GPT
- **Embeddings**: HuggingFace (sentence-transformers/all-MiniLM-L6-v2)
- **Document Processing**: PyPDF
- **Frontend**: HTML/CSS

## Project Structure

```
Medical-Chatbot/
├── app.py                 # Main Flask application
├── store_index.py         # Script to create and store embeddings in Pinecone
├── requirements.txt       # Project dependencies
├── setup.py              # Project setup configuration
├── src/
│   ├── __init__.py
│   ├── helper.py         # PDF loading and text splitting utilities
│   ├── prompt.py         # System prompts for the chatbot
│   └── __pycache__/
├── static/
│   └── style.css         # Frontend styling
├── templates/
│   └── chat.html         # Chat interface HTML
├── research/
│   └── trials.ipynb      # Research and experimentation notebook
└── Data/                 # Directory for medical PDF documents
```

## Prerequisites

- Python 3.8 or higher
- OpenAI API Key
- Pinecone API Key

## Installation

1. **Clone the repository** (or navigate to the project directory)

2. **Create a virtual environment** (recommended):
   ```bash
   python -m venv venv
   source venv/Scripts/activate  # On Windows
   # or
   source venv/bin/activate      # On macOS/Linux
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables**:
   Create a `.env` file in the root directory with:
   ```
   OPENAI_API_KEY=your_openai_api_key
   PINECONE_API_KEY=your_pinecone_api_key
   ```

## Setup Instructions

### 1. Prepare Medical Data

Place your medical PDF documents in the `Data/` directory.

### 2. Create and Store Index

Run the `store_index.py` script to:
- Load PDF documents from the `Data/` directory
- Split documents into chunks
- Generate embeddings using HuggingFace
- Store embeddings in your Pinecone index

```bash
python store_index.py
```

### 3. Run the Application

Start the Flask development server:

```bash
python app.py
```

The application will be accessible at `http://localhost:5000`

## Usage

1. Open the web interface in your browser
2. Type your medical questions in the chat interface
3. The chatbot will retrieve relevant context from the medical documents and provide answers
4. Answers are concise (maximum 3 sentences) and based on the retrieved medical context

## How It Works

1. **Document Processing**: Medical PDFs are loaded and split into manageable chunks
2. **Embedding Generation**: Text chunks are converted to embeddings using HuggingFace models
3. **Vector Storage**: Embeddings are stored in Pinecone for efficient retrieval
4. **Query Processing**: User questions are converted to embeddings and matched against stored documents
5. **Answer Generation**: Retrieved context is combined with OpenAI's language model to generate accurate answers

## Configuration

- **Embedding Model**: `sentence-transformers/all-MiniLM-L6-v2` (384 dimensions)
- **Chunk Size**: 500 characters
- **Chunk Overlap**: 20 characters
- **LLM Temperature**: 0.4 (for balanced creativity and accuracy)
- **Max Tokens**: 500
- **Retrieval Top-K**: 3 similar documents

## Important Notes

- The chatbot uses retrieval-augmented generation, meaning it can only answer questions based on the medical documents provided
- If the answer is not found in the knowledge base, the chatbot will state that it doesn't know
- Ensure API keys are kept secure and never committed to version control

## Future Improvements

- Support for additional document formats (DOCX, TXT, etc.)
- Advanced filtering and search capabilities
- Conversation history and context management
- Multi-language support
- Performance optimization and caching
- Admin panel for document management

## License

This project is provided as-is for educational and research purposes.

## Support

For issues or questions, please refer to the documentation or contact the project maintainers.
