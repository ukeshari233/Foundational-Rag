# PDF-Based RAG Application

A Retrieval-Augmented Generation (RAG) application that allows users to ask questions about PDF documents and receive context-based answers using LangChain, Gemini Embeddings, ChromaDB, and Groq LLM.

## Tech Stack

- Python
- Google Colab
- LangChain
- Gemini Embeddings (`gemini-embedding-2-preview`)
- ChromaDB
- Groq LLM (`openai/gpt-oss-20b`)
- PyPDFLoader

## Workflow

1. **PDF Loading:** Extract text from PDF documents using PyPDFLoader.
2. **Text Splitting:** Divide documents into smaller chunks using RecursiveCharacterTextSplitter.
3. **Embeddings:** Convert text chunks into vector embeddings using Gemini.
4. **Vector Storage:** Store embeddings in ChromaDB.
5. **Retrieval:** Retrieve relevant document chunks using similarity search.
6. **Generation:** Use Groq LLM to generate answers based on retrieved context.

## Key Features

- PDF document processing
- Semantic similarity search
- Context-based question answering
- Persistent vector storage
- LangChain LCEL pipeline using RunnableParallel and RunnableLambda

## Architecture

PDF → Text Splitting → Gemini Embeddings → ChromaDB → Retriever → Prompt Template → Groq LLM → Answer

## Environment

Developed and tested in Google Colab.

API credentials required:
- GOOGLE_API_KEY
- GROQ_API_KEY

## Future Improvements

- Streamlit user interface
- Multiple PDF uploads
- Chat history
- Source document citations

## Author

Uttam Keshari
