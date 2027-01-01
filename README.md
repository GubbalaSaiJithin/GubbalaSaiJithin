<img align="right" width="104" height="104" src="portrait.webp" alt="Sai Jithin Gubbala">

# Sai Jithin Gubbala

I’m studying for an M.Sc. in Big Data and Artificial Intelligence at SRH University in Berlin. I’m looking for an **AI or machine learning engineering internship** and can relocate anywhere in Germany.

[Portfolio](https://gubbalasaijithin.github.io/) · [LinkedIn](https://www.linkedin.com/in/sai-jithin-gubbala-51b5631aa/) · [CV (PDF)](https://gubbalasaijithin.github.io/Sai-Jithin-Gubbala-CV.pdf)

My projects cover search, document assistants and forecasting. I’m especially interested in the mistakes that an average score can hide. In my [search playground](https://gubbalasaijithin.github.io/#lab), switch between BM25 and Hybrid on query 303. Combining rankings put a relevant paper in the top three for 220 searches instead of 210. For query 303, the right paper dropped from second to seventeenth place.

## Selected projects

### [Hybrid Search Benchmark](https://github.com/GubbalaSaiJithin/retrieval-benchmark)

The benchmark compares keyword search, MiniLM embeddings and a combination of the two on 300 SciFact queries. Hybrid search reached **95.43% Recall@100** versus 88.59% for BM25. [Inspect the 33 queries where ranking quality fell](https://gubbalasaijithin.github.io/search-report.html).

### [Support Ticket Triage](https://github.com/GubbalaSaiJithin/support-ticket-triage)

A calibrated classifier reached **88.25% accuracy** across 3,080 banking requests. It suggested routes for 2,411 and flagged 669 for human review. [Adjust the confidence threshold](https://gubbalasaijithin.github.io/#triage).

### [German Grid Monitor](https://github.com/GubbalaSaiJithin/grid-monitor)

The monitor replayed 8,760 hours of German electricity demand in 2025 and grouped 104 flagged hours into **65 periods for review**. [Explore the dashboard](https://gubbalasaijithin.github.io/grid-report.html).

### [Document Evidence Assistant](https://github.com/GubbalaSaiJithin/document-evidence-assistant)

The assistant searches text and PDFs and checks the evidence before generating an answer with a local FLAN-T5 model. [See four recorded examples](https://gubbalasaijithin.github.io/#evidence), including two questions it declines to answer.

### [Bike Demand Forecasting](https://github.com/GubbalaSaiJithin/hourly-demand-forecasting)

For one-hour-ahead bike rental forecasts, gradient boosting reduced mean absolute error from 66.43 to **29.14 rentals per hour** compared with using the same hour a week earlier. [Compare seven days of predictions](https://gubbalasaijithin.github.io/#forecast).

## Tools I use

Python, SQL, pandas, scikit-learn, PyTorch, Hugging Face Transformers, Flask and SQLite.

## Earlier work

- [Movie Review Sentiment Analyzer](https://github.com/GubbalaSaiJithin/Movie-Review-Sentiment-Analyzer) uses a saved LSTM to label reviews as positive, neutral or negative in Streamlit. The original training data are unavailable.
- [Symptom Classification Demo](https://github.com/GubbalaSaiJithin/Disease-Prediction-App) explores duplicate removal and feature encoding on a small teaching dataset. It has no clinical validation.
