# NLP CA3 – Language Modeling and Text Classification with Real-World Datasets

This repository contains **Course Assignment 3 (CA3)** for the **Natural Language Processing (NLP)** course.  
In this assignment, two **standard benchmark datasets** are used:

- **WikiText-2** → for **language modeling** experiments
- **AG News** → for **text classification** experiments

The goal of this project is to **build, train, evaluate, and analyze NLP models** on realistic datasets, and to study their behavior using proper evaluation metrics such as **perplexity** (for language models) and **classification accuracy / F1-score** (for classifiers).

All implementations, experiments, explanations, and results are contained in a single Jupyter Notebook.

---

## Repository Structure

```
CA3/
├── NLP_CA3_Kashani_810101490.ipynb   # Main notebook (all experiments + analysis)
├── wikitext-2/
│   ├── train
│   ├── valid
│   ├── test
│   ├── wiki.train.tokens
│   ├── wiki.valid.tokens
│   └── wiki.test.tokens
└── AG News/
    ├── train.jsonl
    └── test.jsonl
```

---

## Setup and Requirements

### Software
- Python 3.9+ recommended
- Jupyter Notebook / JupyterLab

### Python packages

The notebook typically uses:
- `numpy`
- `pandas`
- `torch` (PyTorch)
- `scikit-learn`
- `tqdm`
- `matplotlib`
- `re`, `collections`, `math` (standard library)

Install example:
```bash
pip install numpy pandas torch scikit-learn tqdm matplotlib
```

---

## How to Run

1. Make sure the folder structure is exactly as shown above.
2. Open the notebook:
```bash
jupyter notebook NLP_CA3_Kashani_810101490.ipynb
```
3. Run the cells **top-to-bottom** to reproduce all experiments and results.

The notebook loads both datasets from the local folders and performs training and evaluation step by step.

---

## Datasets

### WikiText-2

WikiText-2 is a widely used dataset for **language modeling**. It contains:
- `train` set for training the model
- `valid` set for hyperparameter tuning / early stopping
- `test` set for final evaluation

The `.tokens` files contain tokenized versions of the same splits.

This dataset is used to:
- Train a language model
- Evaluate it using **perplexity**
- Analyze how well the model predicts natural text

---

### AG News

AG News is a standard **news topic classification** dataset with 4 classes:
- World
- Sports
- Business
- Sci/Tech

The dataset is provided in JSONL format:
- `train.jsonl` → training set
- `test.jsonl` → test set

Each sample contains:
- A news text
- A label (class)

This dataset is used to:
- Train a text classifier
- Evaluate performance using classification metrics
- Analyze errors and confusions between classes

---

## Part 1 – Language Modeling on WikiText-2

In this part, a **language model** is trained to predict the next token given a context.

Typical steps:

1. Load and preprocess the WikiText-2 dataset
2. Build a vocabulary and map tokens to indices
3. Prepare input sequences for training
4. Train a neural language model
5. Evaluate the model using **perplexity** on validation and test sets

Key concept:
- **Perplexity** measures how well the model predicts the data:
  - Lower perplexity = better language model
  - High perplexity = poor predictive performance

---

## Part 2 – Text Classification on AG News

In this part, a **supervised text classifier** is trained to predict the topic of a news article.

Typical steps:

1. Load and preprocess AG News dataset
2. Clean and tokenize text
3. Convert text into numerical representations (e.g., Bag-of-Words, TF-IDF, or embeddings)
4. Train a classifier
5. Evaluate on the test set using classification metrics

---

## Preprocessing and Tokenization

Common preprocessing steps include:

- Lowercasing
- Removing or normalizing punctuation
- Handling special tokens (e.g., <unk>, <eos>, etc.)
- Tokenization
- Building vocabulary and index mappings

---

## Models and Training

### For Language Modeling:
- RNN / LSTM-based language model (or similar)
- Trained with cross-entropy loss
- Optimized using gradient-based methods (e.g., Adam)

### For Classification:
- Linear or neural models
- Trained on labeled data
- Evaluated using standard metrics

---

## Evaluation Metrics

### Language Modeling:
- **Perplexity**

### Text Classification:
- Accuracy
- Precision / Recall / F1-score
- Confusion matrix

---

## Outputs

Running the notebook produces:

- Training and validation logs
- Final test metrics
- (Optional) Plots of loss / performance curves
- Example predictions and error analysis

---

## Implementation Notes

- All experiments are **reproducible** by running the notebook top-to-bottom.
- Paths to datasets are relative to the notebook directory.
- The focus is on **understanding model behavior**, not just raw scores.

---

## Troubleshooting

### `FileNotFoundError`
Make sure these folders exist next to the notebook:
- `wikitext-2/`
- `AG News/`

### `ModuleNotFoundError`
Install missing packages, for example:
```bash
pip install torch scikit-learn pandas numpy tqdm
```

### Slow training
- Reduce model size
- Reduce number of epochs
- Use CPU-friendly settings if GPU is not available