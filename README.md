# 📚 Natural Language Processing (NLP) Practicals — 2026

> **Student Details:**
> - **Name:** Prateek Dhar Dwivedi  
> - **Roll No:** 13  
> - **Branch / Specialization:** B.Tech CSE (AI/ML)  
> - **Semester:** 5th Semester  

A comprehensive repository of interactive Google Colab notebooks covering fundamental to intermediate Natural Language Processing (NLP) practicals, pipelines, evaluations, and decision systems.

---

## 📌 Repository Overview

This repository contains hands-on practical assignments and mini-projects implemented with clean code, structured evaluation, and inline visualizations. Every notebook is self-contained and ready to execute in Google Colab.

| Practical | Project Title | Dataset | Key Techniques & Tools | Colab Link |
| :--- | :--- | :--- | :--- | :---: |
| **Practical 01** | **CorpusLens** - NLP Corpus Explorer | NLTK Gutenberg (`carroll-alice.txt`, Shakespeare, etc.) | Lexical diversity, vocabulary analysis, frequency distribution, word cloud, N-grams | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Prateek-Dhar-Dwivedi/NLP_Practical_2026_Colab_Files/blob/main/Practical_01_NLP_CORPUSLENS_NLP_Corpus_Explorer.ipynb) |
| **Practical 02** | **Smart NLP Preprocessing & Analyzer** | User Input / Raw English Corpus | Sentence/Word Tokenization, Regex Cleaning, Stopword Removal, Stemming vs. Lemmatization, POS Tagging, spaCy | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Prateek-Dhar-Dwivedi/NLP_Practical_2026_Colab_Files/blob/main/Practical_02_NLP_Smart_NLP_Text_Preprocessing_Analyzer.ipynb) |
| **Practical 03** | **NewsRoute**: Explainable Post Routing | 20 Newsgroups (~18k posts) | BoW vs. TF-IDF (1–2 grams), Logistic Regression, Confidence-based Abstention, Cosine Retrieval (Precision@5, MRR@10) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Prateek-Dhar-Dwivedi/NLP_Practical_2026_Colab_Files/blob/main/Practical_03_NewsRoute_Explainable_Post_Routing.ipynb) |
| **Practical 04** | **SpamGuard**: Text Dataset Evaluation Lab | UCI SMS Spam Collection (5,572 messages) | Stratified Train/Test Split, Preprocessing Data Leakage Prevention, Sklearn Pipelines, 5-Fold Stratified CV, Multinomial Naive Bayes | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Prateek-Dhar-Dwivedi/NLP_Practical_2026_Colab_Files/blob/main/Practical_04_SpamGuard_Dataset_Evaluation.ipynb) |
| **Practical 05** | **SmartSpam**: Naive Bayes vs. Logistic Regression | UCI SMS Spam Collection (5,572 messages) | BoW / TF-IDF, MultinomialNB vs. Logistic Regression Head-to-Head, Feature Weight Inspection, Interactive Checker | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Prateek-Dhar-Dwivedi/NLP_Practical_2026_Colab_Files/blob/main/Practical_05_SmartSpam_Naive_Bayes_Logistic_Regression.ipynb) |
| **Practical 06** | **Classifier Evaluation Lab** | Breast Cancer Wisconsin Diagnostic & Multi-class Demo | Precision, Recall, F1-score, Confusion Matrix, Imbalanced Classification, Macro vs. Weighted Averaging | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Prateek-Dhar-Dwivedi/NLP_Practical_2026_Colab_Files/blob/main/Practical_06_Breast_Cancer_Classifier_Evaluation.ipynb) |
| **Practical 07** | **Natural Language Generation (NLG)** | Structured Weather Data & Text Corpus | Content Determination → Surface Realization Pipeline, Template-Based NLG, Statistical N-gram Text Generation | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Prateek-Dhar-Dwivedi/NLP_Practical_2026_Colab_Files/blob/main/Practical_07_NLG_Complete.ipynb) |
| **Practical 08** | **Machine Translation (MT)** | English–Hindi Parallel Examples & Corpus | MT Taxonomy, Indian-Language Morphology, Rule-Based MT with Reordering, IBM Model 1 (EM Alignment), NMT Concepts, BLEU Score | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Prateek-Dhar-Dwivedi/NLP_Practical_2026_Colab_Files/blob/main/Practical_08_NLP_Machine_Translation.ipynb) |
| **Practical 09** | **Information Retrieval (IR)** | Multi-topic Document Collection | Inverted Index, Boolean Retrieval, Vector Space Model (TF-IDF), BM25 (`rank_bm25`), LSI (`TruncatedSVD`), Precision/Recall/F1/MAP | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Prateek-Dhar-Dwivedi/NLP_Practical_2026_Colab_Files/blob/main/Practical_09_NLP_Information_Retrieval.ipynb) |
| **Practical 10** | **Lexical Resources, Stemming & POS Tagging** | WordNet, FrameNet & Penn Treebank Sample | WordNet Similarity (Path, Wu-Palmer), FrameNet Frames & Roles, Porter/Lancaster/Snowball Stemmers, POS Tagger from Scratch | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Prateek-Dhar-Dwivedi/NLP_Practical_2026_Colab_Files/blob/main/Practical_10_NLP_Lexical_Resources.ipynb) |

