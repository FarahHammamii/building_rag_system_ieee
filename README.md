# From Chaos to Context:Building and Debugging RAG systems

## Workshop Overview
This workshop builds a complete Retrieval-Augmented Generation (RAG) system on real-world, messy job posting data from Tunisia and North Africa. The dataset includes scraped content, encoding errors, duplicates, and mixed languages (Arabic, French, and English).

## Workshop Link
[Canva Presentation](https://canva.link/1dd9hrxek4nqvnq)

## What You Will Build
- Data cleaning pipeline for multilingual, noisy text
- Structure-aware document chunking
- Multilingual embeddings and vector search with FAISS
- Grounded generation using Groq LLM
- Debugging tools to diagnose RAG failures

## Workshop Structure

### Part 1: Data Exploration
Load raw job postings and diagnose data quality issues including encoding errors, HTML tags, duplicates, and mixed languages.

### Part 2: Data Cleaning
Build a production-quality cleaning pipeline using ftfy, html unescaping, regex patterns, and deduplication strategies.

### Part 3: Document Chunking
Implement structure-aware chunking that preserves section boundaries (Description, Requirements, Benefits) and attaches metadata to each chunk.

### Part 4: Embeddings and Vector Search
Compare English-only vs multilingual embedding models, build FAISS indexes, and understand vector similarity.

### Part 5: LLM Integration
Set up Groq API, build grounded prompts with source citation requirements, and generate answers.
[Create your Groq API key](https://console.groq.com/keys)

### Part 6: Complete RAG Pipeline
Assemble all components into a working RAG system with retrieval and generation.

### Part 7: Bad RAG Demonstration
Compare good vs bad RAG implementations to understand the impact of poor engineering decisions.

### Part 8: Debugging Toolkit
Build systematic debugging tools including retrieval analysis, context quality checks, and grounding scores.

## Key Technical Concepts Explained

### Why Deduplication Matters
Duplicate job postings waste compute resources, bias search results, and cause LLMs to repeat the same information.

### Structure-Aware Chunking vs Other Methods
| Method | Description | When to Use |
|--------|------------|------------|
| Simple Chunking | Fixed character length | Never recommended |
| Recursive Chunking | Multiple split points | Unknown structure |
| Overlapping Chunking | Sliding window | Long text |
| Structure-Aware Chunking | Splits by sections | Structured documents |

### Context Anchor
A short prefix added to each chunk to identify the source document.

### Metadata and Metadata Filtering
Metadata is attached to chunks. Filtering happens before vector search.

### FAISS IndexFlatIP
Brute-force similarity search comparing query vector with all vectors.


### Diversity Filtering
Ensures results come from different documents.

### Symptom-Based Debugging
| Symptom | Issue | Fix |
|--------|------|-----|
| Low scores | Out-of-domain | Check data |
| Wrong answers | Bad chunking | Fix chunks |
| Low grounding | LLM issue | Improve prompt |

### Grounding vs Context Quality
- Context Quality: keyword coverage
- Grounding Score: answer faithfulness

## Setup Instructions

### Install Dependencies
```bash
pip install sentence-transformers faiss-cpu groq pandas numpy matplotlib seaborn langdetect ftfy rich
```

### Required Files
- tunisian_jobs_raw.jsonl
- Groq API key

### Run the Workshop
- Open in Google Colab
- Mount Drive
- Run cells
- Add API key

## Additional Features

### Qdrant Integration
```bash
docker run -p 6333:6333 qdrant/qdrant
pip install qdrant-client
```

### Other Production Additions
- Hybrid search
- Streaming responses
- Evaluation pipelines
- Monitoring systems

## Key Takeaways
- Data quality > model size
- Chunking is critical
- Multilingual requires multilingual embeddings
- LLMs don't fix bad pipelines
- Debugging is essential

## License
Educational use only.
Thank You IEEE FSB Branch
