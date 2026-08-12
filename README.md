<div align="center">
  <h1>⚖️ AI Legal Case Predictor & Litigation Analytics</h1>
  <p><strong>Predict case outcomes, analyze judicial precedents, and evaluate financial litigation risk using machine learning.</strong></p>
</div>

## 🚀 Overview
The **AI Legal Case Predictor** empowers legal teams, litigators, and corporate counsel by converting historical case law into predictive intelligence. By analyzing practice area nuances, judge rulings, precedent similarity, and evidence strength, the system calculates win probabilities and optimal settlement ranges.

![Dashboard Demo](/C:/Users/hp/.gemini/antigravity-ide/brain/fdf49048-b37f-4711-af04-f256131d4933/legal_predictor_dashboard_1786424238697.png)

## ✨ Features
- **Outcome Prediction Engine:** Calculates win probability, estimated trial duration, and recommended settlement ranges.
- **Precedent Semantic Search:** RAG-powered vector search across thousands of court rulings to surface relevant holdings.
- **Financial Risk Matrix:** Line chart simulation balancing legal fees accrued over time against expected settlement valuation.
- **Multi-Jurisdictional Analysis:** Configurable for Federal District Courts, State Supreme Courts, and Arbitration Panels.

## 🛠️ Tech Stack
- **Frontend/UI:** [Streamlit](https://streamlit.io/) with Plotly & Pandas
- **NLP / ML:** LegalBERT fine-tuned model concepts, FAISS vector search
- **Language:** Python 3.11

## 📦 Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Muhammad08-dot/ai-legal-case-predictor.git
   cd ai-legal-case-predictor
   ```

2. **Install dependencies:**
   ```bash
   pip install streamlit pandas numpy
   ```

3. **Run the application:**
   ```bash
   streamlit run streamlit_app.py
   ```

## 📄 License
This project is licensed under the MIT License.
