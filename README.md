# lstm-sentiment-analysis
# LSTM Sentiment Analysis - IMDb Movie Reviews

This project is a deep learning-based sentiment analysis system built using an LSTM (Long Short-Term Memory) neural network. It classifies movie reviews from the IMDb dataset as either positive or negative.

---

##  Project Overview

The model is trained on the IMDb dataset using TensorFlow and Keras. It learns to understand text sequences and predict sentiment based on review content.

---

##  Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- LSTM (Recurrent Neural Network)
- NLP (Natural Language Processing)

---

##  Dataset

- IMDb Movie Reviews Dataset (built-in TensorFlow dataset)
- 50,000 reviews
- Binary classification:
  - 0 → Negative review
  - 1 → Positive review

---

##  Model Architecture

- Embedding Layer (word vector representation)
- LSTM Layer (128 units)
- Dropout Layer (0.5)
- Dense Output Layer (Sigmoid activation)

---

##  Workflow

1. Load IMDb dataset
2. Preprocess text using padding
3. Convert words into numerical sequences
4. Build LSTM model
5. Train model on dataset
6. Evaluate accuracy
7. Predict sentiment on custom input

---

##  How to Run

### 1. Clone Repository
### 2. Install Dependencies
### 3. Run the Project
---

This project is open-source and available for educational use.
