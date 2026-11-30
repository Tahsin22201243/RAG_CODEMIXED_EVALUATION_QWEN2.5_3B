
# RAG_CODEMIXED_EVALUATION_QWEN2.5_3B

### Multilingual and Code-Mixed RAG Evaluation for Higher Education

A university-level Retrieval-Augmented Generation (RAG) evaluation system designed to evaluate question-answering performance across **English, Bangla, and Banglish** in the higher education domain.

This project investigates how effectively RAG systems retrieve relevant academic information and generate accurate, context-grounded answers when student queries are expressed in different languages, including code-mixed Bangla-English (Banglish).

---

## Overview

Students in Bangladesh frequently communicate using Banglish, combining Bangla and English written in Latin characters. However, university academic documents, regulations, syllabi, and institutional resources are predominantly written in English.

This language mismatch creates challenges for information retrieval systems, particularly when students use informal spellings, transliteration variations, or code-mixed expressions.

This project evaluates a multilingual RAG pipeline using semantically similar academic queries expressed in:

- English
- Bangla (বাংলা)
- Banglish (Bangla written using English characters)

The system retrieves relevant information from university academic documents and generates answers using a Large Language Model (LLM) based on the retrieved context.

---

## Research Objectives

- Evaluate RAG performance across English, Bangla, and Banglish queries.
- Investigate the impact of code-switching and transliteration on retrieval performance.
- Measure retrieval quality and answer-generation accuracy.
- Evaluate multilingual embedding performance against English academic documents.
- Examine the reliability and grounding of generated answers.
- Identify challenges associated with Banglish queries in higher education.

---

## System Architecture

The system follows a Retrieval-Augmented Generation pipeline involving document processing, embedding generation, vector-based retrieval, answer generation, and evaluation.

```mermaid
flowchart TD
    A[University Academic Documents] --> B[Document Processing]
    B --> C[Text Extraction and Chunking]
    C --> D[BGE-M3 Embedding Model]
    D --> E[FAISS Vector Database]

    F[English Query] --> I[Query Embedding]
    G[Bangla Query] --> I
    H[Banglish Query] --> I

    I --> E
    E --> J[Top-K Context Retrieval]
    J --> K[Qwen2.5-3B-Instruct]
    K --> L[Generated Answer]
    L --> M[Evaluation]
```

### Pipeline Components

1. **Document Processing:** Extracts text from academic documents.
2. **Chunking:** Divides documents into smaller searchable segments.
3. **Embedding Generation:** Converts documents and queries into vector representations.
4. **Vector Database:** Stores document embeddings using FAISS.
5. **Retrieval:** Retrieves the most relevant academic context for each query.
6. **Answer Generation:** Uses Qwen2.5-3B-Instruct to generate context-grounded responses.
7. **Evaluation:** Measures retrieval and generation performance across the three language categories.

---

## Technologies Used

| Component | Technology |
|---|---|
| Programming Language | Python |
| Embedding Model | BAAI/bge-m3 |
| Vector Database | FAISS |
| Language Model | Qwen2.5-3B-Instruct |
| Document Processing | PDF text extraction |
| Retrieval | Dense vector similarity search |
| Evaluation | Retrieval and generation metrics |
| Dataset Format | CSV / JSON / JSONL |

---

## Dataset

The evaluation dataset consists of university-related academic question-answer pairs designed to represent student queries across multiple languages.

Each question is represented in three language forms:

| Language | Example |
|---|---|
| English | What is the prerequisite for Data Structures? |
| Bangla | ডাটা স্ট্রাকচার কোর্সের পূর্বশর্ত কী? |
| Banglish | Data Structures course er prerequisite ki? |

The dataset preserves the semantic meaning of questions across language variations, enabling comparative evaluation of retrieval and generation performance.

### Dataset Fields

- ID
- English Query
- Bengali Query
- Banglish Query
- Expected Answer (Ground Truth)
- Retrieved Context
- Retrieval Accuracy
- Generation Accuracy
- Notes

---

## Evaluation Metrics

### Retrieval Evaluation

- **Hit@K:** Checks whether a relevant document appears within the top K retrieved results.
- **Recall@K:** Measures the proportion of relevant documents retrieved.
- **MRR (Mean Reciprocal Rank):** Evaluates the ranking position of the first relevant result.

### Generation Evaluation

- **Exact Match (EM):** Measures exact agreement between generated and reference answers.
- **Token-level F1:** Measures token overlap between generated and reference answers.
- **Answer Accuracy:** Evaluates the correctness of generated answers.
- **Groundedness:** Evaluates whether answers are supported by retrieved context.

### Comparative Analysis

Performance is analyzed across:

- English queries
- Bangla queries
- Banglish queries
- Overall multilingual performance

---

## Experimental Workflow

1. Load university academic documents.
2. Extract and preprocess document text.
3. Divide documents into chunks.
4. Generate embeddings using BGE-M3.
5. Store embeddings in a FAISS index.
6. Load the evaluation dataset.
7. Process English, Bangla, and Banglish queries.
8. Retrieve relevant academic contexts.
9. Generate answers using Qwen2.5-3B-Instruct.
10. Evaluate retrieval and generation results.
11. Save predictions and evaluation metrics.
12. Compare performance across languages.

---

## Project Structure

```text
RAG_CODEMIXED_EVALUATION_QWEN2.5_3B/
├── dataset/
│   └── evaluation_dataset.csv
├── documents/
│   └── university_pdfs/
├── embeddings/
├── vector_db/
│   └── faiss_index/
├── results/
│   ├── metrics_overall.csv
│   ├── metrics_by_language.csv
│   └── predictions.jsonl
├── src/
│   ├── document_processing.py
│   ├── embedding.py
│   ├── retrieval.py
│   ├── generation.py
│   └── evaluation.py
├── notebooks/
├── requirements.txt
└── README.md
```

*Note: This is a suggested structure and may differ from the actual repository implementation.*

---

## Research Significance

This project investigates the challenges of multilingual and code-mixed information retrieval in university-level question-answering systems.

It explores:

- How language variation influences semantic retrieval.
- Whether Banglish queries can retrieve relevant English academic documents.
- Limitations of multilingual embedding models in code-mixed environments.
- The relationship between retrieval quality and answer-generation accuracy.
- The potential of RAG systems to improve access to university information in multilingual environments.

---

## Reproducibility

The project aims to support reproducible experimentation through the availability of source code, datasets, configurations, evaluation outputs, and model-related resources.

Researchers can inspect the implementation, reproduce experiments where resources permit, and extend the evaluation to other embedding models, LLMs, or higher education datasets.

---

## Research Context

**Evaluating the Efficacy of RAG Systems on Code-Switched (Banglish) Queries in Higher Education Settings.**

This research explores Retrieval-Augmented Generation in a multilingual academic environment, focusing on English, Bengali, and Banglish query representations.

---

## Author

**H. M. Tahsin Sheikh**  
**Md. Younus Talukder**  
**Ishrat Jahan Shammi**  
Department of Computer Science and Engineering  
University of Asia Pacific (UAP), Bangladesh

---

## Acknowledgements

This research utilizes open-source embedding models, vector search technologies, and language models to explore multilingual retrieval and question-answering in higher education.

---

## License

Specify an appropriate license if you intend to permit reuse, modification, or distribution of this repository.
