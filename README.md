# Transformer-Based Question Answering System on SQuAD v2.0

## 🚀 Project Overview
The system is built in **PyTorch** and addresses the challenge of machine reading comprehension by training models to answer questions based on Wikipedia articles.

### Key Architectures Implemented
1.  **Encoder-Only Architecture (Extractive QA):**
    * **Goal:** Identify the start and end tokens of the answer within the context passage.
    * **Design:** Enhanced Transformer encoder with additional sequential feedforward blocks to refine feature extraction.
    * **Best For:** Precision and exact answer retrieval.

2.  **Encoder-Decoder Architecture (Generative QA):**
    * **Goal:** Generate fluent, grammatically correct answers token-by-token.
    * **Design:** Full Transformer sequence-to-sequence model with self-attention and cross-attention mechanisms.
    * **Best For:** Naturalness and coherent sentence production.

## 📊 Dataset
* **Source:** [SQuAD v2.0 (Stanford Question Answering Dataset)](https://rajpurkar.github.io/SQuAD-explorer/)
* **Size:** Over 100,000 question-answer pairs.
* **Features:** Includes unanswerable questions to test the model's ability to abstain from answering when information is missing.

## 🛠️ Methodology & Tech Stack

* **Framework:** PyTorch
* **Data Processing:**
    * **Tokenization:** Custom tokenizer with special tokens (`[CLS]`, `[SEP]`, `[PAD]`, `[UNK]`, `[SOS]`, `[EOS]`).
    * **Embeddings:** 256-dimensional learned vector embeddings.
    * **Positional Encoding:** Sinusoidal (sine/cosine) encoding to capture sequence order.
* **Training Strategy:**
    * **Optimizer:** Adam (Adaptive Moment Estimation).
    * **Loss Function:** Cross-Entropy Loss (masked to ignore padding).
    * **Regularization:** Dropout and Gradient Clipping to prevent exploding gradients.

## 📈 Performance & Results

### 1. Encoder-Only Model (Extractive)
This model excelled at pinpointing exact information.
* [cite_start]**F1 Score:** 84.69% [cite: 413]
* [cite_start]**Exact Match (EM):** 74.78% [cite: 419]
* [cite_start]**Position Accuracy:** 83.71% [cite: 423]
* [cite_start]**Validation Span Percentage:** 97.46% [cite: 426]

### 2. Encoder-Decoder Model (Generative)
This model demonstrated strong fluency but occasionally drifted in relevance.
* [cite_start]**BLEU Score:** 40.7% (Fluency benchmark) [cite: 514]
* [cite_start]**ROUGE-L:** 70.7% (Sequence similarity) [cite: 516]
* [cite_start]**METEOR:** 52.8% [cite: 517]
* [cite_start]**F1 Score:** 78.5% [cite: 518]
