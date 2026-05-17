# Part 3 - NLP and Sequence Modeling

## Overview
This project demonstrates a simple NLP pipeline using traditional text vectorization and sequence-based deep learning concepts.

The dataset contains customer support messages classified into:
- Positive
- Neutral
- Negative

The project includes:
- Text preprocessing
- TF-IDF vectorization
- Baseline machine learning model
- LSTM sequence model architecture
- Reflection on attention and transformers

---

## Dataset
Dataset used:
`customer_support_text_classification.csv`

Target Column:
`sentiment_label`

Input Text Column:
`customer_message`

---

## Project Structure

part-3-nlp-sequence-modeling/

├── README.md  
├── notebook.ipynb  
├── requirements.txt  
└── results/  
    ├── model_evaluation.csv  
    └── sample_predictions.txt  

---

## Libraries Used

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- nltk
- tensorflow

---

## Baseline Model
The baseline model uses:
- TF-IDF Vectorization
- Logistic Regression

Evaluation Metrics:
- Accuracy
- Precision
- Recall
- F1-Score

---

## Sequence Model
An LSTM-based architecture is used to understand sequence learning in NLP.

Architecture:
- Embedding Layer
- LSTM Layer
- Dense Output Layer

---

## Conclusion
Traditional vectorization methods work well for basic classification tasks, while sequence models better capture contextual and sequential information in text.