---

## 🔬 Practical Details

### 1. [Practical 01: CorpusLens - NLP Corpus Explorer](Practical_01_NLP_CORPUSLENS_NLP_Corpus_Explorer.ipynb)
* **Objective:** Understand how to load, inspect, clean, and profile raw text corpora.
* **Core Topics:**
  * Gutenberg corpus exploration via NLTK.
  * Quantitative lexical metrics: Character count, word count, sentence count, Type-Token Ratio (TTR / Lexical Diversity), and average word/sentence lengths.
  * Frequency distributions (`FreqDist`), stopword removal analysis, and WordCloud visualizations.
  * Cross-corpus comparison across multiple literary works.

---

### 2. [Practical 02: Smart NLP Text Preprocessing & Analyzer](Practical_02_NLP_Smart_NLP_Text_Preprocessing_Analyzer.ipynb)
* **Objective:** Build a complete, modular, end-to-end preprocessing pipeline for raw unstructured text.
* **Core Topics:**
  * Sentence segmentation and word tokenization (`nltk.tokenize`).
  * Text normalization (lowercasing, punctuation stripping, regex cleaning).
  * Stopword filtering with information-retention analysis.
  * Morphological normalization: Direct side-by-side benchmarking of **Stemming** (Porter, Lancaster) vs. **Lemmatization** (WordNet, spaCy).
  * Part-of-Speech (POS) tagging and dependency parsing with spaCy (`en_core_web_sm`).
  * Before-and-after text compression and vocabulary statistics.

---

### 3. [Practical 03: NewsRoute - Explainable Post Routing with Abstention](Practical_03_NewsRoute_Explainable_Post_Routing.ipynb)
* **Objective:** Transition from toy NLP representations to an enterprise-grade probabilistic triage and routing system.
* **Core Topics:**
  * Feature extraction comparison: Bag-of-Words vs. TF-IDF unigrams vs. TF-IDF unigram+bigram.
  * Probabilistic text classification using multi-class Logistic Regression.
  * **Selective Classification (Abstention Gate):** Routes high-confidence predictions automatically while escalating low-confidence cases to a human review queue.
  * **Similar-Case Retrieval:** Uses cosine similarity over TF-IDF vectors to retrieve past similar tickets/posts, evaluated using Information Retrieval metrics (**Precision@5** and **MRR@10**).
  * **Explainability:** Term-contribution analysis to interpret which tokens influenced the routing outcome.

---

### 4. [Practical 04: SpamGuard - Text Dataset Evaluation Lab](Practical_04_SpamGuard_Dataset_Evaluation.ipynb)
* **Objective:** Master proper evaluation methodology, cross-validation, and avoid data leakage in NLP classifiers.
* **Core Topics:**
  * Downloading and inspecting the UCI SMS Spam Collection dataset (`ham` vs. `spam`).
  * Handling real-world severe class imbalance with **Stratified Train/Test Splitting**.
  * Demonstrating and preventing **Data Leakage** during text vectorization (`TfidfVectorizer`).
  * Encapsulating vectorizers and models inside `sklearn.pipeline.Pipeline`.
  * **5-Fold Stratified Cross-Validation** using `StratifiedKFold` and `cross_validate`.
  * Comprehensive classification metrics: Precision, Recall, Macro/Weighted F1-Score, and normalized Confusion Matrices.
  * Real-time interactive inference on custom user-provided SMS messages.

---

### 5. [Practical 05: SmartSpam - Naive Bayes vs. Logistic Regression](Practical_05_SmartSpam_Naive_Bayes_Logistic_Regression.ipynb)
* **Objective:** Direct comparative head-to-head benchmarking between generative (MultinomialNB) and discriminative (Logistic Regression) text classifiers.
* **Core Topics:**
  * Vectorization pipelines preventing leakage (`TfidfVectorizer`).
  * Generative vs. discriminative model assumptions, mechanics, and trade-offs.
  * Comprehensive metrics comparison (Accuracy, Precision, Recall, F1-Score, normalized Confusion Matrix).
  * Feature interpretability: Extracting top log-probability words (Naive Bayes) and highest positive/negative coefficient weights (Logistic Regression).
  * Training set cross-validation and interactive mini spam checker for custom input messages.

---

