# NIST Cybersecurity RAG Assistant

Ask cybersecurity questions and get answers grounded in official NIST publications. Uses Retrieval-Augmented Generation (RAG) to provide accurate, source-cited responses.

## What It Does

Instead of relying on generic AI knowledge, this system:
1. Searches through NIST SP 1800 security documents
2. Finds relevant sections for your question
3. Uses those sections to generate accurate answers
4. Shows you exactly which documents were used

**Example:**
```
Q: "How do I harden my systems?"
A: [Answer based on NIST guidelines]

Sources:
- NIST SP 1800-15: Securing Small-Business Networks
- NIST SP 1800-21: Mobile Device Security
```

## Tech Stack

- **LLM**: Mistral-7B-Instruct (4-bit quantized for efficiency)
- **Embeddings**: Sentence-Transformers
- **Vector Search**: FAISS
- **Framework**: LangChain
- **Data**: Web-scraped NIST SP 1800 PDFs

## Setup

```bash
# Install dependencies
pip install torch transformers bitsandbytes
pip install langchain langchain_community faiss-cpu
pip install sentence-transformers beautifulsoup4 PyPDF2

# Run the pipeline
python scrape.py      # Download NIST PDFs
python embeddings.py  # Create vector index
python chatbot.py     # Ask questions
```

## How It Works

```
User Question → Find Similar Docs (FAISS) → Pass to LLM → Get Answer + Sources
```

**Three Scripts:**
1. `scrape.py` - Downloads and extracts text from NIST PDFs
2. `embeddings.py` - Converts text to searchable vectors
3. `chatbot.py` - Retrieves context and generates answers

## Key Features

✅ Answers grounded in real NIST documents (no hallucination)  
✅ Automatic source citations  
✅ Runs on consumer GPUs (~4GB VRAM)  
✅ Fast retrieval (<100ms) + generation (2-5s)

## Project Structure

```
├── scrape.py              # Web scraper
├── embeddings.py          # Vector index creation
├── chatbot.py             # Q&A system
└── Data/
    ├── PDF/              # Downloaded PDFs
    ├── TEXT/             # Processed text
    └── EMBEDDINGS/       # FAISS index
```

## Limitations

- NIST SP 1800 series only (not full NIST catalog)
- No conversation memory between queries
- Requires GPU for reasonable speed

## Future Improvements

- Add more data sources (MITRE ATT&CK, CIS Benchmarks)
- Build simple Gradio/Streamlit UI
- Implement hybrid search (semantic + keyword)
- Add conversation memory



**Built with:** Python · PyTorch · LangChain · FAISS · Mistral-7B