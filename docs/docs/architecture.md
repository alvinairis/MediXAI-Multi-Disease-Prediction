
# MediXAI System Architecture

## 1. User Interface
Streamlit provides the interface for entering health parameters and viewing prediction results.

## 2. Data Preprocessing
The input data is cleaned, validated, transformed and prepared for machine learning models.

## 3. Machine Learning Models
Four separate prediction models are planned:
- Diabetes Prediction
- Heart Disease Prediction
- Kidney Disease Prediction
- Liver Disease Prediction

## 4. Explainable AI
SHAP (SHapley Additive exPlanations) will help explain the important features influencing each prediction.

## 5. RAG Chatbot
A Retrieval-Augmented Generation chatbot using an open-source language model will provide answers based on selected medical information sources.

## 6. Output
The system will display prediction results, explanations and relevant educational information.

## Architecture Flow

User Input
    ↓
Streamlit Interface
    ↓
Data Preprocessing
    ↓
Disease Prediction Model
    ↓
SHAP Explanation
    ↓
RAG Chatbot
    ↓
Results and Explanation

## Project Stage
Proposed architecture – implementation pending.
