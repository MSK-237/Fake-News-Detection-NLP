# Fake News Detection NLP

## Project Overview

This project uses Natural Language Processing (NLP) techniques to detect whether a news article is fake or real.

The news text is transformed into numerical features using TF-IDF, and multiple machine learning models are trained and compared.

## Technologies Used

- Python
- Pandas
- Scikit-learn
- TF-IDF
- Logistic Regression
- Naive Bayes
- Random Forest
- Streamlit
- Hugging Face

## Project Steps

- Data Loading
- Data Cleaning
- Label Encoding
- Train-Test Split
- TF-IDF Vectorization
- Logistic Regression Model
- Naive Bayes Model
- Random Forest Model
- Model Comparison
- Model Saving
- Streamlit Deployment

## Models Used

| Model | Accuracy |
|------|----------|
| Random Forest | 91.55% |
| Logistic Regression | 91.31% |
| Naive Bayes | 89.34% |

## Best Model

Random Forest achieved the best performance and was selected as the final model.

## Hugging Face Demo

🚀 Live Demo:

https://huggingface.co/spaces/MSK34/Fake-News-Detection-NLP

## Project Structure

```text
Fake-News-Detection-NLP/
│
├── README.md
├── requirements.txt
│
└── src/
    ├── streamlit_app.py
    ├── fake_news_model.pkl
    └── tfidf.pkl
```

## Conclusion

The project shows that TF-IDF based text representation combined with machine learning algorithms can successfully classify fake and real news articles. The final model was deployed with Streamlit and made available online through Hugging Face Spaces.