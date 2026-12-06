# AuroraStay Hotels – AI-Powered RAG Question Answering System

## Project Overview

AuroraStay is an AI-powered, Retrieval-Augmented Generation (RAG) prototype designed to help hotel staff retrieve and interpret information from internal hotel policy and operational documents.

The system allows staff to submit natural-language questions and receive concise answers grounded in the supplied documentation, together with the relevant supporting passages.

Its objective is to reduce manual document searches, improve response consistency and support more efficient hotel operations.

## Key Features

- Natural-language question answering.
- Semantic retrieval of relevant policy information.
- FAISS vector database for document retrieval.
- Hugging Face sentence embeddings.
- OpenAI GPT-4o-mini for answer generation.
- Supporting evidence displayed alongside generated answers.
- Configurable retrieval and generation parameters.
- Flask REST API backend.
- Streamlit user interface.

## System Architecture

The solution follows a modular architecture:

1. **Document layer:** Four AuroraStay policy and operational documents provide the knowledge base.
2. **Embedding layer:** The `HarishMaths/Hotel-Policy-Embedding` model converts document content into vector representations.
3. **Vector database:** FAISS stores the vectors and enables similarity-based retrieval.
4. **Retrieval layer:** Relevant document passages are selected in response to user queries.
5. **Generation layer:** GPT-4o-mini generates answers using the retrieved evidence.
6. **Backend API:** Flask exposes endpoints for retrieval and answer generation.
7. **Frontend:** Streamlit provides an interface for staff to submit questions and inspect answers and supporting passages.

## Technology Stack

| Component | Technology |
|---|---|
| Programming language | Python |
| Backend | Flask |
| Frontend | Streamlit |
| Vector database | FAISS |
| Embedding model | Hugging Face |
| Language model | OpenAI GPT-4o-mini |
| RAG framework | LangChain |
| API communication | REST / JSON |
| Containerisation | Docker |
| Source control | GitHub |

## Repository Structure

```text
aurora-stay-qna/
│
├── backend/
│   ├── app.py
│   ├── rag_utils.py
│   ├── requirements.txt
│   ├── Dockerfile
│   └── faiss_index/
│
├── frontend/
│   ├── app.py
│   ├── requirements.txt
│   └── Dockerfile
│
└── Low_Code_Notebook.ipynb
```

## API Endpoints

The Flask backend provides three principal endpoints:

| Endpoint | Function |
|---|---|
| `POST /v1/relevant_chunks` | Retrieves relevant document passages |
| `POST /v1/answer` | Returns a generated answer |
| `POST /v1/answer_with_relevant_chunks` | Returns the answer and supporting passages |

The answer-generation endpoints accept parameters including the query, number of retrieved chunks, model name, temperature and maximum token count.

## Evaluation and Results

The prototype was evaluated using a test set of 10 questions.

The observed results were:

| Evaluation metric | Average score |
|---|---:|
| Faithfulness | 0.87 |
| Contextual Recall | 0.59 |
| Contextual Precision | 0.48 |
| Answer Relevancy | 0.56 |

Operational classification of the test cases:

- 40% qualified for automatic answers.
- 30% required assisted review.
- 30% required manual lookup.

The results demonstrate promising answer faithfulness, while identifying retrieval precision and recall as areas requiring further optimisation.

## Deployment and Configuration

The backend and frontend each include a Dockerfile and a separate requirements file.

The backend requires an OpenAI API key supplied through the `OPENAI_API_KEY` environment variable.

The backend also loads the saved FAISS vector index and the Hugging Face embedding model.

The Streamlit frontend communicates with the Flask API through its configured backend URL. The backend and frontend must be configured to use mutually reachable service addresses when deployed separately.

API credentials should be stored securely as environment variables or deployment secrets and must never be committed to the repository.

## Future Improvements

Potential enhancements include:

- Hybrid semantic and keyword-based retrieval.
- Improved document chunking and metadata filtering.
- Expanded evaluation datasets and automated regression testing.
- More robust confidence-based escalation to human staff.
- Improved handling of property-specific exceptions and policy conditions.
- Monitoring of answer quality and retrieval performance.
- Production deployment with appropriate authentication and access controls.

## Conclusion

The AuroraStay prototype demonstrates an end-to-end RAG workflow, combining document retrieval, vector search, large language model inference and a staff-facing application interface.

By grounding generated answers in internal policy documents and exposing supporting evidence, the system provides a foundation for more efficient and consistent information access across hotel operations.

---

**Project:** AuroraStay Hotels – Internal AI-Powered RAG Question Answering System  
**Repository:** MaggieNjamuku/aurora-stay-qna
