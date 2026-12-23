# Cybersecurity Analysis & Intelligent Assistance

An academic project exploring **NLP, Transformers, Machine Learning, Knowledge Graphs, RAG and GraphRAG** to analyze cybersecurity information and build an intelligent assistance system.

## Project Overview

This project develops an experimental cybersecurity analysis pipeline organized into three main components:

- **BO1 – Text Analysis & Classification:** Extracts cybersecurity information from a question-answer dataset, identifies MITRE ATT&CK tactics through multi-label classification, and detects named entities using a hybrid NER pipeline.
- **BO2 – Knowledge Graph:** Builds a heterogeneous graph connecting documents, MITRE ATT&CK tactics and cybersecurity entities. It explores graph centrality, community detection, attack-chain relationships and link prediction.
- **BO3 – GraphRAG Assistant:** Combines semantic and lexical retrieval with graph-based context enrichment to generate contextual answers to cybersecurity questions.

## Key Features

- Cybersecurity text preprocessing and NLP.
- Multi-label classification of the 14 MITRE ATT&CK tactics.
- Named Entity Recognition (NER) for CVEs, IP addresses, malware, software, techniques and other entities.
- Fine-tuning of DistilBERT for cybersecurity text classification.
- Knowledge Graph construction and analysis.
- Heterogeneous Graph Transformer (HGT) for link prediction.
- Hybrid information retrieval using dense and lexical search.
- Retrieval-Augmented Generation (RAG) and GraphRAG.
- Context-aware question answering using Qwen.

## Technologies & Tools

| Category | Technologies |
|---|---|
| Programming | Python |
| NLP | spaCy, Transformers |
| Language Models | DistilBERT, Qwen2.5-1.5B-Instruct |
| Embeddings | Sentence Transformers (all-MiniLM-L6-v2) |
| Machine Learning | Scikit-learn |
| Deep Learning | PyTorch, PyTorch Geometric |
| Knowledge Graph | NetworkX |
| Vector Search | FAISS |
| Information Retrieval | TF-IDF, Reciprocal Rank Fusion (RRF) |
| Cybersecurity Framework | MITRE ATT&CK |
| Vulnerability Data | National Vulnerability Database (NVD) |

## Project Architecture

```text
Cybersecurity Dataset
        |
        v
  BO1 - Text Analysis
  - Preprocessing
  - MITRE ATT&CK Classification
  - Named Entity Recognition
        |
        v
  BO2 - Knowledge Graph
  - Graph Construction
  - Community Detection
  - Link Prediction (HGT)
        |
        v
  BO3 - GraphRAG Assistant
  - Document Chunking
  - Dense Retrieval (FAISS)
  - Lexical Retrieval (TF-IDF)
  - Hybrid Ranking (RRF)
  - Graph Context Enrichment
        |
        v
  Contextual Answer Generation
```

## Experimental Results

The saved experimental results include:

- **Classification:** Comparison of TF-IDF, MiniLM and DistilBERT approaches.
- **Knowledge Graph:** 79 nodes and 792 edges in the co-occurrence graph.
- **Link Prediction:** HGT combining graph structure and textual features achieved an average AUC of 0.857 across three splits.
- **Hybrid Retrieval:** Precision@5 of 0.605 using the hybrid similarity approach.

*Note: These results come from the saved notebook execution. Some evaluations rely on automatically generated labels and should not be interpreted as expert-validated performance.*


## References

- [MITRE ATT&CK](https://attack.mitre.org/)
- [Hugging Face Transformers](https://huggingface.co/docs/transformers)
- [Sentence Transformers](https://www.sbert.net/)
- [FAISS](https://github.com/facebookresearch/faiss)
- [National Vulnerability Database](https://nvd.nist.gov/)

---

**Academic Project – Advanced Learning for Text and Graph Data | 2026–2027**
