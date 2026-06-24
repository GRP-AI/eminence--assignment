# Eminence Assignment – Rule-Based Classification

## 📑 Project Overview
This repository contains the notebook **Eminence_Assignment.ipynb**, developed as part of the Eminence Strategy Consulting assignment.  
The project focuses on **data cleaning, preprocessing, and rule-based classification** for sentiment and driver/sub-driver analysis.

---

## ⚙️ Workflow Summary
1. **Data Loading & Exploration**
   - Imported dataset with 10 columns including `Date`, `URL`, `Source Name`, `Title`, `Opening Text`, `Hit Sentence`, `Driver`, `Sub driver`, `Sentiment`, `Reach`.
   - Checked null values, duplicates, and unique counts.

2. **Preprocessing**
   - Dropped non-essential columns (`Date`, `URL`, `Source Name`, `Reach`).
   - Standardized `Sentiment` labels (Neutral, Positive, Negative).
   - Cleaned text columns (`Title`, `Opening Text`, `Hit Sentence`) by filling NaNs with mode and converting to lowercase.
   - Combined text fields into a single `combined_text` column.

3. **Driver/Sub-driver Classification**
   - Built rule-based mapping dictionaries for drivers and sub-drivers.
   - Applied keyword matching to classify text into `Predicted_Driver` and `Predicted_SubDriver`.
   - Added embedding-based fallback using **SentenceTransformers** for cases where rules returned “Unknown”.

4. **Outputs**
   - Cleaned DataFrame saved as `processed_data.xlsx`.
   - Download enabled via Colab’s `files.download()`.

---

## 🔮 Scope for Further Improvements
- **Time Series Sentiment Analysis**  
  Track sentiment trends over time using the `Date` column (e.g., spikes in negative sentiment during events).
- **Time Series Reach Forecasting**  
  Forecast `Reach` using ARIMA, LSTM models to predict audience impact.
- 
