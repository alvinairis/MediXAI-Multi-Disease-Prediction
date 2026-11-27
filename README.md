# MediXAI
### Explainable AI-Based Multi-Disease Prediction System with a RAG-Powered Health Information Assistant

MediXAI is an academic, research-oriented project concept that aims to explore machine-learning-based risk prediction for four conditions—diabetes, heart disease, chronic kidney disease, and liver disease—alongside explainable AI and a retrieval-augmented generation (RAG) chatbot.

> **Important:** MediXAI is an educational prototype, not a medical device. Predictions are not diagnoses and must not be used to make treatment decisions. Users should consult qualified healthcare professionals.

## Planned modules
- **Diabetes prediction:** structured clinical/tabular inputs.
- **Heart disease prediction:** structured clinical/tabular inputs.
- **Kidney disease prediction:** structured clinical/tabular inputs.
- **Liver disease prediction:** structured clinical/tabular inputs.
- **Explainability:** SHAP-based feature attribution, with limitations clearly documented.
- **RAG assistant:** answers general health-information questions using a curated, cited knowledge base; it does not diagnose or prescribe.
- **Web interface:** Streamlit prototype.

## Project status
**Stage:** Idea / initial repository setup. No trained models or validated clinical performance are claimed.

## Proposed technology stack
Python, pandas, NumPy, scikit-learn, SHAP, Streamlit, sentence-transformers, FAISS or Chroma, and an open-source language model selected after hardware and license review.

## Repository structure
```text
MediXAI/
├── app/                 # Streamlit interface
├── data/                # Dataset instructions; do not commit private patient data
├── docs/                # Architecture and project plan
├── models/              # Model artifacts (large files may use Git LFS/releases)
├── notebooks/           # Exploratory analysis and model experiments
├── src/
│   ├── chatbot/         # RAG pipeline
│   ├── data_preprocessing/
│   ├── explainability/
│   └── prediction/
├── tests/
├── .gitignore
├── requirements.txt
└── README.md
```

## Getting started
1. Create and activate a Python virtual environment.
2. Install dependencies: `pip install -r requirements.txt`.
3. Review `docs/project_plan.md` and `docs/architecture.md`.
4. Add approved, properly licensed public datasets only after documenting their source and intended use.
5. Build and evaluate each disease model independently before integrating the interface.

## Responsible AI and data practices
- Never commit identifiable patient records, credentials, API keys, or private datasets.
- Check dataset licenses, provenance, missingness, class imbalance, and representativeness.
- Split data carefully and prevent data leakage.
- Report appropriate metrics, confidence/calibration limitations, and subgroup performance where data permits.
- SHAP explanations describe model behavior; they do not establish medical causation.
- The chatbot must retrieve from trusted sources, show citations, and communicate uncertainty.

## License
To be selected before public release. Until then, all rights are reserved by the project author.
