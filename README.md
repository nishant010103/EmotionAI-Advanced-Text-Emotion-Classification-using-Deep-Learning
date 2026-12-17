# EmotionAI-Advanced-Text-Emotion-Classification-using-Deep-Learning
An NLP-based Deep Learning project for classifying text into six human emotions using RNN, LSTM, GRU, and Bidirectional GRU, achieving 92.10% test accuracy with the final model.

## Overview

EmotionAI is an NLP and Deep Learning project designed to classify human emotions from text into six categories: Sadness, Joy, Love, Anger, Fear, and Surprise.

The project explores and compares four recurrent neural network architectures: Simple RNN, LSTM, GRU, and an Advanced Bidirectional GRU model.

The final Bidirectional GRU model achieved **92.10% test accuracy** in the reported experiment.

## Project Objectives

- Perform text preprocessing and tokenization.
- Explore emotion distribution through Exploratory Data Analysis.
- Build and compare multiple RNN-based architectures.
- Improve text classification using Bidirectional GRU.
- Evaluate model performance using accuracy, loss, and confusion matrix.
- Save the trained model and tokenizer for future deployment.

## Dataset

**Source:** [Hugging Face – dair-ai/emotion](https://huggingface.co/datasets/dair-ai/emotion)

- Training samples: 16,000
- Emotion categories: 6
- Maximum sequence length: 50
- Vocabulary limit: 10,000 words

## Deep Learning Models

| Model | Test Accuracy |
|---|---:|
| Simple RNN | 26.45% |
| LSTM | 33.95% |
| GRU | 28.90% |
| Bidirectional GRU | 92.10% |

## Methodology

1. Dataset loading and exploration.
2. Text tokenization and sequence padding.
3. Class weight calculation.
4. Model development using RNN, LSTM, and GRU.
5. Advanced stacked Bidirectional GRU architecture.
6. Model evaluation and confusion matrix visualization.
7. Sample text emotion prediction.
8. Model and tokenizer serialization.

## Technology Stack

- Python
- TensorFlow / Keras
- Natural Language Processing (NLP)
- NumPy and Pandas
- Scikit-learn
- Matplotlib and Seaborn
- Hugging Face Datasets
- Pickle

## Project Results

The Bidirectional GRU achieved the highest reported test accuracy of 92.10%, outperforming the three foundational recurrent models in this experiment.

The trained model and tokenizer are saved for future inference and deployment.

## Model Artifacts

- `BiGRU_Model.keras` – Trained deep learning model.
- `tokenizer.pkl` – Fitted text tokenizer.

## Future Improvements

- Develop a Flask-based prediction interface.
- Add real-time text emotion classification.
- Improve class-wise performance and error analysis.
- Evaluate using precision, recall, and F1-score.
- Deploy the model as a REST API.

## Important Evaluation Note

The notebook uses the test dataset as validation data during training and model selection. Therefore, the reported 92.10% should be treated as an experimental result, not an independent final benchmark. A separate validation split and untouched test set are recommended for reliable evaluation.

## Author

**Nishant**

GitHub: [nishant010103](https://github.com/nishant010103)

---

*An NLP Deep Learning project exploring recurrent neural networks for human emotion classification.*
