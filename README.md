# RAG for Beginners

A comprehensive learning repository demonstrating Retrieval-Augmented Generation (RAG) techniques and implementations from foundational concepts to advanced strategies.

## 📖 Overview

This repository provides hands-on examples of building RAG systems using LangChain, Chroma vector databases, and various LLM providers. It covers the complete RAG pipeline including document ingestion, retrieval, reranking, and response generation, with multiple retrieval strategies and optimization techniques.

## 🎯 Learning Path

The numbered Python scripts and notebooks form a progressive learning journey:

### Foundational RAG Pipeline
1. **1_ingestion_pipeline.py** - Load documents and create embeddings with Chroma
2. **2_retrieval_pipeline.py** - Basic retrieval from vector database
3. **3_answer_generation.py** - Generate answers using retrieved context

### Advanced Generation Techniques
4. **4_history_aware_generation.py** - Incorporate conversation history in responses
5. **5_recursive_character_text_splitter.py** - Advanced text chunking with recursive splitting
6. **6_semantic_chunking.py** - Intelligent chunking based on semantic meaning
7. **7_agentic_chunking.py** - Agentic approach to content chunking

### Retrieval Optimization
9. **9_retrieval_methods.py** - Multiple retrieval strategies comparison
10. **10_multi_query_retrieval.py** - Generate multiple queries for better retrieval
11. **11_reciprocal_rank_fusion.py** - Combine multiple retrieval results
12. **12_hybrid_search.ipynb** - Hybrid search combining dense and sparse retrieval

### Advanced Features
13. **13_reranker.ipynb** - Rerank retrieved documents for better relevance
8. **8_multi_modal_rag.ipynb** - Handle images and text in RAG pipeline

## 🚀 Quick Start

### Prerequisites
- Python 3.8+
- pip or conda

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/rag-for-beginners.git
cd rag-for-beginners
```

2. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Set up environment variables:
```bash
cp .env.example .env
# Edit .env with your API keys (OpenAI, Cohere, HuggingFace, etc.)
```

### Running Examples

Execute any Python script:
```bash
python 1_ingestion_pipeline.py
python 2_retrieval_pipeline.py
```

For Jupyter notebooks:
```bash
jupyter notebook 12_hybrid_search.ipynb
```

## 📋 Key Components

### Document Ingestion (`docs/` folder)
make a folder namely 'docs' and add all sample documents for testing RAG functionality:
- Google.txt
- Microsoft.txt
- Nvidia.txt
- SpaceX.txt
- Tesla.txt

### Vector Database
- **Chroma**: Vector database for storing and retrieving embeddings
- Database location: `db/chroma_db/`

### Embeddings
- HuggingFace embeddings (free, no API key required)
- Compatible with OpenAI embeddings

### LLM Providers Supported
- OpenAI (GPT-3.5, GPT-4)
- Cohere
- HuggingFace
- Local models

## 🔑 Key Concepts Covered

- **Vector Embeddings**: Convert text to numerical representations
- **Semantic Search**: Find relevant documents based on meaning
- **Text Chunking**: Split documents optimally for retrieval
- **Retrieval Strategies**: Compare different methods (BM25, dense, hybrid)
- **Reranking**: Improve relevance of retrieved results
- **Multi-query Retrieval**: Generate multiple queries for better coverage
- **Conversation History**: Maintain context across interactions
- **Multi-modal RAG**: Handle both text and images

## 📦 Dependencies

Key packages used:
- **LangChain**: Framework for building RAG applications
- **Chroma**: Vector database for embeddings
- **HuggingFace**: Pre-trained models and embeddings
- **Cohere**: API for advanced NLP tasks
- **BeautifulSoup4**: HTML/XML parsing
- **Python-dotenv**: Environment variable management

See `requirements.txt` for complete list.

## 💡 Best Practices Demonstrated

1. **Separation of Concerns**: Distinct scripts for ingestion, retrieval, and generation
2. **Modular Architecture**: Reusable components for different RAG tasks
3. **Error Handling**: Robust document loading and processing
4. **Embedding Strategies**: Multiple approaches to representation learning
5. **Retrieval Optimization**: Techniques to improve search quality
6. **Scalability**: Design patterns for handling large document collections


## 📝 License

This project is open source and available under the MIT License.

## 🎓 Learning Goals

By exploring this repository, you'll learn:
- ✅ How to build end-to-end RAG systems
- ✅ Vector database concepts and usage
- ✅ Text preprocessing and chunking strategies
- ✅ Multiple retrieval and ranking approaches
- ✅ Integration with various LLM providers
- ✅ Production-ready RAG patterns

## ⚠️ Notes

- First run will download embeddings models (~1GB)
- Document database will be created in `db/` on first run
- Some examples require API keys for LLM services
- Jupyter notebooks require `jupyter` installation

---

**Start with script #1 and progress sequentially to build a complete understanding of RAG systems!**
S
