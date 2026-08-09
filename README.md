# 🛡️ Multilingual Hate Speech Detection

A Machine Learning and Deep Learning based project for detecting hate speech across **English, Hinglish, and Hinglish text containing emojis**.

The project explores and compares traditional Machine Learning algorithms, BERT-based architectures, multilingual BERT (mBERT), CNN-based approaches, and Self-Attention mechanisms for hate speech classification.

---

## 📌 Project Overview

With the rapid growth of social media and online communication, large amounts of user-generated content are produced every day. Along with useful communication, online platforms can also contain offensive, abusive, and hateful content.

Automatic hate speech detection is a challenging Natural Language Processing (NLP) problem, especially when text contains:

- Code-mixed languages
- Informal spellings
- Slang
- Emojis
- Multilingual expressions
- Context-dependent language

This project investigates different Machine Learning and Deep Learning approaches for hate speech detection across three major text settings:

1. 🇺🇸 **English – Davidson Dataset**
2. 🇮🇳 **Hinglish – Hindi-English Code-Mixed Text**
3. 😀 **Hinglish + Emoji – Code-Mixed Text with Emojis**

---

## 🎯 Objectives

The main objectives of this project are:

- Detect hate speech from textual data.
- Study hate speech detection in English and Hinglish.
- Analyze code-mixed Hindi-English text.
- Investigate hate speech detection in emoji-containing text.
- Compare traditional Machine Learning algorithms.
- Explore Transformer-based models such as BERT and mBERT.
- Experiment with CNN-based text classification.
- Explore BERT + CNN architectures.
- Investigate Self-Attention based approaches.
- Evaluate different models using standard classification metrics.
- Understand the challenges of multilingual and code-mixed hate speech detection.

---

# 🌐 Datasets

## 1. 🇺🇸 Davidson Dataset

The Davidson dataset is used for English-language hate speech and offensive language classification experiments.

Experiments include:

- Traditional Machine Learning
- BERT + CNN
- Custom CNN
- Self-Attention
- mBERT-based classification

### Directory

```text
Davidson/
├── Bert + Our CNN/
├── ML/
└── Mdberta-v3/

Hinglish/
├── Bert + CNN/
├── Bert + Our CNN/
├── ML/
└── Mdberta-v3/

Hinglish + Emoji/
├── Bert + CNN/
├── Bert + Our CNN/
├── ML/
└── Mdberta-v3/

### Project Structure
Hate-Speech-Detection/
│
├── Davidson/
│   │
│   ├── Bert + Our CNN/
│   │   ├── Classification Report.jpeg
│   │   ├── Davidson dataset.csv
│   │   ├── Davidson-Bert + Our CNN Self Attention.ipynb
│   │   └── Live_Inference.ipynb
│   │
│   ├── ML/
│   │   ├── Davidson - ML.ipynb
│   │   ├── Davidson dataset.csv
│   │   ├── Logistic Regression.jpeg
│   │   ├── Naive Bayes.jpeg
│   │   ├── SVM.jpeg
│   │   ├── Decision Tree.jpeg
│   │   ├── XG Boost.jpeg
│   │   └── Best Final XG Boost.jpeg
│   │
│   └── Mdberta-v3/
│       ├── Davidson-Mdberta-v3.ipynb
│       ├── Davidson_dataset.csv
│       └── Classification Report.jpeg
│
├── Hinglish/
│   │
│   ├── Bert + CNN/
│   │   ├── bert-cnn-davidson-hinglish-dataset-final (74.59%).ipynb
│   │   ├── hinglish_dataset_final.csv
│   │   └── WhatsApp Image 2026-05-05 at 16.29.12 (1).jpeg
│   │
│   ├── Bert + Our CNN/
│   │   ├── Hinglish - Bert + Our CNN.ipynb
│   │   ├── hinglish_dataset_final.csv
│   │   └── Classification.jpeg
│   │
│   ├── ML/
│   │   ├── Hinglish - ML.ipynb
│   │   ├── hinglish_dataset_final.csv
│   │   └── Classification Report.jpeg
│   │
│   └── Mdberta-v3/
│       ├── Hinglish - Mdberta-v3.ipynb
│       ├── hinglish_dataset_final.csv
│       └── Classification Report.jpeg
│
├── Hinglish + Emoji/
│   │
│   ├── Bert + CNN/
│   │   ├── Hinglish with Emoji - Bert + CNN.ipynb
│   │   ├── hinglish dataset hate speech.xlsx
│   │   └── Classification Report.jpeg
│   │
│   ├── Bert + Our CNN/
│   │   ├── Hinglish With Emoji - Mdberta-v3.ipynb
│   │   ├── hinglish dataset hate speech.xlsx
│   │   └── Classification Report.jpeg
│   │
│   ├── ML/
│   │   ├── Hinglish With Emoji - ML.ipynb
│   │   ├── hinglish dataset hate speech.xlsx
│   │   └── Classification Report.jpeg
│   │
│   └── Mdberta-v3/
│       ├── Hinglish With Emoji - Mdberta-v3.ipynb
│       ├── hinglish dataset hate speech.xlsx
│       └── Classification Report.jpeg
│
├── Minor Project Result Table .docx
├── .gitignore
└── README.md
