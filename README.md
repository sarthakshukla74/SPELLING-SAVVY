# NLP Spell Checker and Next Word Prediction System

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![NLP](https://img.shields.io/badge/NLP-Statistical%20Language%20Modeling-green)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-NLP-orange)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Processing-purple)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-blue)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![License](https://img.shields.io/badge/License-MIT-yellow)

A Python-based NLP project that implements a Spell Checker and Next Word Prediction system from scratch using edit distance algorithms, probability distributions, and N-gram language models.

# NLP Spell Checker and Next Word Prediction System

## Overview

This project implements a basic **Natural Language Processing (NLP)** pipeline from scratch using Python. It performs:

* Spell Correction using Edit Distance
* Word Probability Calculation
* Unigram Language Modeling
* Bigram Generation
* Next Word Prediction

The model learns from a text corpus (`big.txt`) and uses statistical language modeling techniques to generate spelling suggestions and predict likely next words.

---

## Features

### Spell Checker

Implements edit-distance based spell correction using:

* Deletion
* Insertion
* Replacement
* Character Swapping

Supports:

* One-edit distance corrections
* Two-edit distance corrections

### Language Modeling

* Unigram Model
* Bigram Model
* Word Frequency Analysis
* Probability Distribution Calculation

### Next Word Prediction

Predicts the most probable next word using bigram frequencies.

Example:

```text
Input : "the"
Output: ["same", "first", "other", "world", "man"]
```

---

## Dataset

Dataset used:

```text
big.txt
```

The corpus is cleaned and tokenized using regular expressions.

```python
words = re.findall(r'\w+', data.lower())
```

---

## Project Workflow

```text
Text Corpus
      ↓
Text Cleaning
      ↓
Tokenization
      ↓
Vocabulary Creation
      ↓
Word Probability Calculation
      ↓
Spell Correction Engine
      ↓
N-Gram Generation
      ↓
Language Modeling
      ↓
Next Word Prediction
```

---

## Spell Correction Algorithm

### 1. Deletion

Removes one character from a word.

Example:

```text
loave → love
```

### 2. Swapping

Swaps adjacent characters.

Example:

```text
lvoe → love
```

### 3. Replacement

Replaces a character with every possible alphabet.

Example:

```text
lovw → love
```

### 4. Insertion

Adds a character at every position.

Example:

```text
lov → love
```

---

## Probability-Based Ranking

Each word receives a probability score:

P(word) = Frequency(word) / Total Words

Suggestions are ranked according to their probability in the corpus.

---

## Spell Checker Functions

### Level 1 Spell Checker

Generates corrections within one edit distance.

```python
spell_check_1("famili")
```

Example Output:

```text
["family"]
```

### Level 2 Spell Checker

Generates corrections within two edit distances.

```python
spell_check_2("loav")
```

Example Output:

```text
["love", "load", "loan"]
```

---

## N-Gram Generation

### Unigram

```text
("harshit")
("is")
("the")
```

### Bigram

```text
("harshit", "is")
("is", "the")
```

### Trigram

```text
("harshit", "is", "the")
```

---

## Next Word Prediction

Bigram frequencies are calculated from the corpus.

Example:

```python
predict("the", df)
```

Output:

```text
["same", "first", "other", "world", "man"]
```

The prediction is based on the most frequently occurring word after the given input word.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Regular Expressions (re)
* tqdm

---

## Key Concepts Demonstrated

* Text Preprocessing
* Tokenization
* Language Modeling
* Word Probability Estimation
* Edit Distance
* Spell Correction
* Unigram Models
* Bigram Models
* Next Word Prediction
* Statistical NLP

---

## Future Improvements

* Trigram and Higher Order N-Gram Models
* Beam Search Prediction
* Laplace Smoothing
* Kneser-Ney Smoothing
* Transformer-Based Prediction
* Autocomplete System
* Real-Time Spell Checking API
* Streamlit Web Application

---

## Sample Results

### Spell Correction

```text
Input  : famili
Output : family
```

### Next Word Prediction

```text
Input  : the
Output : same, first, other, world, man
```

---

## Author

**Sarthak Shukla**

B.Tech (CSDS) | Machine Learning & Data Science Enthusiast

Focused on NLP, Machine Learning, Data Science, and AI-powered applications.
