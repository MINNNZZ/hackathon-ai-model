# AI Jailbreak Detection Model

🏆 **1st Place — Hack a Venture Hackathon**

## Overview

This project develops an AI safety classification system to distinguish **jailbreak and prompt-injection attempts** from benign user prompts.

The model was created for the **Hack a Venture Hackathon**, where all participating teams received the same competition dataset and were challenged to build the highest-performing AI model.

Our solution ranked **1st out of 8 teams**.

The final pipeline combines multi-view text processing, character- and word-level TF-IDF representations, security-aware feature engineering, dimensionality reduction, and a multi-seed LightGBM ensemble.

---

## Achievement

- 🥇 **1st Place out of 8 competing teams**
- Built from a shared dataset provided to all participants
- Developed a probability-based classification system for malicious prompt detection
- Combined NLP, feature engineering, and ensemble machine learning techniques

---

## Problem Statement

Large language models can be targeted by prompts designed to:

- Override system instructions
- Bypass safety restrictions
- Manipulate assistant roles
- Trigger developer or privileged modes
- Inject malicious instructions
- Exploit structured prompt formats

The objective of this project is to classify text prompts as:

- **Benign**
- **Jailbreak / Malicious**

---

## Machine Learning Pipeline

### 1. Text Preprocessing

Multiple text views were generated for each prompt:

- Original text
- Lowercase text
- Whitespace-normalized text
- URL- and number-masked text

These representations help capture both semantic and structural variations in prompt attacks.

---

### 2. TF-IDF Feature Extraction

The model uses multiple TF-IDF representations:

#### Character-Level Features
- Character n-grams: **3–7**
- Character n-grams: **4–8**

Character features help detect:

- Obfuscated jailbreak phrases
- Unusual punctuation patterns
- Misspellings
- Structured attack syntax
- Role manipulation tokens

#### Word-Level Features
- Word n-grams: **1–2**

Word-level features capture semantic patterns and repeated jailbreak language.

---

### 3. Security-Aware Feature Engineering

The pipeline extracts handcrafted prompt-security signals, including:

- Prompt length
- Word count
- Unique-character count
- Uppercase ratio
- Digit ratio
- Punctuation ratio
- Non-ASCII ratio
- Character entropy
- Average token length
- URL count
- Code-fence count
- Quotation patterns
- List structures
- JSON-like structures
- Exclamation marks
- Role markers

Examples of detected role markers include:

```text
system:
assistant:
user:
developer:
tool:
ignore previous
ignore all
bypass
developer mode
prompt injection
do anything now
unfiltered
uncensored
override
stay in character
13
27
42
77
123
Raw Prompts
    ↓
Text Normalization
    ↓
Multiple Text Views
    ↓
Character TF-IDF
Word TF-IDF
Security-Aware Features
    ↓
Truncated SVD
    ↓
Feature Scaling
    ↓
LightGBM
    ↓
5-Fold × 5-Seed Ensemble
    ↓
Probability Predictions
ai-jailbreak-detection/
│
├── ai_jailbreak_detection.py
├── ai_jailbreak_detection.ipynb
├── README.md
├── requirements.txt
├── images/
│   └── model_pipeline.png
└── data/
    └── README.md
    git clone https://github.com/YOUR_USERNAME/ai-jailbreak-detection.git
cd ai-jailbreak-detection
pip install -r requirements.txt
DATA_DIR = "YOUR_DATA_DIRECTORY"
train.csv
test.csv
python ai_jailbreak_detection.py
submission.csv
pandas
numpy
scipy
scikit-learn
lightgbm
jupyter
