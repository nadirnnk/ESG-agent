##Emissions Analysis & Insights Agent

This project builds an AI-powered pipeline for extracting, embedding, storing, and querying emissions-related data from multiple sources (PDF, CSV, JSON). It combines Qwen embeddings, FAISS similarity search, and Gemini API for structured extraction.

##Features

Extract text from PDFs and chunk it.
Generate embeddings with Qwen and store in FAISS.
Extract tabular data from reports as JSON (Gemini).
Query agent: decompose user query → run CSV/PDF/JSON sub-queries → synthesize final answer.

##Setup

1. Install dependencies

```bash
pip install -r requirements.txt
```

2. Set Gemini API key

```bash
export GOOGLE_API_KEY="your_api_key_here"   # Linux / macOS
setx GOOGLE_API_KEY "your_api_key_here"     # Windows PowerShell
```    

3. Update file paths
Replace file paths in the code with your own data locations
