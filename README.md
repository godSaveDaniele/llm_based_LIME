# LLM-based Extension of LIME for Text Classification Explainability

## Overview
This project explores the use of **Large Language Models (LLMs)** to extend and partially simulate the behavior of **LIME (Local Interpretable Model-agnostic Explanations)** in the context of **text classification explainability**.

The core idea is to replace key components of the traditional LIME pipeline—namely **neighborhood generation** and **token relevance estimation**—with an LLM-driven approach based on **prompt engineering**.  
The proposed method is inspired by **LLiMe** and further extends it by delegating the entire explanation process to an LLM.

The LLiMe framework introduced in *LLM-based Local Explanations of Text Classifiers*, 2024, by Angiulli et al.

## Context


## Context
- **Course:** Machine and Deep Learning  
- **Degree:** MSc in Computer Engineering  
- **University:** Università della Calabria  
- **Academic Year:** 2023–2024  
- **Author:** Daniele Oliveti  



## Key Contributions
- 📌 LLM-based **semantic neighborhood generation**, overcoming LIME’s token-deletion limitations  
- 📌 Full **simulation of LIME explanations using prompt engineering**
- 📌 Token-level explanations generated without executing code, relying solely on LLM reasoning
- 📌 Empirical comparison with **LIME** and **LLiMe** using quantitative metrics

---

## Methodology

### 1. Problem Setting
- **Task:** Binary text classification
- **Goal:** Generate local, interpretable explanations for black-box classifiers
- **Black-box model:** Fine-tuned **BERT-base** classifier

### 2. From LIME to LLM-based Explainability
Traditional LIME perturbs text by removing words, often producing:
- semantically incoherent sentences
- limited vocabulary exploration
- class imbalance in the neighborhood

To address these issues, the project adopts an **LLM-driven pipeline** that:
- generates semantically meaningful neighbors
- balances class representations
- assigns token relevance scores via reasoning-based prompting

---

## LLM-based Pipeline

### Local Boundary Descriptor (LLiMe-style)
- An LLM generates semantically similar sentences conditioned on class labels
- An iterative procedure ensures balanced exploration of the decision boundary

### Full LIME Simulation via Prompt Engineering
The LLM is instructed to:
1. build a unified vocabulary from the target sentence and neighbors
2. reason over conceptual bag-of-words representations
3. assign **signed relevance coefficients** to tokens

All explanations are produced **without executing Python code**, relying exclusively on the LLM’s reasoning capabilities.

---

## Experimental Setup

### Dataset
- **Yahoo! Answers Topic Classification**
- Binary subset:
  - *Computer & Internet*
  - *Politics & Government*

### Black-box Classifier
- **BERT-base-uncased** (110M parameters)
- Fine-tuned on ~140k samples
- Achieves strong classification performance

---

## Evaluation Metrics

### SCORE 1 – Marginal Gain
Measures how much the classifier’s confidence drops when removing top-k relevant tokens.

### SCORE 2 – Counterfactual Strength
Evaluates how well explanations identify tokens that could flip the classifier’s decision if introduced.

### Overlapping Analysis
Measures consistency between LLiMe and the fully LLM-simulated explanations.

---

## Results
- The LLM-based simulation achieves **performance comparable to LIME and LLiMe**
- Generated explanations are:
  - more semantically coherent
  - richer in vocabulary
  - competitive in faithfulness metrics
- Some limitations emerge in ranking precision beyond the top-1 token



---

## Technologies Used
- Python
- HuggingFace Transformers
- BERT
- Prompt Engineering
- DeepSeek Reasoner (LLM API)

---






