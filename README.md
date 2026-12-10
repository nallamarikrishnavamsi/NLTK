# Extractive Text Summarization (NLTK & Scikit-Learn)

**Course:** CS69201: Computing Lab - 1 (Week 10)  
**Roll Number:** 25CS60R32  
**Date:** October 2025  

An end-to-end NLP pipeline for **extractive text summarization** on real-world news articles using Python, **NLTK**, and **scikit-learn**. The project processes a dataset of 4,999 news articles, performs linguistic preprocessing and lemmatization, calculates sentence-level TF-IDF weights fitted independently per article, extracts the top-5 most salient sentences, and preserves the original narrative flow.

---

## Table of Contents
- [Project Overview](#project-overview)
- [Pipeline Architecture](#pipeline-architecture)
- [Repository Structure](#repository-structure)
- [Installation & Setup](#installation--setup)
- [How to Run](#how-to-run)
- [Methodology & Tasks](#methodology--tasks)
- [Key Results](#key-results)
- [Author](#author)

---

## Project Overview

Extractive text summarization identifies and extracts the most informative sentences directly from a source text without altering the original vocabulary. In this project:
- **Dataset:** `input.xlsx` containing 4,999 full-text news articles.
- **Representation:** Independent, per-article TF-IDF term weighting.
- **Scoring:** Aggregation of term weights per sentence.
- **Summary Generation:** Chronologically ordered top-K (K=5) sentences.
- **Normalization Comparison (Bonus):** L2 normalization (default) versus no normalization.

---

## Pipeline Architecture

```text
Raw Excel (input.xlsx)
        │
        ▼
[Task 1] Article Extraction (column: 'article')
        │
        ▼
[Task 2] NLTK Preprocessing
         ├─ Sentence Tokenization (sent_tokenize)
         ├─ Word Tokenization (word_tokenize)
         ├─ Lowercasing & Punctuation Filtering
         ├─ Stopword Removal (NLTK English stopwords)
         ├─ Lemmatization (WordNetLemmatizer)
         └─ Recombine into clean sentences (retain raw sentences)
        │
        ▼
[Task 3] Per-Article TF-IDF Encoding (TfidfVectorizer.fit_transform)
        │
        ▼
[Task 4] Sentence Salience Scoring (Sum of TF-IDF weights) & Top-K Selection (K=5)
        │
        ▼
[Task 5] Chronological Ordering & Excel Export (output.xlsx)
        │
        ▼
[Task 6] Bonus: Normalization Comparison (norm='l2' vs norm=None)
```

---

## Repository Structure

```text
├── 25CS60R32.ipynb   # Executed Jupyter Notebook with outputs
├── input.xlsx        # Raw dataset containing 4,999 news articles
├── output.xlsx       # Generated summaries (L2 normalization)
└── README.md         # Project overview and instructions
```

Running the notebook also writes `output_no_norm.xlsx` (summaries without normalization).

---

## Installation & Setup

### Prerequisites
- Python 3.9+ installed
- Recommended: A clean virtual environment (`venv` or `conda`)

### 1. Clone the repository
```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
```

### 2. Install dependencies
```bash
pip install pandas openpyxl nltk scikit-learn numpy ipykernel nbclient nbformat
```

### 3. Download required NLTK data
```python
import nltk
nltk.download("punkt")
nltk.download("punkt_tab")
nltk.download("stopwords")
nltk.download("wordnet")
```
*(Note: The notebook executes these downloads automatically upon execution if not already present.)*

---

## How to Run

### Option 1: Jupyter Notebook (Interactive)
Open and run all cells in [`25CS60R32.ipynb`](25CS60R32.ipynb):
```bash
jupyter notebook 25CS60R32.ipynb
```

### Option 2: Headless Execution via nbclient / nbconvert
```bash
jupyter nbconvert --to notebook --execute 25CS60R32.ipynb --inplace
```

---

## Methodology & Tasks

### Task 1: Reading Articles
- Reads `input.xlsx` using `pandas.read_excel`.
- Extracts articles under the column `'article'` (4,999 non-null documents).

### Task 2: Preprocessing with NLTK
- Splits text into sentences using `sent_tokenize`.
- Performs word tokenization, case normalization (`.lower()`), stopword removal, and punctuation stripping.
- Reduces inflected tokens to canonical lemmas via `WordNetLemmatizer`.
- Maintains bidirectional alignment: `(raw_sentence, clean_sentence)` to ensure cleaned text informs TF-IDF while original sentences are output in summaries.

### Task 3: TF-IDF Representation
- Instantiates a distinct `TfidfVectorizer` for **each individual article**.
- Computes term frequencies and inverse document frequencies based strictly on the vocabulary of the current article, preventing cross-article leakage.

### Task 4: Sentence Scoring & Selection
- Computes sentence importance as the sum of its TF-IDF weights:
  $$\text{Score}(s_i) = \sum_{j=1}^{V} W_{ij}$$
- Ranks sentences in descending order and selects the top-K (K=5).
- Includes robust edge-case handling for short articles (<= 5 sentences) and header/timestamp rows.

### Task 5: Chronological Summary & Saving
- Restores the original chronological sequence of the top-5 sentences to maintain narrative flow.
- Concatenates the sentences into a single summary string.
- Exports to `output.xlsx` with columns `['article', 'summary']` and 0 null values.

### Task 6 (Bonus): Normalization Comparison
- Compares sentence selection under two settings:
  1. Default L2 Normalization (`norm='l2'`)
  2. No Normalization (`norm=None`)

---

## Key Results

Evaluated across all 4,999 news articles:

| Normalization Pair | Exact Match Count | Exact Match Rate | Selection Divergence |
| :--- | :---: | :---: | :---: |
| **L2 vs. Unnormalized (None)** | 4,520 / 4,999 | **90.42%** | 9.58% |

### Takeaways
1. **L2 vs. None (High Agreement):** Unnormalized scoring naturally correlates with sentence length as terms accumulate. L2 scales Euclidean length, but coordinate sums still scale proportionally with sqrt(m) (for m terms), retaining a moderate length preference (90.42% agreement).
2. **Robustness:** Exactly 0 missing/null cells across all 4,999 rows in both output spreadsheets.

---

## Author
- **Roll Number:** 25CS60R32  
- **Course:** CS69201: Computing Lab - 1  