### 6. [Practical 06: Classifier Evaluation Lab](Practical_06_Breast_Cancer_Classifier_Evaluation.ipynb)
* **Objective:** Master rigorous diagnostic classifier evaluation, dissecting why accuracy alone is misleading in imbalanced contexts.
* **Core Topics:**
  * Evaluating classification under severe class imbalance.
  * Granular breakdown of Confusion Matrix components (TP, FP, TN, FN) and diagnostic costs (e.g., False Negatives in medical diagnosis).
  * Metrics comparison: Accuracy, Precision, Recall, Specificity, and F1-score across Naive Bayes and Logistic Regression.
  * Multi-class evaluation deep-dive: Understanding mathematical distinctions and behavioral differences between **Macro Average** vs. **Weighted Average** metrics.

---

### 7. [Practical 07: Natural Language Generation (NLG)](Practical_07_NLG_Complete.ipynb)
* **Objective:** Understand and implement classical and statistical approaches to generating coherent natural language text from structured data and corpora.
* **Core Topics:**
  * **Content-Determination → Surface-Realization Pipeline:** Filtering salient facts (e.g., weather bulletin fields) and converting them into fluent sentences.
  * **Template-Based NLG:** Condition-based templates for consistent structure and controllable tone/formatting.
  * **Statistical N-gram Text Generation:** Building n-gram language models and sampling sequences with frequency/probability distributions.

---

### 8. [Practical 08: Machine Translation (MT)](Practical_08_NLP_Machine_Translation.ipynb)
* **Objective:** Explore the theoretical foundations, classical algorithms, and evaluation of Machine Translation systems, with focus on English–Hindi characteristics.
* **Core Topics:**
  * **MT Problem Taxonomy:** Direct, transfer-based, and interlingua-based translation paradigms and linguistic challenges.
  * **Indian-Language Morphological Characteristics:** Comparing English (SVO) and Hindi (SOV) syntactic structures and rich inflectional morphology.
  * **Rule-Based MT with Reordering:** Handling structural divergence and word-order transformations.
  * **IBM Model 1 Word Alignment:** Learning bilingual lexical translation probabilities via Expectation-Maximization (EM).
  * **Neural MT Concepts & Evaluation:** Conceptual path from SMT to Encoder–Decoder NMT, and automatic evaluation using **BLEU** (`nltk.translate.bleu_score`).

---

### 9. [Practical 09: Information Retrieval (IR)](Practical_09_NLP_Information_Retrieval.ipynb)
* **Objective:** Build and evaluate classical, probabilistic, and latent semantic search engines from scratch and with standard IR libraries.
* **Core Topics:**
  * **Inverted Index & Boolean Retrieval:** Term-postings dictionary construction and boolean query processing (`AND`, `OR`, `AND NOT`).
  * **Vector Space Model (TF-IDF) & BM25 Ranking:** Comparing cosine-normalized TF-IDF (`TfidfVectorizer`) against `BM25Okapi` (`rank_bm25`) with $k_1$ saturation and $b$ length normalization.
  * **Latent Semantic Indexing (LSI):** Dimensionality reduction with `TruncatedSVD` for dense semantic retrieval.
  * **IR Evaluation Metrics:** Computing Precision, Recall, F1, and Mean Average Precision (**MAP**).

---

### 10. [Practical 10: Lexical Resources, Stemming & POS Tagging](Practical_10_NLP_Lexical_Resources.ipynb)
* **Objective:** Explore structured semantic lexicons, compare morphological stemmers, and train a Part-of-Speech (POS) tagger from scratch.
* **Core Topics:**
  * **WordNet Similarity Measures:** Measuring taxonomic semantic similarity (Path, Wu-Palmer) across synsets and analyzing word-sense sensitivity.
  * **FrameNet Exploration:** Inspecting semantic frames, lexical units, and frame elements/roles via `nltk.corpus.framenet`.
  * **Stemmer Comparison:** Empirical side-by-side comparison of **Porter**, **Lancaster**, and **Snowball** stemmers.
  * **POS Tagging from Scratch:** Training and evaluating a statistical POS tagger on the **Penn Treebank** sample (`nltk.corpus.treebank`).

---

## 🛠️ Tech Stack & Requirements

The notebooks are designed to run smoothly on Google Colab with standard Python 3 runtime. The key libraries utilized include:

* **NLP & Linguistics:** `nltk` (Gutenberg, WordNet, FrameNet, Penn Treebank, BLEU), `spacy` (`en_core_web_sm`)
* **Machine Learning & IR:** `scikit-learn`, `rank-bm25`
* **Data Manipulation:** `pandas`, `numpy`
* **Visualization:** `matplotlib`, `seaborn`, `wordcloud`

---

## 🚀 How to Run

1. Click any **Open In Colab** badge in the table above, or download the `.ipynb` files to your local environment.
2. In Google Colab, select **Runtime → Run all** to execute all blocks in sequence.
3. Replace the input strings in the designated interactive sections to test custom paragraphs or SMS messages.
