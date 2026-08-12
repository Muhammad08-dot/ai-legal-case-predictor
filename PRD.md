# Product Requirements Document (PRD): AI Legal Case Predictor

## 1. Overview
The **AI Legal Case Predictor** analyses past court decisions and predicts the outcome of a new case, providing a reasoning report with cited precedents. It uses a fine‑tuned LegalBERT model for classification and a RAG pipeline over a vector store of case law.

## 2. Target Audience
- Lawyers and legal researchers
- Law firms building AI‑assisted case analysis tools
- Academic researchers in legal AI

## 3. Core Features
- **Case Law Ingestion:** Parse PDFs of past judgments, extract metadata, and store embeddings.
- **Outcome Prediction:** Binary (win/lose) or multi‑class (settle, dismiss, etc.) using LegalBERT.
- **Explainability:** Retrieve top‑5 similar cases, display excerpts, and cite sources.
- **Risk Scoring:** Confidence percentage with a risk factor based on similarity distance.
- **Privacy‑First:** All data processed locally; optional encrypted SQLite vector DB.

## 4. Technical Architecture
- **Backend:** FastAPI service exposing `/predict` endpoint.
- **LLM/RAG:** LegalBERT (Transformer) for classification, FAISS for similarity search.
- **Document Store:** SQLite with `pgvector` extension (encrypted optional).
- **Frontend:** Streamlit UI with file upload, text input, and results dashboard.
- **Deployment:** Docker container for reproducibility.

## 5. UI/UX Design
- Light theme with navy accents.
- Sidebar: upload case documents, select jurisdiction.
- Main panel: summary of predicted outcome, confidence gauge, and list of precedent cases with clickable links.
- Export: PDF report of prediction and reasoning.

## 6. Development Milestones
1. **M1:** Set up document ingestion pipeline and vector store.
2. **M2:** Fine‑tune LegalBERT on a public case law dataset.
3. **M3:** Build prediction API and integrate RAG for explanations.
4. **M4:** Create Streamlit UI with upload and results view.
5. **M5:** Add PDF export and Docker packaging.
6. **M6:** Write README, generate screenshots, and publish repo.
