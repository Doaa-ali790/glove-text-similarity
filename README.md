# GloVe Text Similarity

A lightweight NLP project that computes **semantic similarity between sentence pairs** using pre-trained GloVe word embeddings and cosine similarity.

##  Overview

This project demonstrates how to represent sentences using GloVe embeddings and measure their semantic similarity. It is designed to be simple, fast, and easy to understand.

**Key idea:**
Sentences with similar meanings should have similar vector representations.

---

##  Features

* Uses pre-trained **GloVe embeddings**
* Computes sentence vectors via averaging
* Measures similarity using **cosine similarity**
* Works with plain text input
* Lightweight and fast
* Easy to extend for larger NLP tasks

---

##  Project Structure

```
glove-text-similarity/
├── similarity.py
├── requirements.txt
└── README.md
```

---

## ⚙️ Requirements

Install dependencies:

```bash
pip install -r requirements.txt
```

---

##  Download GloVe

This project requires pre-trained GloVe embeddings.

1. Download from Stanford NLP:
   http://nlp.stanford.edu/data/glove.6B.zip
2. Extract the file
3. Place the following file in the project root:

```
glove.6B.100d.txt
```

>  The embeddings file is not included due to its large size.

---

##  How to Run

```bash
python similarity.py
```

The script will compute similarity scores between sentence pairs.

---

## 🧪 Example

**Input pair:**

* Sentence 1: *I love this movie*
* Sentence 2: *This film is amazing*

**Output:**

```
Similarity: 0.89
```

---

##  Methodology

1. Clean and tokenize text
2. Convert words → GloVe vectors
3. Average word vectors → sentence vector
4. Compute cosine similarity

---

##  Future Improvements

* Add Streamlit interactive UI
* Support Arabic text
* Compare with BERT embeddings
* Add evaluation dataset
* Build REST API

---

##  Author

**Doaa Ali**

---

⭐ If you find this project useful, consider giving it a star!
