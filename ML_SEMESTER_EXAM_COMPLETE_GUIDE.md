# Machine Learning (ML) — Complete Semester Examination Study Guide

**Examination:** B.Tech. Machine Learning Semester Examination (CBCS — Faculty of Engineering and Technology)  
**Examination Date:** 15 December 2026  
**Pattern Observed in University Papers:** Time: 3 Hours | Max. Marks: 70 (`Part A: 5 × 2 = 10 Marks`, `Part B: 5 × 12 = 60 Marks` with internal `OR` choices)  
**Source Basis:** 7 scanned PDF question papers discovered in the workspace (resolving to **4 unique official university semester question papers**: Paper Codes `5305/3`, `5305/5`, `6333/6`, and `6454/1`).  
**Source Transparency Notice:** No standalone official syllabus PDF, prescribed textbook PDF, teacher notes, or custom question papers were present in the workspace. Accordingly, the syllabus and topic priority are reconstructed directly from the 4 unique university question papers, and standard textbook explanations (primarily aligned with Tom M. Mitchell's *Machine Learning* for `5305/3` & `5305/5` and Aurélien Géron's *Hands-On Machine Learning* for `6333/6` & `6454/1`) are clearly identified as **supplementary textbook explanations** where used.

---

## Table of Contents

1. [Title and Examination Details](#1-title-and-examination-details)
2. [Resource Inventory](#2-resource-inventory)
3. [Official Syllabus Analysis and Reconstruction](#3-official-syllabus-analysis-and-reconstruction)
4. [Syllabus Coverage Matrix](#4-syllabus-coverage-matrix)
5. [Previous-Year Question Paper Analysis](#5-previous-year-question-paper-analysis)
6. [Topic Frequency and Priority Analysis](#6-topic-frequency-and-priority-analysis)
7. [Unit-Wise Comprehensive Study Material](#7-unit-wise-comprehensive-study-material)
   - [Unit I: Machine Learning Foundations, Designing Learning Systems, Types, and Challenges](#unit-i-machine-learning-foundations-designing-learning-systems-types-and-challenges)
   - [Unit II: Linear Regression, Gradient Descent, Classification, and Evaluation Metrics](#unit-ii-linear-regression-gradient-descent-classification-and-evaluation-metrics)
   - [Unit III: Decision Tree Learning, Hypothesis Space, Inductive Bias, and MDL](#unit-iii-decision-tree-learning-hypothesis-space-inductive-bias-and-mdl)
   - [Unit IV: Bayesian Learning and Support Vector Machines](#unit-iv-bayesian-learning-and-support-vector-machines)
   - [Unit V: Artificial Neural Networks and Instance-Based Learning](#unit-v-artificial-neural-networks-and-instance-based-learning)
   - [Unit VI: Ensemble Learning, Dimensionality Reduction, and Unsupervised Learning](#unit-vi-ensemble-learning-dimensionality-reduction-and-unsupervised-learning)
8. [Important Definitions Quick Reference](#8-important-definitions-quick-reference)
9. [Algorithm Explanations Reference](#9-algorithm-explanations-reference)
10. [Numerical Problems with Complete Solutions](#10-numerical-problems-with-complete-solutions)
11. [Python Programming Examples](#11-python-programming-examples)
12. [Previous-Year Questions with Complete Model Answers](#12-previous-year-questions-with-complete-model-answers)
13. [Custom Question Paper Analysis](#13-custom-question-paper-analysis)
14. [Short-Answer Question Bank](#14-short-answer-question-bank)
15. [Long-Answer Question Bank](#15-long-answer-question-bank)
16. [Model Examination Papers](#16-model-examination-papers)
17. [Formula Sheet](#17-formula-sheet)
18. [Last-Minute Revision Notes](#18-last-minute-revision-notes)
19. [Final Preparation Checklist](#19-final-preparation-checklist)
20. [References and Source Citations](#20-references-and-source-citations)

---

## 1. Title and Examination Details

| Attribute | Details Observed from University Papers |
|---|---|
| **University / Faculty** | Faculty of Engineering and Technology (CBCS Examination) |
| **Course Name** | Machine Learning (ML) |
| **Branches / Semesters Observed** | B.Tech. (CSE) VII-Semester (`Prof. Elective-V(a)`), B.Tech. (AI&ML) V-Semester, B.Tech. (Data Science) VI-Semester |
| **Paper Codes Observed** | `5305/3`, `5305/5`, `6333/6`, `6454/1` |
| **Examination Date** | 15 December 2026 |
| **Duration** | 3 Hours |
| **Maximum Marks** | 70 Marks |
| **Question Paper Structure** | **Part A:** 5 Compulsory Short-Answer Questions (`5 × 2 = 10 Marks`) — `1(a)` to `1(e)`<br>**Part B:** 5 Long-Answer Questions (`5 × 12 = 60 Marks`) — `Q2` to `Q6`, each with `(a) OR (b)` internal choice |

---

## 2. Resource Inventory

A recursive scan of the workspace (`/run/media/admino/New Volume/User/Desktop/Fear/ML`) discovered **7 PDF files** (0 subdirectories, 0 DOCX/PPTX/TXT/MD/image files). All 7 PDFs were single-page scanned/photographed documents with no embedded text layer (`pdftotext` returned 1 form-feed byte per file). Every PDF was rendered to 300 DPI PNG and visually inspected in full.

### 2.1 Complete File Inventory

| # | Filename | File Type & Pages | Content Summary | Category / Relevance | Inspection Status |
|---|---|---|---|---|---|
| 1 | `Machine learning previous year question paper.pdf` | Scanned PDF (1 page) | Paper Code **`5305/3`**, B.Tech. (CSE) VII-Sem (CBCS), Prof. Elective-V(a), Machine Learning, 70 Marks | **Previous-Year Question Paper** (Track A — Primary) | Fully inspected visually |
| 2 | `sem paper (1).pdf` | Mobile Screenshot PDF (1 page) | Exact mobile screenshot of Paper Code **`5305/3`** (`Machine learning previous year question paper.pdf`) | **Duplicate** of #1 | Fully inspected visually |
| 3 | `sem paper 2025.pdf` | Photographed PDF (1 page) | Paper Code **`5305/5`**, B.Tech. (CSE) VII-Sem (CBCS), Prof. Elective-V(a), Machine Learning, 70 Marks (clean upright copy) | **Previous-Year Question Paper** (Track A — Primary) | Fully inspected visually |
| 4 | `Sem 2026.pdf` | Photographed PDF (1 page) | Exact photo of Paper Code **`5305/5`** (with pencil checkmark on Q4a) | **Duplicate** of #3 | Fully inspected visually |
| 5 | `sem 03-01-2026.pdf` | Photographed PDF (1 page, rotated 90°) | Exact photo of Paper Code **`5305/5`** (bearing handwritten hall ticket number `22567T09U7` and marginal pencil notes `i) Restriction... ii) Preference...` beside Q4a) | **Duplicate** of #3 | Fully inspected visually |
| 6 | `MACHINE LEARNING SEM QUESTION PAPER 2026.pdf` | Photographed PDF (1 page) | Paper Code **`6333/6`**, B.Tech. (AI&ML) V-Sem (CBCS), Machine Learning, 70 Marks | **Previous-Year Question Paper** (Track B — Primary) | Fully inspected visually |
| 7 | `ML SEM PAPER 3-2 2026.pdf` | Photographed PDF (1 page) | Paper Code **`6454/1`**, B.Tech. (Data Science) VI-Sem (CBCS), Machine Learning, 70 Marks | **Previous-Year Question Paper** (Track B — Primary) | Fully inspected visually |

### 2.2 Resource Gaps Explicitly Identified

- **Official Syllabus PDF:** Not present in the directory.
- **Prescribed / Supplementary Textbook PDFs:** Not present in the directory.
- **Lecture / Unit-Wise Notes:** Not present in the directory.
- **Custom / Internal Question Papers:** Not present in the directory (all 4 unique papers are official CBCS University Semester Question Papers).
- **Important Implication:** Because the 4 unique papers span **two distinct CBCS syllabus tracks** within the same Faculty of Engineering and Technology — **Track A** (`5305/3` & `5305/5`, B.Tech. CSE VII-Sem) and **Track B** (`6333/6` AI&ML V-Sem & `6454/1` DS VI-Sem) — this guide covers **100% of topics from both tracks**, explicitly tagged so you are fully prepared regardless of which track pattern your exact paper emphasizes.

---

## 3. Official Syllabus Analysis and Reconstruction

Because no standalone syllabus document exists in the workspace, we reconstruct the syllabus strictly from the exact terminology, unit-to-question mapping (`Q2 = Unit I`, `Q3 = Unit II`, `Q4 = Unit III`, `Q5 = Unit IV`, `Q6 = Unit V`), and prescribed topics found in the 4 unique papers.

### 3.1 Track Comparison and Discrepancy Analysis

| Aspect | Track A (`5305/3`, `5305/5`) | Track B (`6333/6`, `6454/1`) |
|---|---|---|
| **Degree / Branch / Sem** | B.Tech. (CSE) VII-Semester, Prof. Elective-V(a) | B.Tech. (AI&ML) V-Semester & B.Tech. (Data Science) VI-Semester |
| **Underlying Curriculum Style** | Classical ML theory (aligned with Tom M. Mitchell's *Machine Learning*) | Applied/Modern ML pipeline (aligned with Aurélien Géron's *Hands-On ML*) |
| **Shared Core Topics** | ML Applications, Types of Learning Systems, Decision Trees (ID3, Entropy, Information Gain), Linear Regression & Gradient Descent / SGD, Perceptron & Backpropagation in ANNs, k-Nearest Neighbor (k-NN), Radial Basis Functions (RBF) | ML Applications, Types of Learning Systems, Decision Trees (ID3, Entropy, Information Gain, CART), Linear Regression & Gradient Descent, MLP & Backpropagation in ANNs, k-Nearest Neighbor (k-NN), Gaussian RBF Kernel |
| **Track-Specific Topics** | Designing a learning system, Estimating training values, Hypothesis space search, Inductive bias, Issues in decision trees, MDL principle, Bayes' theorem, Naive Bayes classifier, Bayesian Belief Networks, EM algorithm, Delta rule, Residual, Lazy vs. Eager learning | Batch vs. Online learning, Instance-based vs. Model-based learning, Overfitting/Underfitting, Data quality & Model complexity, Binary/Multiclass/Multilabel classification, Decision boundary, Precision/Recall/F1/ROC, SVM (QP, Kernel trick, Online vs. Batch SVM), Bagging vs. Pasting vs. Boosting, Scikit-learn Bagging Regressor, Dimensionality Reduction (Projection vs. Manifold), Logical computations with neurons, Activation functions, k-Means clustering, Hierarchical clustering (Agglomerative & Divisive) |

### 3.2 Observed Typographical Discrepancies in Question Papers

1. **`5305/5` Q6(a):** Printed as *"continues valued target function"* — standard ML term is **continuous-valued target function**.
2. **`5305/5` Q6(b):** Printed as *"Lazy Learning and easy learning"* — verified against `5305/3` Q6(a) (*"lazy and eager learning"*); `"easy learning"` is a typographical error for **eager learning**.
3. **`6454/1` Q6(b):** Printed as *"real-world sharing?"* — likely a typographical error for **real-world scenarios / settings / data sharing**. Both interpretations (general real-world problems and data sharing/storage/transmission) are addressed in this guide.

### 3.3 Reconstructed Master Syllabus Checklist (Unified Across Track A & Track B)

#### Unified Unit I: ML Foundations, Learning Systems & Challenges
- [ ] Applications of Machine Learning across domains (`5305/3` 1a, `5305/5` 2b, `6454/1` 2a)
- [ ] Process of learning a system / Basic concepts of designing a learning system (`5305/3` 2b, `5305/5` 2a)
- [ ] Rule for estimating training values (`5305/5` 1a)
- [ ] Classification / Types of machine learning systems: Supervised, Unsupervised, Semi-supervised, Reinforcement (`5305/3` 2a, `6333/6` 2b)
- [ ] Batch Learning vs. Online Learning (`6454/1` 1a, `6333/6` 2b)
- [ ] Instance-Based Learning vs. Model-Based Learning (`6333/6` 2a)
- [ ] Main challenges in Machine Learning: Overfitting, Underfitting, Data Quality, Model Complexity (`6333/6` 1a, 2b; `6454/1` 1b)

#### Unified Unit II: Linear Regression, Gradient Descent & Classification Evaluation
- [ ] Linear Regression model and Cost Function (`5305/3` 3b, `6454/1` 4a)
- [ ] Gradient Descent (GD) derivation for Linear Regression & Stochastic GD (`6454/1` 4a, `5305/5` 5b)
- [ ] Convergence behavior of Gradient Descent based on learning rate (`6454/1` 2b)
- [ ] Binary Classifier, Decision Boundary, and Key Steps in Binary Classification (`6333/6` 1b, 3b)
- [ ] Multiclass Classification vs. Multilabel Classification (`6333/6` 3a)
- [ ] Classification Performance Metrics: Confusion Matrix, Accuracy, Precision, Recall, F1-Score, ROC Curve (`6333/6` 3b, `6454/1` 4b)

#### Unified Unit III: Decision Tree Learning
- [ ] Decision Tree representation (`5305/5` 3a)
- [ ] Entropy and Information Gain (`5305/5` 1b, 1c; `6454/1` 1c, 3b)
- [ ] ID3 Decision Tree learning algorithm with examples (`5305/3` 3a, `6454/1` 3b)
- [ ] CART (Classification and Regression Trees) training algorithm (`6333/6` 5b)
- [ ] Hypothesis space in Decision Tree & Hypothesis space search (`5305/3` 1b, `5305/5` 3b)
- [ ] Inductive Bias in Decision Tree learning (`5305/3` 1c, `5305/5` 4a)
- [ ] Minimum Description Length (MDL) principle (`5305/5` 4b)
- [ ] Issues / Problems in Decision Tree learning (overfitting, continuous attributes, missing values, etc.) (`5305/3` 4a, `5305/5` 3a)

#### Unified Unit IV: Bayesian Learning & Support Vector Machines (SVM)
- [ ] Bayes' Theorem with example (`5305/3` 4b)
- [ ] Naive Bayes Classifier with example (`5305/3` 5a, `5305/5` 5a)
- [ ] Bayesian Belief Networks (purpose & structure) (`5305/3` 1d)
- [ ] Expectation-Maximization (EM) Algorithm and two steps for convergence (`5305/5` 1d)
- [ ] Support Vector Machines (SVM): Optimal hyperplane and Quadratic Programming (QP) optimization (`6333/6` 4b)
- [ ] Kernel Trick and purpose/function of a Kernel in SVM (`6333/6` 1c, `6454/1` 1d, 5a)
- [ ] Gaussian Radial Basis Function (RBF) Kernel in SVM (`6333/6` 4a)
- [ ] Online SVMs vs. Traditional Batch SVMs (`6333/6` 4a)

#### Unified Unit V: Artificial Neural Networks & Instance-Based Learning
- [ ] Logical computations using artificial neurons (McCulloch-Pitts / Threshold Logic Units) (`6333/6` 1e)
- [ ] Perceptron, Gradient Descent, Stochastic GD, and Delta Rule (`5305/5` 5b)
- [ ] Multilayer Perceptron (MLP) architecture and role of Activation Functions (`6333/6` 6a, `6454/1` 5b)
- [ ] Backpropagation algorithm in Artificial Neural Networks (`5305/3` 5b, `6454/1` 5b)
- [ ] k-Nearest Neighbor (k-NN) algorithm for discrete and continuous-valued target functions (`5305/3` 1e, `5305/5` 6a, `6333/6` 2a, `6454/1` 3a)
- [ ] Residual definition (`5305/5` 1e)
- [ ] Radial Basis Function (RBF) and its role in instance-based learning (`5305/3` 6b)
- [ ] Lazy Learning vs. Eager Learning (`5305/3` 6a, `5305/5` 6b)

#### Unified Unit VI: Ensemble Learning, Dimensionality Reduction & Unsupervised Learning
- [ ] Bagging vs. Pasting (`6333/6` 1d)
- [ ] Bagging vs. Boosting with examples (`6454/1` 6a)
- [ ] Bagging implementation using Scikit-learn for house price prediction (`6333/6` 5a)
- [ ] Dimensionality Reduction: Applications, Benefits, and Limitations (`6454/1` 1e, 6b)
- [ ] Dimensionality Reduction: Projection methods vs. Manifold learning (`6333/6` 6a)
- [ ] k-Means Clustering algorithm, example, and centroid updates (`6333/6` 6b)
- [ ] Hierarchical Clustering: Agglomerative vs. Divisive (`6333/6` 6b)

---

## 4. Syllabus Coverage Matrix

| Topic | Source Paper References | Guide Section | Priority | Status |
|---|---|---|---|---|
| Applications of ML | `5305/3` (1a), `5305/5` (2b), `6454/1` (2a) | Unit I (§7.1.1) | **A** | Covered |
| Designing a Learning System & Estimating Training Values | `5305/3` (2b), `5305/5` (1a, 2a) | Unit I (§7.1.2–7.1.3) | **A** | Covered |
| Types of ML Systems (Supervised/Unsupervised, Batch/Online, Instance/Model) | `5305/3` (2a), `6333/6` (2a, 2b), `6454/1` (1a) | Unit I (§7.1.4–7.1.6) | **A** | Covered |
| Overfitting, Underfitting, Data Quality, Model Complexity | `6333/6` (1a, 2b), `6454/1` (1b) | Unit I (§7.1.7) | **A** | Covered |
| Linear Regression & Gradient Descent / Learning Rate | `5305/3` (3b), `5305/5` (5b), `6454/1` (2b, 4a) | Unit II (§7.2.1–7.2.3) | **A** | Covered |
| Binary / Multiclass / Multilabel Classification & Decision Boundary | `6333/6` (1b, 3a, 3b) | Unit II (§7.2.4–7.2.5) | **B** | Covered |
| Classification Metrics (Accuracy, Precision, Recall, F1, ROC) | `6333/6` (3b), `6454/1` (4b) | Unit II (§7.2.6) | **A** | Covered |
| Decision Tree Representation, ID3, Entropy, Information Gain | `5305/3` (3a), `5305/5` (1b, 1c, 3a), `6454/1` (1c, 3b) | Unit III (§7.3.1–7.3.3) | **A** | Covered |
| CART Algorithm | `6333/6` (5b) | Unit III (§7.3.4) | **B** | Covered |
| Hypothesis Space Search, Inductive Bias, Issues in DT, MDL | `5305/3` (1b, 1c, 4a), `5305/5` (3a, 3b, 4a, 4b) | Unit III (§7.3.5–7.3.8) | **A** | Covered |
| Bayes' Theorem, Naive Bayes Classifier, Bayesian Belief Networks | `5305/3` (1d, 4b, 5a), `5305/5` (5a) | Unit IV (§7.4.1–7.4.3) | **A** | Covered |
| EM Algorithm Convergence Steps | `5305/5` (1d) | Unit IV (§7.4.4) | **B** | Covered |
| SVM (Optimal Hyperplane, QP, Kernel Trick, RBF Kernel, Online SVM) | `6333/6` (1c, 4a, 4b), `6454/1` (1d, 5a) | Unit IV (§7.4.5–7.4.8) | **A** | Covered |
| Artificial Neurons (Logic), Perceptron, Delta Rule, MLP, Backpropagation | `5305/3` (5b), `5305/5` (5b), `6333/6` (1e, 6a), `6454/1` (5b) | Unit V (§7.5.1–7.5.4) | **A** | Covered |
| k-NN (Discrete & Continuous), Residual, RBF, Lazy vs. Eager | `5305/3` (1e, 6a, 6b), `5305/5` (1e, 6a, 6b), `6333/6` (2a), `6454/1` (3a) | Unit V (§7.5.5–7.5.8) | **A** | Covered |
| Ensemble Learning (Bagging, Pasting, Boosting, Sklearn House Price) | `6333/6` (1d, 5a), `6454/1` (6a) | Unit VI (§7.6.1–7.6.3) | **A** | Covered |
| Dimensionality Reduction (Projection vs. Manifold, Benefits/Limits) | `6333/6` (6a), `6454/1` (1e, 6b) | Unit VI (§7.6.4–7.6.5) | **A** | Covered |
| k-Means & Hierarchical Clustering (Agglomerative vs. Divisive) | `6333/6` (6b) | Unit VI (§7.6.6–7.6.7) | **B** | Covered |

**Syllabus Coverage Achieved:** **100%** of all 60 unique questions across all 4 university question papers.

---

## 5. Previous-Year Question Paper Analysis

### 5.1 Paper-by-Paper Structural Breakdown

#### Paper 1: `5305/3` — `Machine learning previous year question paper.pdf` (Duplicate: `sem paper (1).pdf`)
- **Course:** B.Tech. (CSE) VII-Semester (CBCS), Prof. Elective-V(a) — Machine Learning | **Time:** 3 Hours | **Max Marks:** 70
- **Part A (`5 × 2 = 10`):**
  - `1(a)` What are the applications of Machine Learning? *(Unit I)*
  - `1(b)` Define hypothesis space used for decision tree. *(Unit III)*
  - `1(c)` What is inductive bias? *(Unit III)*
  - `1(d)` What is the purpose of Bayesian belief network? *(Unit IV)*
  - `1(e)` Write short notes on k-nearest neighbor algorithm. *(Unit V)*
- **Part B (`5 × 12 = 60`):**
  - `2(a)` Explain the classification of learning systems with suitable examples. **OR** `2(b)` Discuss the basic concepts of designing a learning system in Machine Learning. *(Unit I)*
  - `3(a)` Explain the working of decision tree learning algorithm with an example. **OR** `3(b)` Describe linear regression, with an example. *(Unit III / II)*
  - `4(a)` Discuss the issues in decision tree learning. **OR** `4(b)` Explain the Bayes theorem with an example. *(Unit III / IV)*
  - `5(a)` Describe the Naive Bayes classifier with suitable example. **OR** `5(b)` Explain the back propagation algorithm used in Artificial Neural Networks. *(Unit IV / V)*
  - `6(a)` Discuss lazy and eager learning, providing an example that uses these approaches. **OR** `6(b)` Explain the radial basis function and its role in instance-based learning. *(Unit V)*

#### Paper 2: `5305/5` — `sem paper 2025.pdf` (Duplicates: `Sem 2026.pdf`, `sem 03-01-2026.pdf`)
- **Course:** B.Tech. (CSE) VII-Semester (CBCS), Prof. Elective-V(a) — Machine Learning | **Time:** 3 Hours | **Max Marks:** 70
- **Part A (`5 × 2 = 10`):**
  - `1(a)` Give the rule for estimating training values *(Unit I)*
  - `1(b)` Define Entropy *(Unit III)*
  - `1(c)` Define Information gain *(Unit III)*
  - `1(d)` List the two steps of EM algorithm for convergence. *(Unit IV)*
  - `1(e)` Define Residual *(Unit V)*
- **Part B (`5 × 12 = 60`):**
  - `2(a)` Explain the process of learning a system. **Or** `2(b)` Discuss applications of machine learning. *(Unit I)*
  - `3(a)` Describe the decision tree representation and problems for decision tree learning **Or** `3(b)` Discuss Hypothesis space search in decision tree learning. *(Unit III)*
  - `4(a)` Describe Inductive Bias in decision tree learning. **Or** `4(b)` Describe Minimum Description Length principle. *(Unit III)*
  - `5(a)` Explain Naïve Bayes classifier with example. **Or** `5(b)` Describe the Gradient Descent and Stochastic GD, Perceptron and Delta Rule. Compare and contrast. *(Unit IV / V)*
  - `6(a)` Describe K-nearest Neighbor learning Algorithm for continues [continuous] valued target function. **Or** `6(b)` Compare and contrast Lazy Learning and easy [eager] learning. *(Unit V)*

#### Paper 3: `6333/6` — `MACHINE LEARNING SEM QUESTION PAPER 2026.pdf`
- **Course:** B.Tech. (AI&ML) V-Semester (CBCS) — Machine Learning | **Time:** 3 Hours | **Max Marks:** 70
- **Part A (`5 × 2 = 10`):**
  - `1(a)` Discuss the effects of overfitting and underfitting with examples. *(Unit I)*
  - `1(b)` Define a binary classifier with an example. *(Unit II)*
  - `1(c)` Describe the purpose of a kernel in SVM. *(Unit IV)*
  - `1(d)` What is bagging, and how is it different from pasting? *(Unit VI)*
  - `1(e)` Explain how logical computations can be performed using artificial neurons. *(Unit V)*
- **Part B (`5 × 12 = 60`):**
  - `2(a)` Compare and contrast instance-based learning and model-based learning. How do algorithms like k-NN fit into instance-based learning? **OR** `2(b)` Describe the different types of machine learning systems. What are the main challenges faced in machine learning? Discuss challenges such as data quality, model complexity. *(Unit I)*
  - `3(a)` Describe multi label classification and how it differs from multiclass classification. Provide an example where multi label classification might be more appropriate. **OR** `3(b)` What are the key steps involved, and how is the decision boundary determined in a binary classification problem? What are the main performance metrics for classification models, and how do accuracy, precision, recall, and F1 score contribute to evaluating the model's performance? *(Unit II)*
  - `4(a)` Describe online SVMs and how they differ from traditional batch SVMs. Explain the Gaussian Radial Basis Function (RBF) kernel in SVM, how it works? **OR** `4(b)` Explain how quadratic programming is used in training SVM. What is the optimization problem that SVM solves, and how does quadratic programming help find the optimal hyper plane? *(Unit IV)*
  - `5(a)` Implement a bagging model using Scikit-learn to predict house prices, detailing the steps involved in data preparation, model training, and evaluation. **OR** `5(b)` Explain how a decision tree is trained using the CART (Classification and Regression Trees) algorithm. *(Unit VI / III)*
  - `6(a)` Compare dimensionality reduction using projection methods with manifold learning. Discuss the role of the activation function in Multi-Layer Perceptrons (MLPs) and its significance in model performance and learning. **OR** `6(b)` Explain how k-means clustering works. Provide an example illustrating how data points are grouped into clusters and how centroids are updated during the process. Compare agglomerative and divisive hierarchical clustering. *(Unit VI & V)*

#### Paper 4: `6454/1` — `ML SEM PAPER 3-2 2026.pdf`
- **Course:** B.Tech. (Data Science) VI-Semester (CBCS) — Machine Learning | **Time:** 3 Hours | **Max Marks:** 70
- **Part A (`5 × 2 = 10`):**
  - `1(a)` Define Batch Learning and Online Learning. *(Unit I)*
  - `1(b)` Define Overfitting. *(Unit I)*
  - `1(c)` What is the role of Entropy in Decision Trees? *(Unit III)*
  - `1(d)` State the function of a Kernel in SVM. *(Unit IV)*
  - `1(e)` Mention one application of Dimensionality Reduction. *(Unit VI)*
- **Part B (`5 × 12 = 60`):**
  - `2(a)` Describe various applications of Machine Learning across domains. **Or** `2(b)` Analyze the convergence behavior of Gradient Descent based on learning rate. *(Unit I / II)*
  - `3(a)` Explain K-Nearest Neighbors algorithm with advantages and limitations. **Or** `3(b)` How is Information Gain calculated in the ID3 algorithm? *(Unit V / III)*
  - `4(a)` Given a cost function for Linear Regression, derive the Gradient Descent steps. **Or** `4(b)` Explain evaluation metrics: Precision, Recall, F1-score, and ROC Curve in detail. *(Unit II)*
  - `5(a)` Explain how the Kernel Trick allows SVM to handle non-linear data. **Or** `5(b)` What is the architecture of a Multilayer Perceptron (MLP)? How is it trained using Backpropagation? *(Unit IV / V)*
  - `6(a)` Differentiate between Bagging and Boosting with examples. **Or** `6(b)` Evaluate the benefits and limitations of Dimensionality Reduction in real-world sharing? *(Unit VI)*

### 5.2 Internal OR-Choice Pairing Analysis

| Paper | Q2 Pairing | Q3 Pairing | Q4 Pairing | Q5 Pairing | Q6 Pairing |
|---|---|---|---|---|---|
| **`5305/3`** | Types of Learning Systems **OR** Designing a Learning System | Decision Tree Algorithm **OR** Linear Regression | Issues in Decision Tree **OR** Bayes' Theorem | Naive Bayes **OR** Backpropagation | Lazy vs. Eager Learning **OR** Radial Basis Function (RBF) |
| **`5305/5`** | Learning a System **OR** ML Applications | DT Representation & Problems **OR** Hypothesis Space Search | Inductive Bias in DT **OR** MDL Principle | Naive Bayes **OR** GD, SGD, Perceptron & Delta Rule | k-NN (Continuous) **OR** Lazy vs. Eager Learning |
| **`6333/6`** | Instance vs. Model-based (k-NN) **OR** Types & Challenges of ML | Multilabel vs. Multiclass **OR** Binary Classification & Metrics | Online SVM & RBF Kernel **OR** SVM QP Optimization | Sklearn Bagging (House Prices) **OR** CART Decision Tree | Projection vs. Manifold + MLP Activation **OR** k-Means + Hierarchical Clustering |
| **`6454/1`** | ML Applications **OR** GD Convergence & Learning Rate | k-NN Algorithm **OR** Information Gain in ID3 | Linear Regression GD Derivation **OR** Precision, Recall, F1 & ROC | SVM Kernel Trick **OR** MLP Architecture & Backpropagation | Bagging vs. Boosting **OR** Dimensionality Reduction Benefits/Limits |

**Strategic Examination Insight:** Notice how the university frequently pairs **a theory/algorithm question against a mathematical derivation or another major unit topic** (e.g., *Linear Regression GD vs. Classification Metrics*, *Naive Bayes vs. Backpropagation*, *k-NN vs. ID3 Information Gain*, *Bagging Coding vs. CART*). Preparing **both** sides of every pair protects you against tricky sub-questions (like `6333/6` Q5a requiring Scikit-learn code or `5305/5` Q4b asking MDL).

---

## 6. Topic Frequency and Priority Analysis

*(Only the 4 actual unique papers discovered in the directory are listed; no years or papers are fabricated. Note: `sem paper 2025.pdf` is `5305/5`, and `MACHINE LEARNING SEM QUESTION PAPER 2026.pdf` / `ML SEM PAPER 3-2 2026.pdf` are `6333/6` & `6454/1`; `5305/3` is undated.)*

### 6.1 Topic Frequency Table Across Discovered Papers

| Topic | Unified Unit | `5305/3` (CSE) | `5305/5` (CSE) | `6333/6` (AI&ML) | `6454/1` (DS) | Custom Papers | Frequency (out of 4) |
|---|---|---|---|---|---|---|---|
| **k-Nearest Neighbor (k-NN)** | V | Q1e | Q6a | Q2a | Q3a | None in folder | **4 / 4** |
| **Decision Trees (ID3 / CART / Entropy / IG)** | III | Q1b, Q3a, Q4a | Q1b, Q1c, Q3a, Q3b | Q5b | Q1c, Q3b | None in folder | **4 / 4** |
| **Artificial Neural Networks / MLP / Backprop / Perceptron** | V | Q5b | Q5b | Q1e, Q6a | Q5b | None in folder | **4 / 4** |
| **Applications of ML** | I | Q1a | Q2b | — | Q2a | None in folder | **3 / 4** |
| **Types / Classification of ML Systems** | I | Q2a | — | Q2a, Q2b | Q1a | None in folder | **3 / 4** |
| **Gradient Descent / Linear Regression** | II | Q3b | Q5b | — | Q2b, Q4a | None in folder | **3 / 4** |
| **Overfitting / Issues / Challenges in ML** | I / III | Q4a | Q3a | Q1a, Q2b | Q1b | None in folder | **3 / 4** |
| **Designing / Process of Learning System** | I | Q2b | Q1a, Q2a | — | — | None in folder | **2 / 4** |
| **Inductive Bias & Hypothesis Space** | III | Q1b, Q1c | Q3b, Q4a | — | — | None in folder | **2 / 4** |
| **Naive Bayes / Bayes' Theorem / BBN** | IV | Q1d, Q4b, Q5a | Q5a | — | — | None in folder | **2 / 4** |
| **Lazy vs. Eager Learning** | V | Q6a | Q6b | — | — | None in folder | **2 / 4** |
| **SVM & Kernel Trick / RBF Kernel / QP** | IV | — | — | Q1c, Q4a, Q4b | Q1d, Q5a | None in folder | **2 / 4** |
| **Classification Metrics (Precision, Recall, F1, ROC)** | II | — | — | Q3b | Q4b | None in folder | **2 / 4** |
| **Ensemble Learning (Bagging / Pasting / Boosting)** | VI | — | — | Q1d, Q5a | Q6a | None in folder | **2 / 4** |
| **Dimensionality Reduction** | VI | — | — | Q6a | Q1e, Q6b | None in folder | **2 / 4** |
| **Radial Basis Function (RBF)** | V / IV | Q6b | — | Q4a (RBF Kernel) | — | None in folder | **2 / 4** |
| **EM Algorithm / MDL Principle / Residual** | IV / III / V | — | Q1d, Q1e, Q4b | — | — | None in folder | **1 / 4** |
| **Binary / Multiclass / Multilabel Classification** | II | — | — | Q1b, Q3a, Q3b | — | None in folder | **1 / 4** |
| **k-Means & Hierarchical Clustering** | VI | — | — | Q6b | — | None in folder | **1 / 4** |

### 6.2 Repeated Question Patterns

1. **Repeated Verbatim or Near-Verbatim:**
   - *"Applications of Machine Learning"* (`5305/3` Q1a, `5305/5` Q2b, `6454/1` Q2a).
   - *"Naive Bayes classifier with example"* (`5305/3` Q5a, `5305/5` Q5a).
   - *"Lazy and eager learning"* (`5305/3` Q6a, `5305/5` Q6b).
   - *"Purpose / Function of a Kernel in SVM"* (`6333/6` Q1c, `6454/1` Q1d).
   - *"Define Overfitting / Effects of Overfitting"* (`6333/6` Q1a, `6454/1` Q1b).
2. **Repeated with Different Wording:**
   - *"Designing a learning system"* (`5305/3` Q2b) ↔ *"Process of learning a system"* (`5305/5` Q2a).
   - *"Classification of learning systems"* (`5305/3` Q2a) ↔ *"Types of ML systems"* (`6333/6` Q2b).
   - *"Issues in decision tree learning"* (`5305/3` Q4a) ↔ *"Problems for decision tree learning"* (`5305/5` Q3a).
   - *"Backpropagation algorithm in ANN"* (`5305/3` Q5b) ↔ *"MLP architecture & Backpropagation"* (`6454/1` Q5b).
   - *"Performance metrics: Accuracy, Precision, Recall, F1"* (`6333/6` Q3b) ↔ *"Precision, Recall, F1-score, ROC Curve"* (`6454/1` Q4b).
3. **High-Value Syllabus Concepts Appearing in Only 1 Paper (Important Not to Skip):**
   - `5305/5`: Rule for estimating training values (`1a`), EM algorithm two steps (`1d`), Residual (`1e`), MDL principle (`4b`), GD/SGD/Perceptron/Delta Rule (`5b`).
   - `6333/6`: Multilabel vs. Multiclass (`3a`), SVM Quadratic Programming (`4b`), Online SVMs (`4a`), Scikit-learn Bagging Regressor for house prices (`5a`), CART (`5b`), Projection vs. Manifold learning (`6a`), k-Means & Hierarchical Clustering (`6b`).

### 6.3 Priority Classification (A / B / C / D)

> **Disclaimer:** Frequency indicates historical emphasis across the 4 university papers; no question is guaranteed to appear. Prepare Priority A and B completely, and cover C and D so both OR choices remain safe.

- **Priority A (4/4 or 3/4 papers — Essential Core):** k-NN (discrete & continuous), Decision Trees (ID3, Entropy, Information Gain), ANN / MLP / Backpropagation, Applications & Types of ML, Linear Regression & Gradient Descent, Overfitting & Underfitting.
- **Priority B (2/4 papers — Strong Track-Specific Core):** Naive Bayes & Bayes' Theorem, SVM & Kernel Trick (RBF kernel), Classification Metrics (Precision, Recall, F1, ROC), Bagging vs. Boosting & Bagging vs. Pasting, Dimensionality Reduction (Projection vs. Manifold), Designing a Learning System, Inductive Bias & Hypothesis Space, Lazy vs. Eager Learning.
- **Priority C (1/4 papers, 12-mark Part B — High-Impact Differentiation):** CART algorithm, k-Means & Hierarchical Clustering, SVM Quadratic Programming & Online SVM, Multiclass vs. Multilabel & Decision Boundary, MDL Principle, Perceptron & Delta Rule, RBF in Instance-Based Learning, Scikit-learn Bagging House Price Code.
- **Priority D (1/4 papers, 2-mark Part A / Specific Definitions):** Rule for estimating training values, Bayesian Belief Networks purpose, EM algorithm two convergence steps, Residual definition, Logical computations with artificial neurons.

---
## 7. Unit-Wise Comprehensive Study Material

> **Note on Sources:** Because no textbook PDF was present in the directory, topic selection and terminology follow the 4 university question papers (`5305/3`, `5305/5`, `6333/6`, `6454/1`), while detailed theoretical, mathematical, and algorithmic elaborations are provided from standard Machine Learning textbooks (Tom M. Mitchell's *Machine Learning* for Track A; Aurélien Géron's *Hands-On Machine Learning* for Track B) as **supplementary textbook explanations**.

---

### Unit I: Machine Learning Foundations, Designing Learning Systems, Types, and Challenges

*(Covers: `5305/3` Q1a, Q2a, Q2b; `5305/5` Q1a, Q2a, Q2b; `6333/6` Q1a, Q2a, Q2b; `6454/1` Q1a, Q1b, Q2a)*

#### A. Definition
- **Machine Learning (Tom Mitchell's Formal Definition — supplementary standard textbook definition):** *"A computer program is said to learn from experience $E$ with respect to some class of tasks $T$ and performance measure $P$, if its performance at tasks in $T$, as measured by $P$, improves with experience $E$."*
- **Batch (Offline) Learning (`6454/1` Q1a):** A learning paradigm in which the system is trained using all available data at once (offline), then deployed to production without further learning until retrained from scratch on updated datasets.
- **Online Learning (`6454/1` Q1a):** A learning paradigm in which the system is trained incrementally by feeding data instances sequentially (individually or in small mini-batches), continuously adapting its parameters on the fly.
- **Overfitting (`6333/6` Q1a, `6454/1` Q1b):** A modeling error in which a model learns the noise and random fluctuations in the training data rather than the underlying pattern, yielding very low training error but high generalization (test) error.
- **Underfitting (`6333/6` Q1a):** A modeling error in which a model is too simple to capture the underlying structure of the data, resulting in high error on both training and test datasets.

#### B. Introduction
Traditional software relies on explicitly programmed rules (`if-else` logic), which fail when rules are too complex or change dynamically (e.g., spam filtering, speech recognition, medical imaging). Machine Learning (ML) replaces brittle hand-coded rules with statistical algorithms that automatically extract patterns from historical data, enabling generalization to unseen inputs. Understanding how to **design a learning system**, choose the right **learning paradigm**, and manage **challenges like data quality and overfitting** is foundational to every subsequent ML algorithm.

#### C. Detailed Explanation

##### 1. Designing a Learning System / Process of Learning a System (`5305/3` Q2b, `5305/5` Q2a, `5305/5` Q1a)
*(Supplementary textbook context: Tom Mitchell, Ch. 1 — Checkers Learning Example)*
Designing a learning system involves five systematic steps:
1. **Choosing the Training Experience ($E$):**
   - **Direct vs. Indirect feedback:** Direct feedback gives explicit correct moves/labels for each state; indirect feedback gives only the final outcome (win/loss), requiring *credit assignment* to intermediate steps.
   - **Degree of learner control:** Teacher-supplied examples vs. learner-selected queries vs. autonomous exploration.
   - **Representativeness of training distribution:** Training distribution must match the test distribution on which performance $P$ is measured.
2. **Choosing the Target Function ($V$):**
   - Decide exact knowledge to learn. In checkers, rather than learning `ChooseMove(b)` directly (which is difficult to learn), we define an evaluation function $V: B \rightarrow \mathbb{R}$ mapping board state $b$ to a real score.
3. **Choosing a Representation for the Target Function ($\hat{V}$):**
   - Expressibility vs. training data requirement trade-off. Often represented as a linear combination of board features:
     $$\hat{V}(b) = w_0 + w_1 x_1 + w_2 x_2 + w_3 x_3 + w_4 x_4 + w_5 x_5 + w_6 x_6$$
4. **Choosing a Function Approximation Algorithm (Estimating Training Values & Weight Update):**
   - **Rule for Estimating Training Values (`5305/5` Q1a):** Since only the final game outcome is known directly, intermediate board state training values $V_{\text{train}}(b)$ are estimated from the learner's current approximation of the **successor state** $\text{Successor}(b)$ (the next board state after the opponent also moves):
     $$V_{\text{train}}(b) \leftarrow \hat{V}(\text{Successor}(b))$$
   - **Adjusting the Weights (LMS / Widrow-Hoff Weight Update Rule):** Minimize the squared error $E = \sum (V_{\text{train}}(b) - \hat{V}(b))^2$:
     $$w_i \leftarrow w_i + \eta \left(V_{\text{train}}(b) - \hat{V}(b)\right) x_i$$
     where $\eta$ is a small positive learning rate (e.g., $0.1$).
5. **Final Design (Four Software Modules):** Performance System, Critic, Generalizer, and Experiment Generator.

##### 2. Main Challenges Faced in Machine Learning (`6333/6` Q2b, Q1a)
*(Supplementary textbook context: Aurélien Géron, Ch. 1)*
- **Data-Related Challenges (Data Quality & Quantity):**
  1. *Insufficient Quantity of Training Data:* Even simple algorithms need thousands of examples, and deep neural networks often need millions.
  2. *Nonrepresentative Training Data:* Sampling bias (sample too small or flawed sampling method) prevents generalization.
  3. *Poor-Quality Data:* Missing values, outliers, measurement noise, and mislabeled targets degrade model accuracy ("garbage in, garbage out").
  4. *Irrelevant Features:* Presence of uninformative features increases noise; requires feature selection and feature engineering.
- **Algorithm / Model Complexity Challenges:**
  5. *Overfitting the Training Data:* Model complexity is too high relative to data size/noise (high variance). Remedy: gather more data, simplify model (fewer parameters/features), apply regularization ($L_1/L_2$), or reduce noise.
  6. *Underfitting the Training Data:* Model is too simple/constrained (high bias). Remedy: select a more powerful model, feed better features, or reduce regularization constraints.

#### D. Types and Classifications of Machine Learning Systems (`5305/3` Q2a, `6333/6` Q2a, Q2b, `6454/1` Q1a)

ML systems are classified along **three orthogonal criteria**:

1. **Based on Human Supervision:**
   - **Supervised Learning:** Training data includes desired labels/targets (e.g., Spam filtering, House price prediction). Subtypes: *Classification* (discrete labels) and *Regression* (continuous values).
   - **Unsupervised Learning:** Training data is unlabeled; system discovers hidden structure (e.g., $k$-Means clustering, PCA dimensionality reduction, anomaly detection).
   - **Semi-Supervised Learning:** Combines a small amount of labeled data with a large amount of unlabeled data (e.g., Google Photos face clustering).
   - **Reinforcement Learning (RL):** An *agent* observes an *environment*, performs *actions*, and receives *rewards/penalties* to learn an optimal *policy* (e.g., game-playing bots, robotics).

2. **Based on Incremental Learning Capability:**
   - **Batch (Offline) Learning:** Learns from the full dataset at once; cannot learn incrementally; computationally expensive to retrain.
   - **Online Learning:** Learns sequentially from streaming data; adapts to changing patterns (*concept drift*); controlled by the *learning rate* (high rate adapts quickly but forgets old data; low rate learns smoothly but is slow to adapt). Also handles *out-of-core* learning for datasets too big for RAM.

3. **Based on How They Generalize (`6333/6` Q2a):**
   - **Instance-Based Learning:** Memorizes training instances and generalizes to new queries using a similarity/distance measure (e.g., $k$-Nearest Neighbors, RBF networks).
   - **Model-Based Learning:** Builds a parameterized mathematical model from training data (e.g., Linear Regression, SVM, Neural Networks) by optimizing a utility/cost function, then discards training instances at inference time.

#### E. Architecture / Workflow (Designing a Learning System — 4 Modules)

```mermaid
flowchart LR
    P["Performance System<br/>(Solves task T using learned hypothesis)"] -->|Solution trace / game history| C["Critic<br/>(Generates training examples <b, V_train(b)>)"]
    C -->|Training examples| G["Generalizer<br/>(Updates hypothesis weights via LMS)"]
    G -->|Updated Hypothesis H| P
    G -->|Current Hypothesis H| E["Experiment Generator<br/>(Proposes new practice problems)"]
    E -->|New problem instance| P
```
*Diagram explanation:* In Tom Mitchell's learning system architecture, the **Experiment Generator** supplies a new problem to the **Performance System**, which produces a solution trace. The **Critic** evaluates the trace using the successor-state training value rule to create labeled training pairs $\langle b, V_{\text{train}}(b)\rangle$, and the **Generalizer** updates the hypothesis parameters to improve future performance.

#### F. Mathematical Formulation
- **Target Function Approximation:**
  $$\hat{V}(b) = w_0 + \sum_{i=1}^{n} w_i x_i$$
- **Training Value Estimation (`5305/5` Q1a):**
  $$V_{\text{train}}(b) \leftarrow \hat{V}(\text{Successor}(b))$$
- **LMS Weight Update Rule:**
  $$w_i \leftarrow w_i + \eta \left(V_{\text{train}}(b) - \hat{V}(b)\right) x_i$$
- **Bias–Variance Tradeoff (Generalization Error):**
  $$\text{Expected Test Error} = \text{Bias}^2 + \text{Variance} + \text{Irreducible Noise}$$
  - *Underfitting* $\leftrightarrow$ High Bias, Low Variance.
  - *Overfitting* $\leftrightarrow$ Low Bias, High Variance.

#### G. Algorithms (General ML Workflow)
1. **Objective:** Learn mapping $f: X \rightarrow Y$ that minimizes generalization error on unseen data.
2. **Input:** Raw dataset $D = \{(x^{(i)}, y^{(i)})\}_{i=1}^m$.
3. **Steps:** Data collection & cleaning $\rightarrow$ Train/Validation/Test split $\rightarrow$ Feature scaling/engineering $\rightarrow$ Model selection & training $\rightarrow$ Hyperparameter tuning & regularization $\rightarrow$ Evaluation on held-out test set.

#### H. Diagrams (Bias-Variance / Overfitting vs. Underfitting)
```
Error
  ^
  |  \                              / Test (Generalization) Error
  |   \       Optimal              /
  |    \      Balance             /
  |     \       |                /
  |      \      v               /
  |       \_____.______________/
  |        \                  /
  |         \________________/______ Training Error
  |
  +------------------------------------> Model Complexity
     Underfitting           Overfitting
     (High Bias)           (High Variance)
```
*Diagram explanation:* As model complexity increases, training error steadily decreases, whereas test error forms a U-shaped curve—falling initially (reducing underfitting) and rising again past the optimal capacity point (overfitting).

#### I. Python Implementation (Demonstrating Underfitting vs. Optimal Fit vs. Overfitting)
```python
import numpy as np
from sklearn.preprocessing import PolynomialFeatures
from sklearn.linear_model import LinearRegression
from sklearn.pipeline import make_pipeline
from sklearn.metrics import mean_squared_error

# Generate synthetic non-linear data: y = 0.5*x^2 + x + 2 + noise
rng = np.random.default_rng(42)
X = np.linspace(-3, 3, 40).reshape(-1, 1)
y = 0.5 * X.ravel()**2 + X.ravel() + 2 + rng.normal(0, 0.8, size=len(X))

X_train, X_test = X[:30], X[30:]
y_train, y_test = y[:30], y[30:]

for degree, label in [(1, "Underfit"), (2, "Good Fit"), (15, "Overfit")]:
    model = make_pipeline(PolynomialFeatures(degree), LinearRegression())
    model.fit(X_train, y_train)
    train_mse = mean_squared_error(y_train, model.predict(X_train))
    test_mse = mean_squared_error(y_test, model.predict(X_test))
    print(f"Degree {degree:2d} ({label:8s}) -> Train MSE: {train_mse:.3f}, Test MSE: {test_mse:.3f}")
```
*Expected output pattern:* Degree 1 shows high Train & Test MSE (underfitting); Degree 2 achieves low Train & Test MSE (optimal generalization); Degree 15 achieves near-zero Train MSE but huge Test MSE (overfitting).

#### J. Advantages and Disadvantages (ML Systems Overview)
- **Advantages:** Automates complex rule discovery; adapts to changing environments (online learning); scales across massive datasets; uncovers non-obvious patterns.
- **Disadvantages:** Requires large, clean, representative datasets; vulnerable to overfitting/underfitting; interpretability can be poor ("black-box" models); sensitive to distribution shift.

#### K. Applications of Machine Learning (`5305/3` Q1a, `5305/5` Q2b, `6454/1` Q2a)
1. **Healthcare:** Disease diagnosis from medical scans (tumors, diabetic retinopathy), drug discovery, patient risk prediction.
2. **Finance:** Credit card fraud detection, algorithmic trading, loan default/credit scoring.
3. **Natural Language Processing (NLP):** Email spam filtering, machine translation, sentiment analysis, chatbots.
4. **Computer Vision & Autonomous Vehicles:** Face recognition, lane/pedestrian detection, OCR.
5. **E-Commerce & Recommendation Systems:** Personalized product/movie recommendations (collaborative filtering), customer churn prediction.
6. **Cybersecurity & Manufacturing:** Network intrusion detection, predictive maintenance of industrial machinery.

#### L. Comparison Tables

| Criterion | Batch (Offline) Learning | Online Learning |
|---|---|---|
| **Training Method** | Uses entire dataset at once | Learns incrementally (instance/mini-batch) |
| **Adaptability** | Static until full retraining | Adapts immediately to new data / concept drift |
| **Compute & Storage** | High time & memory per retrain | Low memory; ideal for streaming / huge data |
| **Risk** | Becomes stale over time | Bad/noisy incoming data degrades live model quickly |

| Criterion | Instance-Based Learning | Model-Based Learning |
|---|---|---|
| **Mechanism** | Memorizes training instances; compares new points via similarity | Fits explicit parameters/structure from data |
| **Training Time** | Very fast (often $O(1)$ storage) | Slower (optimization over dataset) |
| **Prediction Time** | Slow ($O(N)$ distance checks) | Fast ($O(1)$ / $O(d)$ evaluation) |
| **Examples** | $k$-NN, RBF Networks | Linear Regression, SVM, MLP, Decision Trees |

#### M. Examination-Ready Conclusion
Machine learning provides a principled framework for building adaptive software systems where performance improves with experience. Careful design of the training experience, target function, and approximation rule—combined with rigorous control of data quality, learning mode (batch vs. online), and model complexity (preventing overfitting and underfitting)—ensures reliable real-world generalization.

---

### Unit II: Linear Regression, Gradient Descent, Classification, and Evaluation Metrics

*(Covers: `5305/3` Q3b; `5305/5` Q5b; `6333/6` Q1b, Q3a, Q3b; `6454/1` Q2b, Q4a, Q4b)*

#### A. Definition
- **Linear Regression (`5305/3` Q3b):** A supervised learning algorithm that models the linear relationship between one or more input features $\mathbf{x}$ and a continuous target variable $y$ by fitting a hyperplane $\hat{y} = \theta_0 + \theta_1 x_1 + \dots + \theta_n x_n$ that minimizes residual errors.
- **Gradient Descent (`6454/1` Q2b, Q4a):** A generic first-order iterative optimization algorithm that finds the minimum of a differentiable cost function $J(\boldsymbol{\theta})$ by updating parameters in the direction opposite to the gradient of the cost function.
- **Binary Classifier (`6333/6` Q1b):** A supervised classification model that distinguishes between exactly two mutually exclusive classes (e.g., Positive vs. Negative, Spam vs. Not Spam, Digit "5" vs. "Not-5").
- **Decision Boundary (`6333/6` Q3b):** A hypersurface in the feature space that separates regions assigned to different class labels by a classifier.

#### B. Introduction
Regression predicts continuous quantities (e.g., house prices, salary), while classification predicts discrete categories (e.g., disease positive/negative, email tags). **Gradient Descent** is the core optimization engine behind linear regression, logistic regression, and neural networks. Equally critical in exams is evaluating classifiers properly—especially on imbalanced datasets where raw accuracy is misleading and **Precision, Recall, F1-score, and ROC Curves** are essential.

#### C. Detailed Explanation

##### 1. Linear Regression & Gradient Descent Step Derivation (`5305/3` Q3b, `6454/1` Q4a)
In Linear Regression with $m$ training instances and $n$ features (setting $x_0^{(i)} = 1$ for bias):
- **Hypothesis:** $h_\theta(\mathbf{x}^{(i)}) = \boldsymbol{\theta}^T \mathbf{x}^{(i)} = \theta_0 + \theta_1 x_1^{(i)} + \dots + \theta_n x_n^{(i)}$
- **Mean Squared Error (MSE) Cost Function:**
  $$J(\boldsymbol{\theta}) = \frac{1}{2m} \sum_{i=1}^{m} \left(h_\theta(\mathbf{x}^{(i)}) - y^{(i)}\right)^2$$
  *(Note: Factor $\frac{1}{2}$ simplifies the derivative; Géron uses $\frac{1}{m}$, which produces factor $\frac{2}{m}$—both yield the exact same optimal $\boldsymbol{\theta}$. State clearly which factor you use in the exam!)*
- **Derivation of Partial Derivative wrt $\theta_j$:**
  $$\frac{\partial J(\boldsymbol{\theta})}{\partial \theta_j} = \frac{\partial}{\partial \theta_j} \left[\frac{1}{2m} \sum_{i=1}^{m} \left(\boldsymbol{\theta}^T \mathbf{x}^{(i)} - y^{(i)}\right)^2\right]$$
  Applying the chain rule:
  $$\frac{\partial J(\boldsymbol{\theta})}{\partial \theta_j} = \frac{1}{2m} \sum_{i=1}^{m} 2 \left(\boldsymbol{\theta}^T \mathbf{x}^{(i)} - y^{(i)}\right) \cdot \frac{\partial}{\partial \theta_j}\left(\sum_{k=0}^{n} \theta_k x_k^{(i)} - y^{(i)}\right)$$
  $$\frac{\partial J(\boldsymbol{\theta})}{\partial \theta_j} = \frac{1}{m} \sum_{i=1}^{m} \left(h_\theta(\mathbf{x}^{(i)}) - y^{(i)}\right) x_j^{(i)}$$
- **Gradient Descent Update Rule (simultaneous update for all $j = 0, \dots, n$):**
  $$\theta_j \leftarrow \theta_j - \alpha \frac{1}{m} \sum_{i=1}^{m} \left(h_\theta(\mathbf{x}^{(i)}) - y^{(i)}\right) x_j^{(i)}$$
  In vectorized matrix form (using $\text{MSE}(\boldsymbol{\theta}) = \frac{1}{m}\|\mathbf{X}\boldsymbol{\theta}-\mathbf{y}\|_2^2$):
  $$\nabla_{\boldsymbol{\theta}} \text{MSE}(\boldsymbol{\theta}) = \frac{2}{m} \mathbf{X}^T (\mathbf{X}\boldsymbol{\theta} - \mathbf{y}), \qquad \boldsymbol{\theta}^{(\text{next})} = \boldsymbol{\theta} - \eta \nabla_{\boldsymbol{\theta}} \text{MSE}(\boldsymbol{\theta})$$

##### 2. Convergence Behavior of Gradient Descent Based on Learning Rate ($\eta$ or $\alpha$) (`6454/1` Q2b)
The **learning rate** $\eta$ controls the step size taken along the negative gradient:
1. **Too Small Learning Rate ($\eta \ll \eta_{\text{opt}}$):** Updates are tiny; the algorithm converges very slowly and requires excessive iterations, risking premature termination before reaching the minimum.
2. **Optimal Learning Rate ($\eta \approx \eta_{\text{opt}}$):** Cost decreases steadily and monotonically; reaches the global minimum (for convex MSE) smoothly in reasonable iterations.
3. **Too Large Learning Rate ($\eta > \eta_{\text{max}}$):** Steps overshoot the valley floor, oscillating back and forth across the minimum and **diverging** ($J(\boldsymbol{\theta}) \to \infty$).
4. **Effect of Feature Scaling & Learning Schedules:** Unscaled features create elongated elliptical contours where GD zigzags slowly; StandardScaler/MinMaxScaler makes contours circular for fast convergence. A *learning schedule* gradually reduces $\eta$ in SGD to settle near the minimum.

##### 3. Binary, Multiclass, and Multilabel Classification (`6333/6` Q1b, Q3a, Q3b)
- **Key Steps in Binary Classification (`6333/6` Q3b):**
  1. Data preparation & relabeling target into binary $\{0, 1\}$ (or $\{-1, +1\}$).
  2. Feature scaling and train/test split (stratified).
  3. Model selection & training (e.g., Logistic Regression, SGDClassifier, SVM) to learn weights $\mathbf{w}$ and bias $b$.
  4. **Determining the Decision Boundary:** Compute decision score $z = \mathbf{w}^T \mathbf{x} + b$ (or probability $\hat{p} = \sigma(z)$). The decision boundary is the hyperplane $\mathbf{w}^T \mathbf{x} + b = 0$ (or $\hat{p} = \tau$, default threshold $\tau = 0.5$). Points with $\mathbf{w}^T\mathbf{x} + b \ge 0$ are classified as Positive ($1$); otherwise Negative ($0$). Adjusting threshold $\tau$ shifts Precision vs. Recall.
  5. Evaluation using Cross-Validation, Confusion Matrix, Precision, Recall, F1, and ROC-AUC.
- **Multiclass vs. Multilabel Classification (`6333/6` Q3a):**
  - **Multiclass Classification:** Assigns **exactly one** label from $K > 2$ mutually exclusive classes to each instance (e.g., classifying digits `0–9`; strategies: *One-vs-Rest [OvR]* and *One-vs-One [OvO]*).
  - **Multilabel Classification:** Outputs **multiple binary tags simultaneously** for a single instance; labels are **not mutually exclusive** (e.g., tagging a photo with `[Alice, Bob]`, or tagging a movie with `[Action, Sci-Fi, Comedy]`).

##### 4. Classification Performance Metrics (`6333/6` Q3b, `6454/1` Q4b)
From a binary **Confusion Matrix**:

| | Predicted Negative ($0$) | Predicted Positive ($1$) |
|---|---|---|
| **Actual Negative ($0$)** | **TN** (True Negative) | **FP** (False Positive / Type I Error) |
| **Actual Positive ($1$)** | **FN** (False Negative / Type II Error) | **TP** (True Positive) |

- **Accuracy:** $\frac{TP + TN}{TP + TN + FP + FN}$ — Misleading on imbalanced datasets (e.g., 99% accuracy by always predicting "Not Fraud").
- **Precision:** $\frac{TP}{TP + FP}$ — Out of all predicted positives, how many are truly positive? Crucial when **FP is costly** (e.g., spam filter blocking important mail, safe-video filter for kids).
- **Recall (Sensitivity / TPR):** $\frac{TP}{TP + FN}$ — Out of all actual positives, how many did the model detect? Crucial when **FN is costly** (e.g., cancer screening, shoplifter/fraud detection).
- **Precision/Recall Tradeoff:** Raising the decision threshold increases Precision and lowers Recall; lowering the threshold increases Recall and lowers Precision.
- **F1-Score:** Harmonic mean of Precision and Recall:
  $$F_1 = \frac{2 \cdot \text{Precision} \cdot \text{Recall}}{\text{Precision} + \text{Recall}} = \frac{2TP}{2TP + FP + FN}$$
  Harmonic mean penalizes extreme imbalance (high F1 requires *both* Precision and Recall to be high).
- **ROC Curve & AUC (`6454/1` Q4b):** Plots **True Positive Rate ($\text{TPR} = \text{Recall} = \frac{TP}{TP+FN}$)** on the Y-axis against **False Positive Rate ($\text{FPR} = \frac{FP}{FP+TN} = 1 - \text{Specificity}$)** on the X-axis across all classification thresholds. A random classifier lies on the diagonal ($\text{AUC} = 0.5$); a perfect classifier hugs the top-left corner ($\text{AUC} = 1.0$).

#### D. Types of Gradient Descent (`5305/5` Q5b)
1. **Batch Gradient Descent:** Uses the entire training set ($m$ examples) per step. Stable path, slow on large datasets.
2. **Stochastic Gradient Descent (SGD):** Picks 1 random instance per step. Very fast per step, handles huge datasets and escapes shallow local minima, but bounces erratically around the minimum.
3. **Mini-Batch Gradient Descent:** Computes gradient on small random batches (e.g., 32–256 samples). Combines vectorization speed with smoother convergence.

#### E. Architecture / Workflow (Linear Regression & Binary Classification Pipeline)
```mermaid
flowchart LR
    X["Input Features X"] --> M["Linear Combination<br/>z = w^T x + b"]
    M -->|Regression| Yhat["Continuous Output y_hat = z<br/>(Minimize MSE via GD)"]
    M -->|Binary Classification| S["Threshold / Sigmoid<br/>p_hat = sigma(z) >= tau"]
    S --> C["Class 0 or 1<br/>(Evaluate: CM, P, R, F1, ROC)"]
```

#### F. Mathematical Formulation
- **Normal Equation (Closed-form Linear Regression):** $\hat{\boldsymbol{\theta}} = (\mathbf{X}^T \mathbf{X})^{-1}\mathbf{X}^T \mathbf{y}$
- **Gradient Descent Update:** $\theta_j := \theta_j - \eta \frac{1}{m}\sum_{i=1}^m (h_\theta(\mathbf{x}^{(i)}) - y^{(i)}) x_j^{(i)}$
- **SGD Update (single sample $i$):** $\theta_j := \theta_j - \eta (h_\theta(\mathbf{x}^{(i)}) - y^{(i)}) x_j^{(i)}$
- **Metrics:** $\text{Precision} = \frac{TP}{TP+FP}$, $\text{Recall} = \frac{TP}{TP+FN}$, $F_1 = \frac{2PR}{P+R}$, $\text{FPR} = \frac{FP}{FP+TN}$

#### G. Algorithms (Batch Gradient Descent for Linear Regression)
- **Objective:** Find $\boldsymbol{\theta}$ minimizing $J(\boldsymbol{\theta}) = \frac{1}{2m}\sum (h_\theta(\mathbf{x}^{(i)}) - y^{(i)})^2$.
- **Input:** Training data $(\mathbf{X}, \mathbf{y})$, learning rate $\eta$, iterations $T$ (or tolerance $\epsilon$).
- **Output:** Learned weight vector $\boldsymbol{\theta}$.
- **Pseudocode:**
  ```text
  Initialize theta randomly (or zeros)
  For t = 1 to T:
      grad = (1 / m) * X^T * (X * theta - y)
      theta = theta - eta * grad
      If ||eta * grad|| < epsilon: break
  Return theta
  ```
- **Complexity:** Batch GD per iteration: $O(mn)$, total $O(Tmn)$ (faster than Normal Equation $O(n^3)$ when feature count $n$ is large).

#### H. Diagrams (Learning Rate Convergence & ROC Curve)
```
Cost J(θ)                                   TPR (Recall)
  ^  Small η      Optimal η     Large η       1.0 +----------------* Perfect (AUC=1)
  |  \            \             \   / \  /        |               / .
  |   \            \             \ /   \/         |             /   .
  |    \            \             X               |           /     . Random
  |     \____        \_____      / \              |         /  ROC  . (AUC=0.5)
  +----------> iter  +---->     +------>          0.0 +----+---------+---> FPR
```
*Diagram explanation:* Left: Small $\eta$ crawls slowly; optimal $\eta$ descends smoothly to the minimum; large $\eta$ overshoots and diverges. Right: ROC curve plots TPR vs. FPR; larger Area Under the Curve (AUC) indicates better class separation.

#### I. Python Implementation (Linear Regression via GD & Classifier Metrics)
```python
import numpy as np
from sklearn.metrics import confusion_matrix, precision_score, recall_score, f1_score, roc_auc_score

# 1. Batch Gradient Descent for Linear Regression (y = 4 + 3x)
X_raw = np.array([[1.0], [2.0], [3.0], [4.0], [5.0]])
y = np.array([7.1, 9.9, 13.0, 16.2, 18.9])
m = len(y)
X_b = np.c_[np.ones((m, 1)), X_raw]  # add bias term x0 = 1
theta = np.zeros(2)
lr = 0.05

for _ in range(1000):
    gradients = (1 / m) * X_b.T @ (X_b @ theta - y)
    theta -= lr * gradients

print("Learned [theta_0, theta_1]:", np.round(theta, 3))

# 2. Classification Metrics Example
y_true = np.array([1, 0, 1, 1, 0, 1, 0, 0, 1, 0])
y_prob = np.array([0.9, 0.2, 0.8, 0.4, 0.1, 0.7, 0.6, 0.3, 0.95, 0.05])
y_pred = (y_prob >= 0.5).astype(int)

print("Confusion Matrix:\n", confusion_matrix(y_true, y_pred))
print("Precision:", precision_score(y_true, y_pred))
print("Recall:", recall_score(y_true, y_pred))
print("F1:", f1_score(y_true, y_pred))
print("ROC-AUC:", roc_auc_score(y_true, y_prob))
```

#### J. Advantages and Disadvantages
- **Linear Regression & GD:** *Pros:* Simple, interpretable weights, scales well to high dimensions via GD/SGD. *Cons:* Assumes linear relationship; sensitive to outliers; GD requires learning rate tuning and feature scaling.
- **Evaluation Metrics:** *Pros:* Precision/Recall/F1/ROC handle class imbalance and asymmetric error costs accurately. *Cons:* Choosing an operating threshold requires domain cost analysis; ROC-AUC can look overly optimistic under extreme negative-class dominance (where Precision-Recall curve is preferred).

#### K. Applications
- Linear Regression: Housing price prediction, sales forecasting, trend estimation.
- Binary/Multilabel Classification & Metrics: Medical diagnosis (high recall), spam detection (high precision), multi-tag image annotation (multilabel), credit risk scoring (ROC-AUC).

#### L. Comparison Tables

| Criterion | Multiclass Classification | Multilabel Classification |
|---|---|---|
| **Labels per Instance** | Exactly **one** class | **Zero, one, or multiple** classes simultaneously |
| **Mutual Exclusivity** | Classes are mutually exclusive | Labels are non-exclusive |
| **Output Vector Example** | `[0, 0, 1, 0]` (one-hot) | `[1, 0, 1, 1]` (multi-hot binary tags) |
| **Example Use Case** | Handwritten digit recognition (`0–9`) | Face recognition of multiple people in one photo |

#### M. Examination-Ready Conclusion
Linear Regression optimized via Gradient Descent forms the cornerstone of parametric predictive modeling, where proper choice of learning rate governs convergence speed and stability. For classification tasks, defining the decision boundary and evaluating predictions with Precision, Recall, F1-score, and ROC curves ensures reliable performance assessment beyond misleading raw accuracy.

---

### Unit III: Decision Tree Learning, Hypothesis Space, Inductive Bias, and MDL

*(Covers: `5305/3` Q1b, Q1c, Q3a, Q4a; `5305/5` Q1b, Q1c, Q3a, Q3b, Q4a, Q4b; `6333/6` Q5b; `6454/1` Q1c, Q3b)*

#### A. Definition
- **Decision Tree (`5305/5` Q3a):** A non-parametric supervised learning model representing a learned target function as a hierarchical tree where each **internal node** tests an attribute, each **branch** corresponds to an attribute value (or split condition), and each **leaf node** assigns a class label (or numeric value).
- **Entropy (`5305/5` Q1b, `6454/1` Q1c):** An information-theoretic measure of impurity or uncertainty in a collection of examples $S$. For binary classes: $\text{Entropy}(S) = -p_+\log_2 p_+ - p_-\log_2 p_-$.
- **Information Gain (`5305/5` Q1c, `6454/1` Q3b):** The expected reduction in entropy caused by partitioning dataset $S$ according to attribute $A$.
- **Hypothesis Space in Decision Tree (`5305/3` Q1b, `5305/5` Q3b):** The set $H$ of all possible decision trees that can be constructed over the instance attributes (representing all disjunctions of conjunctions of attribute constraints).
- **Inductive Bias (`5305/3` Q1c, `5305/5` Q4a):** The set of assumptions a learning algorithm uses to generalize from finite training examples and predict outputs for unseen instances.
- **Minimum Description Length (MDL) Principle (`5305/5` Q4b):** A model-selection principle rooted in Occam's Razor stating that the best hypothesis $h$ is the one that minimizes the sum of the encoding length of the hypothesis $L_{C_1}(h)$ plus the encoding length of the training data given the hypothesis $L_{C_2}(D|h)$.

#### B. Introduction
Decision trees are among the most widely tested algorithms in your university papers (appearing in **all 4 papers**!). They convert complex tabular rules into human-readable `if-then` disjunctions of conjunctions, require little data preprocessing, and naturally handle both categorical and numerical data via **ID3** (Track A & DS) and **CART** (Track B AI&ML).

#### C. Detailed Explanation

##### 1. Decision Tree Representation (`5305/5` Q3a)
*(Supplementary textbook context: Tom Mitchell, Ch. 3)*
- A decision tree classifies instances by sorting them down from the root to a leaf node.
- Expressively, any decision tree corresponds to a **disjunction (OR) of conjunctions (AND)** of attribute constraints!
  - Example (*PlayTennis*): $(\text{Outlook}=\text{Sunny} \land \text{Humidity}=\text{Normal}) \lor (\text{Outlook}=\text{Overcast}) \lor (\text{Outlook}=\text{Rain} \land \text{Wind}=\text{Weak})$.
- Appropriate for problems with attribute-value pairs, discrete target functions (classification), disjunctive descriptions, and possible noise/missing attributes.

##### 2. Hypothesis Space Search in Decision Tree Learning (`5305/3` Q1b, `5305/5` Q3b)
ID3 performs a **hill-climbing (greedy) search** through the space $H$ of all possible decision trees:
- **Search Direction:** Simple-to-complex (starts with an empty tree, progressively adds attributes maximizing Information Gain).
- **Key Properties of ID3's Search:**
  1. $H$ is **complete** for finite discrete functions (any discrete function can be represented by some tree), so the true target function is guaranteed to lie in $H$ (unlike Candidate-Elimination over restricted conjunctive spaces).
  2. ID3 maintains only a **single current hypothesis** (cannot tell how many consistent trees exist, nor perform version-space active querying).
  3. **No backtracking:** Once an attribute is chosen at a node, ID3 never reconsiders it; hence it can converge to **locally optimal** solutions rather than the globally smallest tree.
  4. Uses **statistical measures (Information Gain)** over all examples at each step rather than single-instance sensitivity—making it robust to noisy training examples.

##### 3. Inductive Bias in Decision Tree Learning (`5305/3` Q1c, `5305/5` Q4a)
- **Approximate Inductive Bias of ID3:** *"Shorter trees are preferred over longer trees."*
- **More Precisely:** *"Shorter trees are preferred over larger trees, and trees that place high information gain attributes close to the root are preferred over those that do not."*
- **Restriction Bias vs. Preference Bias** *(also noted in handwritten margin on `sem 03-01-2026.pdf`!)*:
  - **Preference (Search) Bias (ID3):** Searches a complete hypothesis space $H$ but *prefers* certain hypotheses (shorter trees) via its search heuristic.
  - **Restriction (Language) Bias (e.g., Candidate-Elimination):** Restricts the hypothesis space $H$ itself (e.g., only conjunctions of literals) and searches exhaustively within that incomplete space.
  - *Why Preference Bias is usually safer:* A preference bias allows representing the true target function even if it is complex, whereas a restriction bias fails completely if the target concept lies outside the restricted $H$.

##### 4. Minimum Description Length (MDL) Principle (`5305/5` Q4b)
From Bayes' MAP rule: $h_{\text{MAP}} = \arg\max_{h \in H} P(D|h)P(h) = \arg\min_{h \in H} [-\log_2 P(h) - \log_2 P(D|h)]$.
By Shannon's coding theorem, the optimal code length for an event of probability $p$ is $-\log_2 p$ bits:
$$h_{\text{MDL}} = \arg\min_{h \in H} \left[ L_{C_1}(h) + L_{C_2}(D|h) \right]$$
- $L_{C_1}(h)$: Bits required to describe the tree (model complexity). Larger trees cost more bits.
- $L_{C_2}(D|h)$: Bits required to encode the misclassifications/exceptions of $D$ given $h$. Accurate trees cost fewer error bits (0 bits if 100% consistent).
- **Role in Decision Trees:** Provides an objective tradeoff between tree size and training errors, serving as a principled stopping/pruning criterion to prevent overfitting.

##### 5. Issues / Problems in Decision Tree Learning (`5305/3` Q4a, `5305/5` Q3a)
1. **Avoiding Overfitting the Data:** Overly deep trees memorize noise. *Solutions:*
   - **Pre-pruning:** Stop growing early (e.g., when Gain is statistically insignificant via $\chi^2$ test, or `max_depth` / `min_samples_split`).
   - **Post-pruning (more successful in practice):** Grow full tree, then prune subtrees using *Reduced-Error Pruning* (using a validation set) or *Rule Post-Pruning* (convert tree to rules, prune preconditions, sort by accuracy—used in C4.5).
2. **Incorporating Continuous-Valued Attributes:** Sort values, identify adjacent pairs with different target labels, evaluate candidate thresholds $c = \frac{a_i + a_{i+1}}{2}$, and pick threshold maximizing Information Gain.
3. **Alternative Attribute Selection Measures (Gain Bias):** Information Gain favors attributes with *many distinct values* (e.g., `Date` gets maximum Gain by creating 1-sample leaves). *Solution:* Use **Gain Ratio** (penalizes via Split Information):
   $$\text{GainRatio}(S, A) = \frac{\text{Gain}(S, A)}{\text{SplitInformation}(S, A)}, \quad \text{SplitInformation}(S, A) = -\sum_{i=1}^c \frac{|S_i|}{|S|} \log_2 \frac{|S_i|}{|S|}$$
4. **Handling Missing Attribute Values:** Assign most common value at node $n$ (or among same-class samples), or split fractionally across branches weighted by observed proportions.
5. **Handling Attributes with Differing Costs:** Divide Gain by cost, e.g., $\frac{\text{Gain}^2(S,A)}{\text{Cost}(A)}$ (medical diagnostic tests).

#### D. Types of Decision Tree Algorithms (ID3 vs. CART)
- **ID3 (Iterative Dichotomiser 3):** Multi-way splits on categorical features using **Entropy & Information Gain**.
- **C4.5:** Extension of ID3 using **Gain Ratio**, continuous thresholds, missing values, and rule post-pruning.
- **CART (Classification and Regression Trees) (`6333/6` Q5b):** Produces strictly **binary trees** (every node splits into exactly two children using feature $k$ and threshold $t_k$). Uses **Gini Impurity** (or Entropy) for classification and **MSE** reduction for regression.

#### E. Architecture / Workflow (CART Algorithm — `6333/6` Q5b)
```mermaid
flowchart TD
    A["Start at Node with Training Subset S"] --> B{"Stopping Condition Met?<br/>(Pure node, max_depth, min_samples_split)"}
    B -->|Yes| L["Create Leaf Node<br/>(Majority class / Mean target)"]
    B -->|No| C["Search all features k and thresholds t_k<br/>Minimize CART Cost J(k, t_k)"]
    C --> D["Split S into S_left (x_k <= t_k)<br/>and S_right (x_k > t_k)"]
    D --> E["Recurse on S_left and S_right"]
```

#### F. Mathematical Formulation
1. **Entropy (c classes):**
   $$\text{Entropy}(S) = -\sum_{i=1}^{c} p_i \log_2 p_i$$
   *(Convention: $0\log_2 0 = 0$; range $[0, \log_2 c]$, or $[0, 1]$ for binary).*
2. **Information Gain (`6454/1` Q3b):**
   $$\text{Gain}(S, A) = \text{Entropy}(S) - \sum_{v \in \text{Values}(A)} \frac{|S_v|}{|S|} \text{Entropy}(S_v)$$
3. **Gini Impurity (CART Classification — `6333/6` Q5b):**
   $$G_i = 1 - \sum_{k=1}^{c} p_{i,k}^2$$
   **CART Classification Cost Function:**
   $$J(k, t_k) = \frac{m_{\text{left}}}{m} G_{\text{left}} + \frac{m_{\text{right}}}{m} G_{\text{right}}$$
4. **CART Regression Cost Function:**
   $$J(k, t_k) = \frac{m_{\text{left}}}{m} \text{MSE}_{\text{left}} + \frac{m_{\text{right}}}{m} \text{MSE}_{\text{right}}, \quad \text{MSE}_{\text{node}} = \frac{1}{m_{\text{node}}} \sum_{i \in \text{node}} (\hat{y}_{\text{node}} - y^{(i)})^2$$

#### G. Algorithms (ID3 & CART)
- **ID3 Pseudocode (`5305/3` Q3a):**
  ```text
  ID3(Examples, Target_attribute, Attributes):
    Create Root node
    If all Examples are positive: return single-node tree Root with label = +
    If all Examples are negative: return single-node tree Root with label = -
    If Attributes is empty: return Root with label = most common Target_attribute in Examples
    Else:
      A = attribute from Attributes that best classifies Examples (max Information Gain)
      Set decision attribute for Root = A
      For each possible value v_i of A:
        Add a new tree branch below Root corresponding to A = v_i
        Let Examples_vi = subset of Examples with A = v_i
        If Examples_vi is empty:
          Add leaf node with label = most common Target_attribute in Examples
        Else:
          Add subtree ID3(Examples_vi, Target_attribute, Attributes - {A})
    Return Root
  ```
- **Complexity:** CART training is $O(n \times m \log_2 m)$ where $n$ is features and $m$ is instances; inference is $O(\log_2 m)$ (tree depth).

#### H. Diagrams (Sample PlayTennis Decision Tree)
```
              [Outlook]
             /    |    \
        Sunny  Overcast  Rain
         /        |        \
   [Humidity]   [Yes]     [Wind]
    /      \              /    \
  High    Normal       Strong  Weak
   /         \           /       \
 [No]       [Yes]      [No]     [Yes]
```

#### I. Python Implementation (CART Decision Tree Classifier in Scikit-Learn)
```python
from sklearn.datasets import load_iris
from sklearn.tree import DecisionTreeClassifier, export_text
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score

iris = load_iris()
X_train, X_test, y_train, y_test = train_test_split(
    iris.data, iris.target, test_size=0.2, random_state=42
)

# Use criterion="gini" for CART or "entropy" for ID3-style impurity
clf = DecisionTreeClassifier(criterion="gini", max_depth=3, random_state=42)
clf.fit(X_train, y_train)

y_pred = clf.predict(X_test)
print("Test Accuracy:", accuracy_score(y_test, y_pred))
print(export_text(clf, feature_names=iris.feature_names))
```

#### J. Advantages and Disadvantages
- **Advantages:** Easy to understand and interpret (white-box); requires minimal data preparation (no feature scaling needed); handles both numerical and categorical features; non-linear decision boundaries.
- **Disadvantages:** Prone to overfitting without pruning/`max_depth`; high variance (small changes in data produce very different trees); greedy splits are locally optimal (NP-complete to find global optimum); axis-aligned orthogonal boundaries struggle with diagonal splits.

#### K. Applications
Credit loan approval rules, medical triage & clinical decision systems, customer churn classification, base learners inside Random Forests and Gradient Boosted Trees.

#### L. Comparison Table: ID3 vs. CART

| Feature | ID3 (`5305/3`, `5305/5`, `6454/1`) | CART (`6333/6`) |
|---|---|---|
| **Branching** | Multi-way splits (one branch per value) | Strictly **binary** splits |
| **Splitting Criterion** | Entropy & Information Gain | Gini Impurity (Classification) / MSE (Regression) |
| **Target Types** | Classification only (categorical targets) | Both Classification and Regression |
| **Continuous Features** | Not supported natively (needs discretization) | Supported natively via threshold search $t_k$ |
| **Pruning** | None in basic ID3 | Cost-complexity pruning (`ccp_alpha`) |

#### M. Examination-Ready Conclusion
Decision tree learning constructs interpretable, non-parametric models through greedy impurity reduction. While ID3 uses Information Gain and exhibits an inductive bias toward shorter trees (governed theoretically by MDL), CART extends tree learning to binary splits over both classification and regression tasks—with pruning remaining essential to prevent overfitting.

---
### Unit IV: Bayesian Learning and Support Vector Machines

*(Covers: `5305/3` Q1d, Q4b, Q5a; `5305/5` Q1d, Q5a; `6333/6` Q1c, Q4a, Q4b; `6454/1` Q1d, Q5a)*

#### A. Definition
- **Bayes' Theorem (`5305/3` Q4b):** A probabilistic rule that updates the prior probability of a hypothesis $P(h)$ to its posterior probability $P(h|D)$ upon observing training data $D$: $P(h|D) = \frac{P(D|h)P(h)}{P(D)}$.
- **Naive Bayes Classifier (`5305/3` Q5a, `5305/5` Q5a):** A probabilistic Bayesian classifier that predicts the most probable class $v_{\text{NB}}$ assuming **conditional independence** among all input attributes given the target class.
- **Bayesian Belief Network (BBN) (`5305/3` Q1d):** A directed acyclic graph (DAG) probabilistic graphical model representing conditional dependencies and independencies among a set of random variables via local Conditional Probability Tables (CPTs).
- **Expectation-Maximization (EM) Algorithm (`5305/5` Q1d):** An iterative maximum-likelihood estimation algorithm for finding model parameters in the presence of unobserved (latent/hidden) variables through alternating **E-step** and **M-step** updates.
- **Support Vector Machine (SVM) (`6333/6` Q4a, Q4b, `6454/1` Q5a):** A discriminative supervised learning model that finds the optimal separating hyperplane maximizing the margin between classes, using support vectors and the kernel trick for non-linear boundaries.
- **Kernel in SVM (`6333/6` Q1c, `6454/1` Q1d, Q5a):** A similarity function $K(\mathbf{a}, \mathbf{b}) = \phi(\mathbf{a})^T \phi(\mathbf{b})$ that computes the dot product in a high-dimensional feature space directly from original input vectors without explicitly computing the transformation $\phi(\mathbf{x})$.

#### B. Introduction
Unit IV covers two powerful classification families across the two syllabus tracks: **probabilistic generative learning (Bayes' Theorem, Naive Bayes, BBNs, EM)** in Track A (`5305/3`, `5305/5`) and **maximum-margin discriminative learning (SVM, Quadratic Programming, Kernel Trick, RBF Kernel, Online SVMs)** in Track B (`6333/6`, `6454/1`).

#### C. Detailed Explanation

##### 1. Bayes' Theorem & MAP/ML Hypotheses (`5305/3` Q4b)
*(Supplementary textbook context: Tom Mitchell, Ch. 6)*
$$P(h|D) = \frac{P(D|h)\,P(h)}{P(D)}$$
- **$P(h)$ (Prior):** Initial probability of hypothesis $h$ before seeing $D$.
- **$P(D|h)$ (Likelihood):** Probability of observing data $D$ given hypothesis $h$ holds.
- **$P(D)$ (Evidence / Marginal Likelihood):** Total probability of $D$ across all hypotheses ($\sum_h P(D|h)P(h)$).
- **$P(h|D)$ (Posterior):** Updated probability of $h$ after observing $D$.
- **MAP Hypothesis ($h_{\text{MAP}}$):** $\arg\max_{h \in H} P(D|h)P(h)$ (dropping constant $P(D)$).
- **ML Hypothesis ($h_{\text{ML}}$):** When priors $P(h)$ are uniform, $h_{\text{ML}} = \arg\max_{h \in H} P(D|h)$.

##### 2. Naive Bayes Classifier (`5305/3` Q5a, `5305/5` Q5a)
To classify instance $\mathbf{x} = \langle a_1, a_2, \dots, a_n \rangle$ into target class $v_j \in V$:
$$v_{\text{MAP}} = \arg\max_{v_j \in V} P(v_j) P(a_1, a_2, \dots, a_n \mid v_j)$$
Estimating the full joint likelihood $P(a_1, \dots, a_n \mid v_j)$ directly requires exponentially many samples. Naive Bayes makes the **conditional independence assumption**: given $v_j$, attributes are independent:
$$P(a_1, \dots, a_n \mid v_j) = \prod_{i=1}^{n} P(a_i \mid v_j)$$
Hence:
$$v_{\text{NB}} = \arg\max_{v_j \in V} P(v_j) \prod_{i=1}^{n} P(a_i \mid v_j)$$
- **Zero-Frequency Problem & Laplace (m-estimate) Smoothing:** If a particular attribute value never appears with class $v_j$ ($n_c = 0$), the product becomes $0$. Fix with $m$-estimate:
  $$\hat{P}(a_i \mid v_j) = \frac{n_c + m \cdot p}{n + m}$$
  (Laplace smoothing sets $m = |V_i|$ and $p = 1/|V_i|$ so $+1$ is added to each numerator).

##### 3. Purpose of Bayesian Belief Networks (`5305/3` Q1d)
- Naive Bayes assumes *all* attributes are conditionally independent given the class—too restrictive in practice.
- A **Bayesian Belief Network (BBN)** solves the opposite extreme (full joint distribution over $n$ variables needs $O(2^n)$ entries) by encoding **selective conditional independence** in a DAG: each node is conditionally independent of its non-descendants given its immediate parents:
  $$P(Y_1, \dots, Y_n) = \prod_{i=1}^{n} P(Y_i \mid \text{Parents}(Y_i))$$
- **Purpose:** Compactly represent joint distributions, perform probabilistic inference (diagnostic, causal, and inter-causal reasoning) even with missing variables, and combine domain knowledge with data.

##### 4. EM Algorithm & Two Steps for Convergence (`5305/5` Q1d)
When data contains hidden/latent variables (e.g., Gaussian Mixture Models where cluster assignments $z_{ij}$ are unknown), maximizing log-likelihood directly has no closed form. EM iterates between two steps until convergence (guaranteed monotonic non-decrease of log-likelihood $\mathcal{L}(\theta)$ to a local maximum):
1. **E-Step (Expectation Step):** Given current parameter estimates $h$ (e.g., $\theta^{(t)}$), compute the expected value of the log-likelihood with respect to the conditional distribution of hidden variables $Z$ given observed data $X$:
   $$Q(h' \mid h) = E_{Z \mid X, h}\left[\ln P(X, Z \mid h')\right]$$
2. **M-Step (Maximization Step):** Choose new parameters $h \leftarrow h'$ that maximize $Q(h' \mid h)$:
   $$h^{(t+1)} = \arg\max_{h'} Q(h' \mid h^{(t)})$$

##### 5. SVM Optimization & Quadratic Programming (`6333/6` Q4b)
*(Supplementary textbook context: Aurélien Géron, Ch. 5)*
SVM finds a hyperplane $\mathbf{w}^T \mathbf{x} + b = 0$ separating classes $t^{(i)} \in \{-1, +1\}$ with the **widest margin** ($\text{margin} = \frac{2}{\|\mathbf{w}\|_2}$). Maximizing $\frac{2}{\|\mathbf{w}\|}$ is equivalent to minimizing $\frac{1}{2}\mathbf{w}^T\mathbf{w}$:
- **Hard-Margin Primal QP Problem:**
  $$\min_{\mathbf{w}, b} \frac{1}{2} \mathbf{w}^T \mathbf{w} \quad \text{subject to} \quad t^{(i)}(\mathbf{w}^T \mathbf{x}^{(i)} + b) \ge 1 \quad \forall i=1,\dots,m$$
- **Soft-Margin Primal QP Problem (handles overlapping data & outliers via slack $\zeta^{(i)} \ge 0$ and penalty $C$):**
  $$\min_{\mathbf{w}, b, \boldsymbol{\zeta}} \frac{1}{2} \mathbf{w}^T \mathbf{w} + C \sum_{i=1}^{m} \zeta^{(i)} \quad \text{s.t.} \quad t^{(i)}(\mathbf{w}^T \mathbf{x}^{(i)} + b) \ge 1 - \zeta^{(i)}, \; \zeta^{(i)} \ge 0$$
- **How Quadratic Programming (QP) Helps:** Because the objective $\frac{1}{2}\mathbf{w}^T\mathbf{w}$ is a **convex quadratic function** subject to **linear inequality constraints**, it is a standard convex **Quadratic Programming** problem:
  $$\min_{\mathbf{p}} \frac{1}{2} \mathbf{p}^T \mathbf{H} \mathbf{p} + \mathbf{f}^T \mathbf{p} \quad \text{s.t.} \quad \mathbf{A}\mathbf{p} \le \mathbf{b}$$
  Convexity guarantees a **unique global optimum** (no spurious local minima!). Furthermore, converting to the **Lagrangian Dual QP** optimizes multipliers $\alpha^{(i)} \ge 0$ solely via dot products $(\mathbf{x}^{(i)})^T \mathbf{x}^{(j)}$, enabling the Kernel Trick; only **Support Vectors** have $\alpha^{(i)} > 0$.

##### 6. Kernel Trick & Gaussian RBF Kernel (`6333/6` Q1c, Q4a, `6454/1` Q1d, Q5a)
- **Why Kernels Are Needed:** Real-world datasets are often **not linearly separable** in original feature space. Mapping data via a non-linear transformation $\phi(\mathbf{x})$ into a higher-dimensional space makes it linearly separable, but computing $\phi(\mathbf{x})$ explicitly can be computationally prohibitive (or infinite-dimensional!).
- **The Kernel Trick:** In the dual SVM objective, instances appear only as dot products $\phi(\mathbf{x}^{(i)})^T \phi(\mathbf{x}^{(j)})$. A **Kernel function** $K(\mathbf{a}, \mathbf{b})$ computes that high-dimensional dot product directly in input space:
  - *Linear Kernel:* $K(\mathbf{a}, \mathbf{b}) = \mathbf{a}^T \mathbf{b}$
  - *Polynomial Kernel:* $K(\mathbf{a}, \mathbf{b}) = (\gamma \mathbf{a}^T \mathbf{b} + r)^d$
  - **Gaussian Radial Basis Function (RBF) Kernel (`6333/6` Q4a):**
    $$K(\mathbf{a}, \mathbf{b}) = \exp\left(-\gamma \|\mathbf{a} - \mathbf{b}\|^2\right), \quad \gamma > 0$$
    - *How RBF Works:* Measures similarity between $\mathbf{a}$ and a landmark/support vector $\mathbf{b}$ as a bell-shaped Gaussian decaying from $1$ (when $\mathbf{a} = \mathbf{b}$) toward $0$ as Euclidean distance $\|\mathbf{a}-\mathbf{b}\|$ grows. Effectively maps inputs into an **infinite-dimensional** feature space.
    - *Hyperparameter $\gamma$:* Small $\gamma$ gives a wide Gaussian bell and smooth decision boundary (risk of underfitting); large $\gamma$ gives a narrow bell around each instance and irregular islands around points (risk of overfitting).

##### 7. Online SVMs vs. Traditional Batch SVMs (`6333/6` Q4a)
- **Traditional Batch SVM:** Solves the global QP over the entire training matrix (via SMO or interior-point solvers). Complexity scales $O(m^2)$ to $O(m^3)$ in samples $m$; cannot update incrementally when new samples arrive.
- **Online SVM:** Processes training examples **one at a time or in mini-batches** using **Stochastic Gradient Descent on the primal hinge-loss objective** (e.g., `SGDClassifier(loss="hinge")`):
  $$J(\mathbf{w}, b) = \frac{1}{2}\mathbf{w}^T\mathbf{w} + C \sum_{i=1}^{m} \max\left(0, 1 - t^{(i)}(\mathbf{w}^T\mathbf{x}^{(i)} + b)\right)$$
  *(For kernelized online SVMs, methods like LASVM or Random Fourier Features / Nyström approximation bound the number of support vectors).* Scales linearly $O(m)$ with data size and handles streaming/out-of-core datasets.

#### D. Types & Variations
- **Naive Bayes Variants:** Multinomial NB (word counts/text), Bernoulli NB (binary presence), Gaussian NB (continuous features assuming normal distribution).
- **SVM Variants:** Linear SVM (Hard/Soft Margin), Non-linear Kernel SVM (Poly, RBF, Sigmoid), Support Vector Regression (SVR), Online SGD-Hinge SVM.

#### E. Architecture / Workflow (SVM Dual & Kernel Trick)
```mermaid
flowchart LR
    X["Input Data (Non-linearly Separable)"] --> K["Compute Kernel Matrix<br/>K(x_i, x_j) = exp(-gamma ||x_i - x_j||^2)"]
    K --> QP["Solve Dual Convex QP<br/>Find alpha_i >= 0"]
    QP --> SV["Identify Support Vectors<br/>(alpha_i > 0)"]
    SV --> D["Decision Function<br/>sign(sum alpha_i t_i K(x_i, x) + b)"]
```

#### F. Mathematical Formulation
- **Bayes' Theorem:** $P(h|D) = \frac{P(D|h)P(h)}{P(D)}$
- **Naive Bayes Decision Rule:** $v_{\text{NB}} = \arg\max_{v_j \in V} P(v_j)\prod_{i=1}^n P(a_i|v_j)$
- **SVM Dual QP:**
  $$\max_{\boldsymbol{\alpha}} \sum_{i=1}^m \alpha^{(i)} - \frac{1}{2}\sum_{i=1}^m \sum_{j=1}^m \alpha^{(i)}\alpha^{(j)}t^{(i)}t^{(j)}K(\mathbf{x}^{(i)}, \mathbf{x}^{(j)}) \quad \text{s.t. } 0 \le \alpha^{(i)} \le C,\; \sum_{i=1}^m \alpha^{(i)}t^{(i)} = 0$$
- **RBF Kernel:** $K(\mathbf{a}, \mathbf{b}) = \exp(-\gamma\|\mathbf{a}-\mathbf{b}\|^2)$

#### G. Algorithms (Naive Bayes Training & Inference)
- **Training:** Compute class priors $\hat{P}(v_j) = \frac{|D_{v_j}|}{|D|}$ and conditional probabilities $\hat{P}(a_i|v_j)$ (with Laplace smoothing) for every attribute value and class.
- **Inference:** Given query $\mathbf{x}$, evaluate $P(v_j)\prod_i P(a_i|v_j)$ for each class $v_j$ and output $\arg\max$.
- **Complexity:** Training $O(m \cdot n)$; Inference $O(|V| \cdot n)$ — extremely fast!

#### H. Diagrams (Maximum Margin Hyperplane & Support Vectors)
```
x2
 ^     o  o  (Class +1)        /   /   /
 |   o   (o) <--- Support     /   /   /
 |       /   Vector          /   /   /  Margin = 2 / ||w||
 |      /  +----------------/---/---/
 |     /  /  Optimal Hyperplane (w^T x + b = 0)
 |    /  /     (x) <--- Support Vector (Class -1)
 |   /  /     x   x
 +-----------------------------------------> x1
```

#### I. Python Implementation (Naive Bayes & RBF Kernel SVM)
```python
from sklearn.datasets import make_moons
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import make_pipeline
from sklearn.svm import SVC
from sklearn.naive_bayes import GaussianNB
from sklearn.metrics import accuracy_score

X, y = make_moons(n_samples=300, noise=0.2, random_state=42)
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.25, random_state=42)

# 1. Gaussian Naive Bayes
nb = GaussianNB().fit(X_train, y_train)
print("Naive Bayes Accuracy:", accuracy_score(y_test, nb.predict(X_test)))

# 2. SVM with Gaussian RBF Kernel (always scale features before SVM!)
rbf_svm = make_pipeline(StandardScaler(), SVC(kernel="rbf", gamma=1.0, C=5.0))
rbf_svm.fit(X_train, y_train)
print("RBF SVM Accuracy:", accuracy_score(y_test, rbf_svm.predict(X_test)))
```

#### J. Advantages and Disadvantages
- **Naive Bayes:** *Pros:* Fast, works well on small data & high-dimensional text, handles missing values easily, no hyperparameter search needed. *Cons:* Conditional independence assumption rarely holds exactly; probability outputs can be poorly calibrated.
- **SVM:** *Pros:* Unique global optimum (convex QP), effective in high-dimensional spaces, memory-efficient (uses only support vectors), handles non-linear data via kernels. *Cons:* Slow on large $m$ (batch QP), requires feature scaling, sensitive to $C$ and $\gamma$, does not output probabilities directly without Platt scaling.

#### K. Applications
- **Bayes / BBN / EM:** Spam filtering, document classification, medical diagnosis, missing-data clustering (GMM via EM).
- **SVM:** Image classification, handwritten digit recognition, bioinformatics (protein/gene classification), text categorization, anomaly detection.

#### L. Comparison Table: Batch SVM vs. Online SVM (`6333/6` Q4a)

| Criterion | Traditional Batch SVM | Online SVM |
|---|---|---|
| **Training Data Access** | Requires full dataset in memory | Processes 1 instance or mini-batch at a time |
| **Optimization Method** | Dual Quadratic Programming (SMO / QP) | Primal SGD on Hinge Loss |
| **Scalability ($m$ samples)** | $O(m^2)$ to $O(m^3)$ | $O(m)$ linear time |
| **Adaptability** | Must retrain from scratch on new data | Updates weights incrementally on live streams |
| **Kernel Support** | Exact non-linear kernels (RBF, Poly) | Usually linear; non-linear requires approximations |

#### M. Examination-Ready Conclusion
Bayesian learning provides a rigorous probabilistic foundation—from exact Bayes updates and fast Naive Bayes classification to structured BBNs and EM for latent variables—while Support Vector Machines offer maximum-margin discriminative guarantees through convex Quadratic Programming and the Kernel Trick.

---

### Unit V: Artificial Neural Networks and Instance-Based Learning

*(Covers: `5305/3` Q1e, Q5b, Q6a, Q6b; `5305/5` Q1e, Q5b, Q6a, Q6b; `6333/6` Q1e, Q2a, Q6a; `6454/1` Q3a, Q5b)*

#### A. Definition
- **Artificial Neuron / Perceptron (`5305/5` Q5b, `6333/6` Q1e):** A computational unit that computes a weighted sum of inputs plus a bias ($z = \sum w_i x_i + b$) and applies an activation function (such as a step function in a Perceptron) to produce an output.
- **Multilayer Perceptron (MLP) (`6333/6` Q6a, `6454/1` Q5b):** A feedforward artificial neural network composed of an input layer, one or more hidden layers with non-linear activation functions, and an output layer, trained via Backpropagation.
- **Backpropagation (`5305/3` Q5b, `6454/1` Q5b):** A supervised learning algorithm for MLPs that computes the gradient of the loss function with respect to every weight by propagating error terms backward from the output layer to earlier layers using the chain rule, and updates weights via Gradient Descent.
- **k-Nearest Neighbor (k-NN) (`5305/3` Q1e, `5305/5` Q6a, `6333/6` Q2a, `6454/1` Q3a):** A non-parametric, lazy, instance-based algorithm that stores all training examples and predicts the label of a query point by taking the majority vote (classification) or mean/weighted average (regression) of its $k$ closest training neighbors.
- **Residual (`5305/5` Q1e):** The difference between the actual observed target value $y^{(i)}$ (or $f(x_i)$) and the model's predicted value $\hat{y}^{(i)}$ (or $\hat{f}(x_i)$): $e^{(i)} = y^{(i)} - \hat{y}^{(i)}$. *(In Mitchell's Ch. 8 RBF/regression context, residual error is $f(x) - \hat{f}(x)$ used when fitting local functions or checking regression error.)*
- **Radial Basis Function (RBF) Network (`5305/3` Q6b):** An instance-based / neural hybrid network whose hidden units apply radially symmetric kernel functions $K_u(d(\mathbf{x}_u, \mathbf{x}))$ (typically Gaussian) centered on training instances or cluster centers, combining them linearly at the output.
- **Lazy vs. Eager Learning (`5305/3` Q6a, `5305/5` Q6b):** **Lazy learning** defers generalization until a query arrives (e.g., $k$-NN, locally weighted regression), whereas **eager learning** constructs an explicit global model during training before seeing queries (e.g., Decision Trees, MLP, SVM).

#### B. Introduction
Notice that **k-NN** and **Artificial Neural Networks / Backpropagation** appeared in **all 4 out of 4 papers**! Mastering the exact mathematical distinctions between **Perceptron, Delta Rule, GD, SGD, MLP, Backpropagation**, and between **k-NN (discrete & continuous), RBF networks, and Lazy vs. Eager learning** guarantees top marks across Q5 and Q6 in both syllabus tracks.

#### C. Detailed Explanation

##### 1. Logical Computations Using Artificial Neurons (`6333/6` Q1e)
*(Supplementary textbook context: Aurélien Géron, Ch. 10 — McCulloch-Pitts / TLU)*
An artificial neuron computes $y = \text{step}(\sum w_i x_i + b)$ where $\text{step}(z) = 1$ if $z \ge 0$ else $0$ (assuming inputs $x_1, x_2 \in \{0, 1\}$, or threshold $\theta$):
- **Identity:** $y = \text{step}(x_1 - 0.5)$ ($w_1=1, b=-0.5$).
- **Logical AND ($x_1 \land x_2$):** $w_1 = 1, w_2 = 1, b = -1.5$ (or threshold $2$). Output is $1$ iff $x_1 + x_2 - 1.5 \ge 0$, i.e., $x_1=1, x_2=1$.
- **Logical OR ($x_1 \lor x_2$):** $w_1 = 1, w_2 = 1, b = -0.5$ (or threshold $1$). Output is $1$ iff $x_1 + x_2 - 0.5 \ge 0$.
- **Logical NOT ($\neg x_1$):** $w_1 = -1, b = 0.5$ (inhibitory weight; output is $1$ when $x_1=0$, and $0$ when $x_1=1$).
- **Limitation & XOR:** A single neuron computes only linearly separable functions and **cannot compute XOR**. Combining neurons into an MLP (e.g., $\text{XOR} = (x_1 \lor x_2) \land \neg(x_1 \land x_2)$) solves XOR!

##### 2. Perceptron, Delta Rule, Gradient Descent & Stochastic GD (`5305/5` Q5b)
*(Supplementary textbook context: Tom Mitchell, Ch. 4)*
- **Perceptron Training Rule:** Uses thresholded output $o = \text{sgn}(\mathbf{w}\cdot\mathbf{x}) \in \{-1, +1\}$:
  $$w_i \leftarrow w_i + \eta (t - o) x_i$$
  *Converges* in finite steps **if and only if** the training data is **linearly separable**. Fails to converge if data is not linearly separable!
- **Delta Rule & Gradient Descent (Unthresholded Linear Unit):** To handle non-linearly separable data, drop the threshold and use linear output $o = \mathbf{w}\cdot\mathbf{x}$, minimizing squared training error:
  $$E(\mathbf{w}) = \frac{1}{2} \sum_{d \in D} (t_d - o_d)^2$$
  - **Batch Gradient Descent (Delta Rule):** Updates once per epoch summing over all $d \in D$:
    $$\Delta w_i = \eta \sum_{d \in D} (t_d - o_d) x_{i,d}$$
  - **Stochastic (Incremental) Gradient Descent:** Updates immediately after each single training example $d$:
    $$\Delta w_i = \eta (t_d - o_d) x_{i,d}$$
  *Key insight:* Even when data is NOT linearly separable, the Delta Rule converges asymptotically to the **best-fit least-squares approximation**!

##### 3. MLP Architecture & Role of Activation Functions (`6333/6` Q6a, `6454/1` Q5b)
- **MLP Architecture:** Consists of an **Input Layer** (passthrough), one or more **Hidden Layers** of artificial neurons (LTUs/non-linear units), and an **Output Layer**. Every layer except the output layer typically includes a bias neuron and feeds forward into the next layer.
- **Role & Significance of Activation Functions (`6333/6` Q6a):**
  1. **Introducing Non-Linearity:** Without non-linear activation functions, stacking $L$ linear layers collapses mathematically into a single linear transformation ($W_2(W_1 \mathbf{x}) = (W_2 W_1)\mathbf{x}$), making it impossible to learn complex boundaries like XOR, images, or speech.
  2. **Differentiability for Backpropagation:** Replaces the flat/discontinuous step function (whose derivative is 0 everywhere and undefined at 0) with smooth functions having usable gradients for Gradient Descent.
  3. **Controlling Output Range & Gradient Flow:**
     - *Sigmoid:* $\sigma(z) = \frac{1}{1+e^{-z}} \in (0, 1)$ (binary probability output; suffers from vanishing gradients in deep hidden layers).
     - *Tanh:* $\tanh(z) \in (-1, 1)$ (zero-centered; also saturates).
     - *ReLU:* $\max(0, z)$ (fast, non-saturating for $z > 0$, mitigates vanishing gradient in deep networks; standard hidden-layer choice).
     - *Softmax:* Output layer for multiclass probabilities summing to $1$.

##### 4. Backpropagation Algorithm (`5305/3` Q5b, `6454/1` Q5b)
For a feedforward MLP with sigmoid activation $o = \sigma(\text{net}) = \frac{1}{1+e^{-\text{net}}}$ (whose derivative is $\sigma'(\text{net}) = o(1-o)$) minimizing $E = \frac{1}{2}\sum_{k \in \text{outputs}} (t_k - o_k)^2$:
1. **Forward Pass:** Feed input $\mathbf{x}$ through hidden layers to output layer, computing $\text{net}_j = \sum_i w_{ji} x_{ji}$ and activation $o_j = \sigma(\text{net}_j)$ for every unit.
2. **Output Layer Error Term ($\delta_k$):**
   $$\delta_k \leftarrow o_k (1 - o_k) (t_k - o_k)$$
   *(Note: Using cross-entropy loss with sigmoid/softmax simplifies $\delta_k$ cleanly to $(o_k - t_k)$ or $(t_k - o_k)$ depending on sign convention.)*
3. **Hidden Layer Error Term ($\delta_h$):** Propagate error backward from downstream layer $k$:
   $$\delta_h \leftarrow o_h (1 - o_h) \sum_{k \in \text{outputs}(h)} w_{kh} \delta_k$$
4. **Weight Update Rule:**
   $$w_{ji} \leftarrow w_{ji} + \Delta w_{ji}, \qquad \Delta w_{ji} = \eta \, \delta_j \, x_{ji}$$
   *(Often includes momentum $\alpha \Delta w_{ji}(n-1)$ to accelerate flat regions and damp oscillations.)*

##### 5. k-Nearest Neighbor (k-NN) for Discrete & Continuous Targets (`5305/3` Q1e, `5305/5` Q6a, `6333/6` Q2a, `6454/1` Q3a)
*(Supplementary textbook context: Tom Mitchell, Ch. 8)*
Given training examples $\langle \mathbf{x}_i, f(\mathbf{x}_i)\rangle$ in $\mathbb{R}^n$, distance between $\mathbf{x}_i$ and $\mathbf{x}_q$ is Euclidean distance:
$$d(\mathbf{x}_i, \mathbf{x}_q) = \sqrt{\sum_{r=1}^{n} (a_r(\mathbf{x}_i) - a_r(\mathbf{x}_q))^2}$$
Let $\mathbf{x}_1, \dots, \mathbf{x}_k$ denote the $k$ nearest training instances to query $\mathbf{x}_q$:
- **For Discrete-Valued Target Function (Classification):** Majority vote among the $k$ neighbors:
  $$\hat{f}(\mathbf{x}_q) \leftarrow \arg\max_{v \in V} \sum_{i=1}^{k} \delta(v, f(\mathbf{x}_i))$$
  where $\delta(a, b) = 1$ if $a=b$, else $0$.
- **For Continuous-Valued Target Function (Regression — `5305/5` Q6a):** Predict the **arithmetic mean** of the target values of the $k$ nearest neighbors:
  $$\hat{f}(\mathbf{x}_q) \leftarrow \frac{\sum_{i=1}^{k} f(\mathbf{x}_i)}{k}$$
- **Distance-Weighted k-NN Improvement:** Weight each neighbor's vote/value by inverse squared distance $w_i = \frac{1}{d(\mathbf{x}_q, \mathbf{x}_i)^2}$ (if $d=0$, return $f(\mathbf{x}_i)$ directly):
  $$\hat{f}(\mathbf{x}_q) \leftarrow \frac{\sum_{i=1}^{k} w_i f(\mathbf{x}_i)}{\sum_{i=1}^{k} w_i}$$
  *(Makes k-NN usable even with larger $k$, or $k=m$ globally like Shepard's method!)*

##### 6. Radial Basis Function (RBF) Network & Role in Instance-Based Learning (`5305/3` Q6b)
*(Supplementary textbook context: Tom Mitchell, Ch. 8)*
An **RBF Network** bridges instance-based learning and neural networks:
$$\hat{f}(\mathbf{x}) = w_0 + \sum_{u=1}^{k} w_u K_u(d(\mathbf{x}_u, \mathbf{x}))$$
where the kernel $K_u(d(\mathbf{x}_u, \mathbf{x}))$ is typically a Gaussian centered at $\mathbf{x}_u$ with width $\sigma_u^2$:
$$K_u(d(\mathbf{x}_u, \mathbf{x})) = \exp\left(-\frac{d^2(\mathbf{x}_u, \mathbf{x})}{2\sigma_u^2}\right)$$
- **Role in Instance-Based Learning:**
  1. Each hidden unit acts as a **local receptive field** centered on a training instance (or $k$-Means prototype center) $\mathbf{x}_u$, measuring radial distance similarity—just like distance-weighted instance-based learning!
  2. Unlike pure lazy $k$-NN (which stores all $m$ points and computes distances at query time), a 2-stage RBF network **eagerly summarizes** the training data into $k \ll m$ prototype centers $\mathbf{x}_u$ (Stage 1: unsupervised clustering/selection) and fits linear output weights $w_u$ minimizing squared error (Stage 2: fast global linear optimization).
  3. Thus, RBF networks achieve **local instance-based approximation** with **fast eager inference** and smooth function interpolation.

##### 7. Lazy Learning vs. Eager Learning (`5305/3` Q6a, `5305/5` Q6b)
- **Lazy Learning ($k$-NN, Locally Weighted Regression, Case-Based Reasoning):** Stores training instances verbatim and delays building an approximation until a test query $\mathbf{x}_q$ is presented. Forms a *local approximation* specific to each query.
- **Eager Learning (Decision Trees, Naive Bayes, SVM, MLP, RBF Network):** Processes training data immediately to build a single *global target function* covering the entire instance space, discarding raw data afterward.

#### D. Types & Variations
- **ANNs:** Single-Layer Perceptron, Linear Unit (Adaline/Delta Rule), Multilayer Perceptron (MLP), RBF Network.
- **k-NN:** Uniform-weight $k$-NN, Distance-weighted $k$-NN, Locally Weighted Regression (LWR).

#### E. Architecture / Workflow (MLP & RBF Network)
```mermaid
flowchart LR
    subgraph MLP["Multilayer Perceptron (Global Activation)"]
        I1["x1"] --> H1["Hidden 1 (ReLU/Sigmoid)"]
        I2["x2"] --> H1
        I1 --> H2["Hidden 2 (ReLU/Sigmoid)"]
        I2 --> H2
        H1 --> O["Output (Linear / Sigmoid / Softmax)"]
        H2 --> O
    end
```

```
RBF Network Architecture:
  Input x ---> [ K_1(d(x_1, x)) ] --w_1--> \
           \-> [ K_2(d(x_2, x)) ] --w_2----> (+) ---> f_hat(x) = w_0 + sum w_u K_u
           \-> [ K_k(d(x_k, x)) ] --w_k--> /
```

#### F. Mathematical Formulation
- **Perceptron:** $w_i \leftarrow w_i + \eta(t - o)x_i$, where $o = \text{sgn}(\mathbf{w}^T\mathbf{x})$
- **Delta Rule (GD):** $w_i \leftarrow w_i + \eta \sum_d (t_d - o_d) x_{i,d}$, where $o_d = \mathbf{w}^T\mathbf{x}_d$
- **Backpropagation:** $\delta_k = o_k(1-o_k)(t_k - o_k)$, $\delta_h = o_h(1-o_h)\sum_k w_{kh}\delta_k$, $\Delta w_{ji} = \eta \delta_j x_{ji}$
- **k-NN (Continuous):** $\hat{f}(\mathbf{x}_q) = \frac{1}{k}\sum_{i=1}^k f(\mathbf{x}_i)$ (or weighted by $w_i = 1/d(\mathbf{x}_q, \mathbf{x}_i)^2$)
- **RBF:** $\hat{f}(\mathbf{x}) = w_0 + \sum_{u=1}^k w_u \exp\left(-\frac{\|\mathbf{x}-\mathbf{x}_u\|^2}{2\sigma_u^2}\right)$

#### G. Algorithms (Backpropagation & k-NN)
See §9 (Algorithm Reference) for complete line-by-line pseudocode and complexities of Perceptron, Backpropagation, and k-NN.

#### H. Diagrams (Voronoi Partition of 1-NN vs. Smooth MLP Boundary)
In 1-NN, the instance space is partitioned into convex Voronoi polygons around each training point; increasing $k$ smooths noisy boundaries and reduces variance at the cost of higher bias.

#### I. Python Implementation (MLP & k-NN Regression/Classification)
```python
from sklearn.datasets import load_diabetes
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import make_pipeline
from sklearn.neighbors import KNeighborsRegressor
from sklearn.neural_network import MLPRegressor
from sklearn.metrics import mean_squared_error

X, y = load_diabetes(return_X_y=True)
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# k-NN for continuous target (distance-weighted)
knn_reg = make_pipeline(StandardScaler(), KNeighborsRegressor(n_neighbors=5, weights="distance"))
knn_reg.fit(X_train, y_train)
print("k-NN Regression MSE:", mean_squared_error(y_test, knn_reg.predict(X_test)))

# MLP Regressor trained via Backpropagation
mlp_reg = make_pipeline(StandardScaler(), MLPRegressor(hidden_layer_sizes=(64, 32), max_iter=1000, random_state=42))
mlp_reg.fit(X_train, y_train)
print("MLP Regression MSE:", mean_squared_error(y_test, mlp_reg.predict(X_test)))
```

#### J. Advantages and Disadvantages
- **ANN / MLP:** *Pros:* Universal function approximator; learns complex hierarchical representations automatically; handles noisy high-dimensional inputs (images, audio). *Cons:* Computationally expensive to train; requires large datasets & feature scaling; prone to local minima and overfitting; low interpretability.
- **k-NN:** *Pros:* Zero training cost; adapts immediately to new training data; naturally captures arbitrarily complex local boundaries; works for both classification and continuous regression. *Cons:* Slow query time $O(m \cdot n)$; suffers severely from **Curse of Dimensionality** (irrelevant features distort Euclidean distance); requires feature scaling and high memory to store dataset.

#### K. Applications
- **ANN / MLP:** Handwritten digit recognition, speech recognition, autonomous driving steering, NLP.
- **k-NN / RBF:** Recommender systems (user/item similarity), medical diagnosis by patient history matching, anomaly detection, spatial interpolation.

#### L. Comparison Tables

##### Table 1: Perceptron vs. Delta Rule vs. GD vs. SGD (`5305/5` Q5b)
| Feature | Perceptron Rule | Delta Rule (Batch GD) | Stochastic GD (Incremental Delta) |
|---|---|---|---|
| **Output Unit** | Thresholded ($\pm 1$) | Unthresholded linear ($\mathbf{w}^T\mathbf{x}$) | Unthresholded linear ($\mathbf{w}^T\mathbf{x}$) |
| **Update Timing** | Per misclassified example | Once per epoch (sum over all $m$) | Per single training example |
| **Linearly Separable Data** | Converges in finite steps | Converges asymptotically to min MSE | Converges asymptotically (with decaying $\eta$) |
| **Non-Separable Data** | **Fails to converge** (oscillates) | Converges to **best least-squares fit** | Approaches best least-squares fit |

##### Table 2: Lazy Learning vs. Eager Learning (`5305/3` Q6a, `5305/5` Q6b)
| Dimension | Lazy Learning (e.g., $k$-NN) | Eager Learning (e.g., Decision Tree, MLP, SVM) |
|---|---|---|
| **Training Time** | Negligible ($O(1)$ — just stores data) | High (builds explicit model) |
| **Query / Prediction Time** | Slow ($O(mn)$ distance computations) | Very fast ($O(\text{depth})$ or $O(d)$) |
| **Target Approximation** | **Local** approximation per query $\mathbf{x}_q$ | Single **global** approximation over entire space |
| **Memory Usage** | High (must retain entire training dataset) | Low (only model parameters stored) |
| **Adding New Data** | Trivial (just insert record) | Requires retraining (or online update) |

#### M. Examination-Ready Conclusion
Artificial Neural Networks progress from simple threshold units capable of basic logic gates, through the Delta Rule and Gradient Descent, to deep MLPs trained via Backpropagation with non-linear activations. Complementing these eager global learners, instance-based methods like $k$-NN (for discrete and continuous targets) and RBF networks leverage local similarity to achieve flexible, zero-training-overhead approximation.

---

### Unit VI: Ensemble Learning, Dimensionality Reduction, and Unsupervised Learning

*(Covers: `6333/6` Q1d, Q5a, Q6a, Q6b; `6454/1` Q1e, Q6a, Q6b)*

#### A. Definition
- **Ensemble Learning (`6333/6` Q1d, `6454/1` Q6a):** A meta-learning technique that aggregates predictions from a collection of diverse base predictors (an *ensemble*)—often achieving superior accuracy and lower variance/bias than any individual model ("Wisdom of the Crowd").
- **Bagging (Bootstrap Aggregating) (`6333/6` Q1d, Q5a, `6454/1` Q6a):** An ensemble method that trains multiple instances of the same base algorithm on different random subsets of the training data sampled **with replacement** (*bootstrap* samples), aggregating predictions via majority vote (classification) or average (regression).
- **Pasting (`6333/6` Q1d):** An ensemble sampling method identical to Bagging except that training subsets are sampled **without replacement**.
- **Boosting (`6454/1` Q6a):** A sequential ensemble method that trains base learners one after another, where each subsequent learner focuses on correcting the errors/residuals made by its predecessors (e.g., AdaBoost, Gradient Boosting).
- **Dimensionality Reduction (`6454/1` Q1e, Q6b, `6333/6` Q6a):** The process of reducing the number of random variables/features under consideration while preserving as much relevant information or structure as possible.
- **k-Means Clustering (`6333/6` Q6b):** An iterative unsupervised partitioning algorithm that groups $m$ unlabeled instances into $k$ disjoint clusters by assigning each point to its nearest centroid and recomputing centroids as cluster means until convergence.
- **Hierarchical Clustering (`6333/6` Q6b):** An unsupervised clustering family that builds a nested tree of clusters (**dendrogram**), either bottom-up (**Agglomerative**) or top-down (**Divisive**).

#### B. Introduction
Unit VI unites three pillars of Track B (`6333/6` AI&ML & `6454/1` DS): **Ensemble Learning** (Bagging, Pasting, Boosting, and Scikit-learn house-price implementation), **Dimensionality Reduction** (Projection vs. Manifold learning, benefits & limitations), and **Unsupervised Clustering** ($k$-Means and Hierarchical clustering).

#### C. Detailed Explanation

##### 1. Bagging vs. Pasting (`6333/6` Q1d) & Bagging vs. Boosting (`6454/1` Q6a)
*(Supplementary textbook context: Aurélien Géron, Ch. 7)*
- **Bagging vs. Pasting:**
  - Both train predictors in **parallel** on random subsets of training data, then aggregate via statistical mode (classification) or mean (regression).
  - **Bagging** samples *with replacement* (`bootstrap=True`), leaving ~37% of instances unsampled per predictor (**Out-of-Bag [OOB] instances**), which provide a built-in validation evaluation without needing a separate validation split! Bootstrap introduces slightly more diversity among predictors (slightly higher bias per base learner, **lower ensemble variance**), so Bagging generally outperforms Pasting unless datasets are huge and CPU/memory favors non-overlapping chunks.
  - **Pasting** samples *without replacement* (`bootstrap=False`).
  - *Note:* **Random Forest** = Bagging applied specifically to Decision Trees with additional random feature subsampling at each split (`max_features`).
- **Bagging vs. Boosting:**
  - **Bagging** trains base models **independently in parallel** on bootstrap samples primarily to **reduce variance** (e.g., Bagged Decision Trees, Random Forest).
  - **Boosting** trains weak learners **sequentially** (each new learner depends on prior errors) primarily to **reduce bias** (and variance):
    - *AdaBoost:* Increases sample weights of misclassified training instances so the next weak learner (e.g., decision stump) focuses harder on difficult instances.
    - *Gradient Boosting (GBDT / XGBoost):* Fits each new tree to the **residual errors** ($y - \hat{y}$) made by the previous ensemble.

##### 2. House Price Prediction Using Scikit-Learn Bagging Model (`6333/6` Q5a)
A complete exam-ready pipeline for `BaggingRegressor` on house prices (e.g., California Housing):
1. **Data Preparation:** Load dataset; inspect missing values/outliers; separate features `X` and target `y` (`MedHouseVal`); split into train and test sets (`train_test_split`); apply `SimpleImputer` for missing numerical values and `StandardScaler` (via `Pipeline` / `ColumnTransformer`—note trees don't strictly need scaling, though preprocessing pipelines keep everything clean).
2. **Model Training:** Instantiate base estimator (`DecisionTreeRegressor(max_depth=10)`), wrap inside `BaggingRegressor(estimator=..., n_estimators=100, max_samples=0.8, bootstrap=True, oob_score=True, n_jobs=-1, random_state=42)`, and call `.fit(X_train, y_train)`.
3. **Evaluation:** Evaluate OOB score (`oob_score_`), predict on `X_test`, and compute **RMSE** ($\sqrt{\text{MSE}}$), **MAE**, and **$R^2$ score**, comparing against a single Decision Tree to show variance reduction.

##### 3. Dimensionality Reduction: Projection vs. Manifold Learning (`6333/6` Q6a)
*(Supplementary textbook context: Aurélien Géron, Ch. 8)*
High-dimensional data suffers from the **Curse of Dimensionality**: points become sparse, average pairwise distances grow large, overfitting becomes easy, and training slows down. Two major approaches exist:
1. **Projection Methods:** Assume training instances lie close to a **linear lower-dimensional subspace** of the high-dimensional space, and project every point orthogonally onto that subspace.
   - *Key Algorithm:* **Principal Component Analysis (PCA)** — identifies orthogonal axes (Principal Components) capturing maximum variance via SVD, then projects data onto the top $d$ components: $\mathbf{X}_{d\text{-proj}} = \mathbf{X}\mathbf{W}_d$.
   - *Best for:* Flat/linearly correlated subspaces. *Fails on:* Twisted non-linear manifolds like the **Swiss Roll** (where orthogonal projection squashes overlapping layers together!).
2. **Manifold Learning:** Assumes high-dimensional data lies along a smooth curved **$d$-dimensional manifold** embedded in $n$-dimensional space ($d \ll n$ — the *Manifold Hypothesis*), and "unrolls" the manifold by preserving local neighborhoods or geodesic distances rather than straight-line Euclidean projection.
   - *Key Algorithms:* **t-SNE**, **Isomap** (preserves geodesic shortest-path distances), **Locally Linear Embedding (LLE)** (preserves local linear neighbor weights), **UMAP**.
   - *Best for:* Non-linear curved structures (Swiss Roll, image/text visualization). *Drawbacks:* Computationally heavier; often lacks an easy out-of-sample transform for new test points (e.g., t-SNE).

##### 4. Applications, Benefits, and Limitations of Dimensionality Reduction (`6454/1` Q1e, Q6b)
- **Applications (`6454/1` Q1e):** Data visualization in 2D/3D (PCA/t-SNE), image compression, noise filtering, speeding up supervised ML pipelines (e.g., MNIST 784 pixels $\rightarrow$ 154 PCs preserving 95% variance), and privacy-preserving/compact feature sharing (`6454/1` Q6b).
- **Benefits (`6454/1` Q6b):**
  1. Reduces storage space, RAM usage, and network bandwidth (important when sharing large datasets!).
  2. Speeds up training and inference significantly.
  3. Removes redundant/collinear features and noise, mitigating overfitting.
  4. Enables 2D/3D visualization of complex datasets.
  5. Can mask raw personal features when sharing transformed embeddings/components.
- **Limitations (`6454/1` Q6b):**
  1. **Information Loss:** Dropping components discards some variance/signal, which can slightly degrade downstream predictive accuracy.
  2. **Loss of Interpretability:** Transformed principal components (linear combinations of raw columns) lack intuitive physical meaning (harder to explain in healthcare/finance/shared reports).
  3. **Computational Cost:** Computing SVD/eigenvalues or t-SNE/Isomap on massive datasets can be expensive.
  4. **Linearity / Manifold Assumptions:** PCA misses non-linear relationships; manifold methods can distort global distances or fail to generalize cleanly to unseen shared data without storing the fitted transformer.

##### 5. k-Means Clustering (`6333/6` Q6b)
*(Supplementary textbook context: Aurélien Géron, Ch. 9)*
- **Objective:** Partition $m$ points into $k$ clusters minimizing **Inertia** (Within-Cluster Sum of Squares, WCSS):
  $$J = \sum_{j=1}^{k} \sum_{\mathbf{x}^{(i)} \in C_j} \|\mathbf{x}^{(i)} - \boldsymbol{\mu}_j\|^2$$
- **Working Steps:**
  1. Initialize $k$ centroids $\boldsymbol{\mu}_1, \dots, \boldsymbol{\mu}_k$ randomly (or smartly using **k-Means++**).
  2. **Assignment Step:** Assign each data point $\mathbf{x}^{(i)}$ to the cluster $C_j$ whose centroid $\boldsymbol{\mu}_j$ has minimum Euclidean distance $\|\mathbf{x}^{(i)} - \boldsymbol{\mu}_j\|$.
  3. **Update Step:** Recompute each centroid as the arithmetic mean of all points currently assigned to its cluster:
     $$\boldsymbol{\mu}_j = \frac{1}{|C_j|} \sum_{\mathbf{x}^{(i)} \in C_j} \mathbf{x}^{(i)}$$
  4. Repeat Steps 2–3 until centroids no longer move (or movement $<\epsilon$).
- **Choosing $k$:** Elbow method (plot Inertia vs. $k$) or **Silhouette Score** ($s = \frac{b - a}{\max(a, b)} \in [-1, +1]$).

##### 6. Agglomerative vs. Divisive Hierarchical Clustering (`6333/6` Q6b)
- **Agglomerative Clustering (Bottom-Up):** Starts with $m$ singleton clusters (every point is its own cluster), repeatedly merges the two closest clusters using a **linkage criterion** (*Single linkage* [min distance], *Complete linkage* [max distance], *Average linkage*, or *Ward's method* [min variance increase]) until 1 global cluster remains. Complexity typically $O(m^2 \log m)$ or $O(m^3)$.
- **Divisive Clustering (Top-Down — e.g., DIANA):** Starts with 1 giant cluster containing all $m$ points and recursively splits the most heterogeneous cluster into smaller sub-clusters until each point is a singleton (or $k$ clusters remain). More computationally demanding ($O(2^m)$ if exhaustive) unless heuristic splitting (like bisecting $k$-means) is used.

#### D. Types & Variations
- **Ensembles:** Voting/Stacking, Bagging/Pasting, Random Forests, AdaBoost, Gradient Boosting.
- **Dimensionality Reduction:** Linear Projection (PCA, LDA, Random Projection) vs. Non-linear Manifold Learning (LLE, Isomap, t-SNE).
- **Clustering:** Centroid-based ($k$-Means), Hierarchical (Agglomerative, Divisive), Density-based (DBSCAN — supplementary).

#### E. Architecture / Workflow (Bagging vs. Boosting)
```mermaid
flowchart LR
    subgraph Bagging["Bagging (Parallel Variance Reduction)"]
        D1["Full Data"] --> B1["Bootstrap 1"] --> M1["Model 1"]
        D1 --> B2["Bootstrap 2"] --> M2["Model 2"]
        M1 --> AGG["Average / Majority Vote"]
        M2 --> AGG
    end
```
```mermaid
flowchart LR
    subgraph Boosting["Boosting (Sequential Bias Reduction)"]
        S1["Data (Equal Weights)"] --> L1["Weak Learner 1"] --> W["Update Weights / Residuals"] --> L2["Weak Learner 2"] --> F["Weighted Sum"]
    end
```

#### F. Mathematical Formulation
- **Bagging Regression Prediction:** $\hat{f}_{\text{bag}}(\mathbf{x}) = \frac{1}{B}\sum_{b=1}^{B} \hat{f}_b(\mathbf{x})$
- **PCA Objective:** Find unit vector $\mathbf{w}_1$ maximizing projected variance $\mathbf{w}_1^T \mathbf{\Sigma} \mathbf{w}_1$ (eigenvectors of covariance matrix $\mathbf{\Sigma} = \frac{1}{m}\mathbf{X}^T\mathbf{X}$).
- **k-Means Inertia & Centroid Update:** $J = \sum_{j=1}^k \sum_{\mathbf{x}\in C_j}\|\mathbf{x}-\boldsymbol{\mu}_j\|^2$, $\boldsymbol{\mu}_j = \frac{1}{|C_j|}\sum_{\mathbf{x}\in C_j}\mathbf{x}$.

#### G. Algorithms (k-Means & PCA)
See §9 for full pseudocode and complexities.

#### H. Diagrams (Projection vs. Swiss Roll Manifold & Dendrogram)
```
Agglomerative (Bottom-Up)  ^            Divisive (Top-Down)  |
    [A, B, C, D]           |                [A, B, C, D]     |
      /      \             |                  /      \       v
   [A, B]   [C, D]         |               [A, B]   [C, D]
   /   \     /   \         |               /   \     /   \
 [A]  [B]  [C]   [D]       |             [A]  [B]  [C]   [D]
```

#### I. Python Implementation (Bagging Regressor for House Prices — `6333/6` Q5a)
```python
import numpy as np
from sklearn.datasets import fetch_california_housing
from sklearn.model_selection import train_test_split
from sklearn.impute import SimpleImputer
from sklearn.pipeline import make_pipeline
from sklearn.tree import DecisionTreeRegressor
from sklearn.ensemble import BaggingRegressor
from sklearn.metrics import mean_squared_error, r2_score

# 1. Load & split house price dataset
data = fetch_california_housing()
X_train, X_test, y_train, y_test = train_test_split(
    data.data, data.target, test_size=0.2, random_state=42
)

# 2. Data preparation + Bagging Regressor pipeline
bag_reg = make_pipeline(
    SimpleImputer(strategy="median"),
    BaggingRegressor(
        estimator=DecisionTreeRegressor(random_state=42),
        n_estimators=100,
        max_samples=0.8,
        bootstrap=True,
        oob_score=True,
        n_jobs=-1,
        random_state=42,
    ),
)

# 3. Train & evaluate
bag_reg.fit(X_train, y_train)
y_pred = bag_reg.predict(X_test)
rmse = np.sqrt(mean_squared_error(y_test, y_pred))
print("OOB R2 Score:", round(bag_reg.named_steps["baggingregressor"].oob_score_, 4))
print("Test RMSE:", round(rmse, 4), "| Test R2:", round(r2_score(y_test, y_pred), 4))
```

#### J. Advantages and Disadvantages
- **Ensembles:** *Pros:* High accuracy, strong variance reduction (Bagging) or bias reduction (Boosting). *Cons:* Higher training/inference time, reduced interpretability.
- **k-Means:** *Pros:* Fast ($O(m \cdot k \cdot I)$), simple, scales well. *Cons:* Must specify $k$ upfront; sensitive to initialization, outliers, and non-spherical/varying-density clusters.
- **Hierarchical Clustering:** *Pros:* No need to pre-specify $k$; produces visual dendrogram. *Cons:* High memory/time complexity ($O(m^2)$–$O(m^3)$); greedy merges/splits cannot be undone.

#### K. Applications
House price prediction (Bagging/Boosting), customer segmentation ($k$-Means), gene taxonomy/document hierarchy (Agglomerative clustering), high-dimensional data compression & visualization (PCA/t-SNE).

#### L. Comparison Tables

##### Table 1: Bagging vs. Boosting (`6454/1` Q6a)
| Criterion | Bagging (Bootstrap Aggregating) | Boosting (AdaBoost / Gradient Boosting) |
|---|---|---|
| **Training Order** | **Parallel** (independent learners) | **Sequential** (each fixes prior errors) |
| **Sampling / Weighting** | Random bootstrap with replacement (equal sample importance) | Emphasizes misclassified instances or residuals |
| **Primary Error Reduced** | **Variance** (prevents overfitting) | **Bias** (turns weak learners into strong ones) |
| **Aggregation** | Simple average / unweighted majority vote | Weighted sum based on learner accuracy/learning rate |
| **Sensitivity to Noise/Outliers** | Robust | Can overfit noisy outliers |
| **Examples** | Bagged Trees, Random Forest | AdaBoost, Gradient Boosting, XGBoost |

##### Table 2: Projection Methods vs. Manifold Learning (`6333/6` Q6a)
| Criterion | Projection Methods (e.g., PCA) | Manifold Learning (e.g., LLE, Isomap, t-SNE) |
|---|---|---|
| **Geometric Assumption** | Data lies near a **flat linear subspace** | Data lies on a **curved non-linear manifold** |
| **Transformation** | Orthogonal linear projection ($\mathbf{XW}_d$) | Unrolls/preserves local neighborhoods or geodesic distances |
| **Swiss Roll Behavior** | Squashes/overlaps layers together | Unrolls cleanly into a flat 2D sheet |
| **Out-of-Sample Transform** | Easy (matrix multiplication on new points) | Often difficult (t-SNE has no `.transform()`) |

##### Table 3: Agglomerative vs. Divisive Hierarchical Clustering (`6333/6` Q6b)
| Criterion | Agglomerative Clustering | Divisive Clustering |
|---|---|---|
| **Direction** | **Bottom-Up** (merge from $m$ singletons to 1) | **Top-Down** (split from 1 cluster to $m$ singletons) |
| **Complexity** | Polynomial ($O(m^2\log m)$ to $O(m^3)$) | Exponential ($O(2^m)$ exact) without heuristics |
| **Practical Usage** | Most common (`AgglomerativeClustering`) | Less common (e.g., DIANA, Bisecting $k$-Means) |

#### M. Examination-Ready Conclusion
Ensemble methods (Bagging, Pasting, and Boosting) consistently elevate predictive performance by trading off bias and variance systematically. For unlabeled or high-dimensional data, Dimensionality Reduction (via linear Projection or non-linear Manifold learning) mitigates the curse of dimensionality, while $k$-Means and Hierarchical Clustering uncover meaningful latent groupings.

---
## 8. Important Definitions Quick Reference

| Term | Concise Exam-Ready Definition (2-Mark Ready) |
|---|---|
| **Machine Learning** | Field of study where a computer program learns from experience $E$ with respect to task $T$ and performance measure $P$, such that performance at $T$ measured by $P$ improves with $E$. |
| **Target Function ($V$)** | The true underlying function mapping inputs/states to outputs that a learning system aims to approximate (e.g., board evaluation function $V(b)$). |
| **Hypothesis Space ($H$)** | The complete set of all candidate hypotheses (e.g., all decision trees or linear models) from which a learning algorithm searches to fit the training data. |
| **Inductive Bias** | The set of explicit or implicit assumptions a learner makes to generalize beyond observed training examples to classify unseen instances. |
| **Batch Learning** | Offline learning where the model is trained once on the entire dataset and deployed statically without incremental updates. |
| **Online Learning** | Incremental learning where the model updates continuously as sequential data instances or mini-batches arrive. |
| **Instance-Based Learning** | Learning paradigm that stores training instances in memory and generalizes to new queries using a local similarity/distance metric (e.g., $k$-NN). |
| **Model-Based Learning** | Learning paradigm that fits an explicit parameterized model to training data via optimization and uses that model for prediction (e.g., Linear Regression, SVM). |
| **Overfitting** | Phenomenon where a model fits training noise and random fluctuations too closely, yielding near-zero training error but poor generalization on unseen test data. |
| **Underfitting** | Phenomenon where a model is too simple to capture the underlying structure of the data, causing high error on both training and test sets. |
| **Binary Classifier** | A supervised classifier that distinguishes between exactly two mutually exclusive classes (e.g., Positive vs. Negative). |
| **Multiclass Classification** | Classification task assigning exactly one label per instance from $K > 2$ mutually exclusive classes. |
| **Multilabel Classification** | Classification task predicting multiple non-exclusive binary class tags simultaneously for a single instance. |
| **Decision Boundary** | The hyperplane or surface in feature space separating regions assigned to different class predictions. |
| **Entropy** | Information-theoretic measure of impurity/uncertainty in dataset $S$: $E(S) = -\sum_{i=1}^c p_i \log_2 p_i$. |
| **Information Gain** | Expected reduction in entropy resulting from splitting dataset $S$ on attribute $A$: $\text{Gain}(S,A) = E(S) - \sum_v \frac{|S_v|}{|S|} E(S_v)$. |
| **Gini Impurity** | Impurity measure used in CART measuring probability of misclassifying a randomly chosen element: $G = 1 - \sum_k p_k^2$. |
| **Minimum Description Length (MDL)** | Model selection principle choosing the hypothesis $h$ minimizing $L_{C_1}(h) + L_{C_2}(D\|h)$ (model complexity bits + error encoding bits). |
| **Bayes' Theorem** | Probabilistic identity updating prior $P(h)$ to posterior $P(h\|D) = \frac{P(D\|h)P(h)}{P(D)}$. |
| **Bayesian Belief Network (BBN)** | A Directed Acyclic Graph (DAG) representing joint probability distributions compactly via conditional independence assumptions and CPTs. |
| **EM Algorithm** | Iterative maximum-likelihood procedure for latent-variable models alternating between **E-step** (expectation over hidden variables) and **M-step** (parameter maximization). |
| **Support Vector Machine (SVM)** | Maximum-margin supervised classifier that finds the optimal separating hyperplane using boundary support vectors and kernel functions. |
| **Kernel (in SVM)** | A function $K(\mathbf{a},\mathbf{b}) = \phi(\mathbf{a})^T\phi(\mathbf{b})$ computing dot products in high-dimensional space without explicitly transforming vectors. |
| **Residual** | The error difference between an observed target value $y^{(i)}$ (or $f(x)$) and the predicted value $\hat{y}^{(i)}$ (or $\hat{f}(x)$): $e^{(i)} = y^{(i)} - \hat{y}^{(i)}$. |
| **Radial Basis Function (RBF)** | A real-valued kernel function whose output depends solely on radial distance from a center $\mathbf{x}_u$, typically Gaussian $\exp(-\gamma\|\mathbf{x}-\mathbf{x}_u\|^2)$. |
| **Lazy Learning** | Learning approach that defers generalization until a query arrives (e.g., $k$-NN), forming local approximations. |
| **Eager Learning** | Learning approach that builds a global model during training before receiving test queries (e.g., Decision Trees, MLP, SVM). |
| **Bagging** | Bootstrap Aggregating: parallel ensemble training base learners on bootstrap subsets sampled **with replacement**. |
| **Pasting** | Parallel ensemble training base learners on random subsets sampled **without replacement**. |
| **Boosting** | Sequential ensemble method where each new learner focuses on correcting mistakes/residuals of previous learners. |
| **Dimensionality Reduction** | Reducing the number of input features while retaining essential variance or geometric structure (e.g., PCA, LLE). |

---

## 9. Algorithm Explanations Reference

### 9.1 ID3 (Decision Tree Learning — `5305/3` Q3a, `6454/1` Q3b)
- **Objective:** Build a multi-way classification tree minimizing tree depth via Information Gain.
- **Type:** Supervised, Eager, Non-parametric Classification.
- **Input:** Training examples $S$, Target attribute, Feature set $A$.
- **Output:** Decision Tree root node.
- **Steps:**
  1. If all examples in $S$ share one class, return a leaf with that class.
  2. If $A$ is empty, return a leaf with the majority class in $S$.
  3. Compute $\text{Entropy}(S)$ and $\text{Gain}(S, A_j)$ for every $A_j \in A$.
  4. Select $A^* = \arg\max_{A_j} \text{Gain}(S, A_j)$ as the decision node.
  5. Partition $S$ into $S_v$ for each value $v$ of $A^*$ and recurse with $A \setminus \{A^*\}$ (if $S_v = \emptyset$, attach leaf with majority class of $S$).
- **Complexity:** $O(m \cdot n \cdot \text{depth})$; prediction $O(\text{depth})$.

### 9.2 CART (Classification & Regression Trees — `6333/6` Q5b)
- **Objective:** Grow a strictly binary tree by minimizing weighted Gini Impurity (classification) or weighted MSE (regression).
- **Steps:**
  1. Evaluate every feature $k$ and threshold $t_k$ partitioning $S$ into $S_{\text{left}} (x_k \le t_k)$ and $S_{\text{right}} (x_k > t_k)$.
  2. Pick $(k^*, t_{k^*})$ minimizing $J(k, t_k) = \frac{m_L}{m}G_L + \frac{m_R}{m}G_R$ (or MSE).
  3. Split and recurse until stopping criterion (`max_depth`, `min_samples_split`, or pure node).
- **Complexity:** Training $O(n \cdot m \log_2 m)$; inference $O(\log_2 m)$.

### 9.3 Linear Regression with Batch & Stochastic Gradient Descent (`5305/3` Q3b, `5305/5` Q5b, `6454/1` Q4a)
- **Objective:** Minimize $J(\boldsymbol{\theta}) = \frac{1}{2m}\sum_{i=1}^m (\boldsymbol{\theta}^T\mathbf{x}^{(i)} - y^{(i)})^2$.
- **Pseudocode (Batch GD vs. SGD):**
  ```text
  # Batch GD:
  Repeat until convergence:
      theta := theta - (eta / m) * X^T * (X * theta - y)
  # Stochastic GD:
  For epoch = 1 to E:
      Shuffle training set
      For each (x^(i), y^(i)):
          theta := theta - eta * (theta^T * x^(i) - y^(i)) * x^(i)
  ```
- **Complexity:** Batch GD $O(T \cdot m \cdot n)$; SGD $O(E \cdot m \cdot n)$ with instant updates per sample.

### 9.4 Perceptron & Delta Rule (`5305/5` Q5b)
- **Perceptron:** Computes $o = \text{sgn}(\mathbf{w}^T\mathbf{x}) \in \{-1, +1\}$; updates $\mathbf{w} \leftarrow \mathbf{w} + \eta(t - o)\mathbf{x}$. Converges only for linearly separable data.
- **Delta Rule:** Uses unthresholded linear unit $o = \mathbf{w}^T\mathbf{x}$; updates $\mathbf{w} \leftarrow \mathbf{w} + \eta \sum_d (t_d - o_d)\mathbf{x}_d$. Converges to least-squares fit even on non-separable data.

### 9.5 Backpropagation Algorithm (`5305/3` Q5b, `6454/1` Q5b)
- **Objective:** Train feedforward MLP weights by minimizing squared/cross-entropy error via chain rule.
- **Pseudocode:**
  ```text
  Initialize all weights w_ji to small random values
  For each epoch until stopping condition:
    For each training pair (x, t):
      1. Forward pass: compute net_j = sum_i w_ji * x_ji, o_j = sigma(net_j) for all units
      2. Output error: for each output unit k, delta_k = o_k * (1 - o_k) * (t_k - o_k)
      3. Hidden error: for each hidden unit h (layer by layer backward),
         delta_h = o_h * (1 - o_h) * sum_k (w_kh * delta_k)
      4. Update weights: w_ji = w_ji + eta * delta_j * x_ji
  ```
- **Complexity:** $O(E \cdot m \cdot W)$ where $W$ is total weights in the network.

### 9.6 Naive Bayes Classifier (`5305/3` Q5a, `5305/5` Q5a)
- **Objective:** Predict class $v_{\text{NB}} = \arg\max_{v_j \in V} P(v_j)\prod_{i=1}^n P(a_i \mid v_j)$.
- **Steps:** Estimate class priors $\hat{P}(v_j)$ and conditional likelihoods $\hat{P}(a_i|v_j)$ with Laplace smoothing during training; multiply log-probabilities at inference to prevent numerical underflow.

### 9.7 Expectation-Maximization (EM) (`5305/5` Q1d)
- **Objective:** Find maximum-likelihood parameters $\theta$ when latent variables $Z$ exist.
- **Steps:** Initialize $\theta^{(0)}$; repeat **E-step** ($Q(\theta'|\theta^{(t)}) = E_{Z|X,\theta^{(t)}}[\ln P(X,Z|\theta')]$) and **M-step** ($\theta^{(t+1)} = \arg\max_{\theta'} Q(\theta'|\theta^{(t)})$) until $|\mathcal{L}^{(t+1)} - \mathcal{L}^{(t)}| < \epsilon$.

### 9.8 Support Vector Machine (SVM) & Kernel Trick (`6333/6` Q4a, Q4b, `6454/1` Q5a)
- **Objective:** Find maximum-margin hyperplane solving convex Quadratic Programming over dual multipliers $\alpha^{(i)} \ge 0$, substituting dot products $(\mathbf{x}^{(i)})^T\mathbf{x}^{(j)}$ with $K(\mathbf{x}^{(i)},\mathbf{x}^{(j)})$.
- **Prediction:** $\hat{y}(\mathbf{x}) = \text{sgn}\left(\sum_{i \in SV} \alpha^{(i)} t^{(i)} K(\mathbf{x}^{(i)}, \mathbf{x}) + b\right)$.

### 9.9 k-Nearest Neighbor (Discrete & Continuous — `5305/3` Q1e, `5305/5` Q6a, `6454/1` Q3a)
- **Training:** Store all $(x_i, f(x_i))$.
- **Query $\mathbf{x}_q$:** Compute distances $d(\mathbf{x}_q, \mathbf{x}_i)$, pick $k$ smallest, return majority label (discrete) or mean $\frac{1}{k}\sum_{i=1}^k f(\mathbf{x}_i)$ (continuous).
- **Complexity:** Training $O(1)$; Query $O(m \cdot n)$.

### 9.10 Radial Basis Function (RBF) Network (`5305/3` Q6b)
- **Two-Stage Algorithm:** (1) Choose $k$ prototypes $\mathbf{x}_u$ (e.g., via $k$-Means or subset of instances) and widths $\sigma_u$; (2) Compute hidden activations $\phi_u(\mathbf{x}) = \exp(-d^2(\mathbf{x}_u,\mathbf{x})/(2\sigma_u^2))$ and fit linear weights $w_u$ via linear least squares.

### 9.11 Bagging & Boosting (`6333/6` Q1d, Q5a, `6454/1` Q6a)
- **Bagging:** Draw $B$ bootstrap samples (with replacement), train base learner $h_b$ independently on each, aggregate via majority vote / mean.
- **Boosting (AdaBoost):** Initialize sample weights $w_i = 1/m$; sequentially train weak learner $h_t$, compute weighted error $r_t$, learner weight $\alpha_t = \eta \ln\frac{1-r_t}{r_t}$, boost misclassified sample weights, and combine $\arg\max_k \sum_t \alpha_t \mathbb{I}(h_t(\mathbf{x})=k)$.

### 9.12 Principal Component Analysis (PCA — `6333/6` Q6a)
- **Steps:** (1) Center data $\mathbf{X}_c = \mathbf{X} - \bar{\mathbf{X}}$; (2) Compute covariance matrix or SVD $\mathbf{X}_c = \mathbf{U}\mathbf{\Sigma}\mathbf{V}^T$; (3) Keep first $d$ principal axes $\mathbf{W}_d = \mathbf{V}_{:, 1:d}$; (4) Project $\mathbf{Z} = \mathbf{X}_c \mathbf{W}_d$.

### 9.13 k-Means & Hierarchical Clustering (`6333/6` Q6b)
- **k-Means:** Initialize $k$ centroids $\rightarrow$ assign each point to nearest centroid $\rightarrow$ update each centroid to mean of its cluster $\rightarrow$ repeat until convergence. Complexity $O(I \cdot m \cdot k \cdot n)$.
- **Agglomerative Hierarchical:** Start with $m$ singletons $\rightarrow$ compute pairwise distance matrix $\rightarrow$ merge closest pair (Ward/Single/Complete/Average) $\rightarrow$ repeat until 1 root cluster.

---
## 10. Numerical Problems with Complete Solutions

### Problem 1: Linear Regression & Batch Gradient Descent Step (`5305/3` Q3b, `6454/1` Q4a)
**Problem:** Given training data $(x, y) \in \{(1, 3), (2, 5), (3, 7), (4, 9)\}$, initialize $\theta_0 = 0, \theta_1 = 0$ and learning rate $\alpha = 0.1$. Using cost function $J(\theta_0, \theta_1) = \frac{1}{2m}\sum_{i=1}^m (h_\theta(x^{(i)}) - y^{(i)})^2$, compute the initial cost and perform **one iteration** of Batch Gradient Descent.

**Formulae:**
$$h_\theta(x) = \theta_0 + \theta_1 x, \quad \frac{\partial J}{\partial \theta_0} = \frac{1}{m}\sum_{i=1}^m (h_\theta(x^{(i)}) - y^{(i)}), \quad \frac{\partial J}{\partial \theta_1} = \frac{1}{m}\sum_{i=1}^m (h_\theta(x^{(i)}) - y^{(i)})x^{(i)}$$
$$\theta_j := \theta_j - \alpha \frac{\partial J}{\partial \theta_j}$$

**Step-by-Step Solution:**
1. Here $m = 4$. Initially $\theta_0 = 0, \theta_1 = 0$, so $h_\theta(x^{(i)}) = 0$ for all $i$:
   - Errors $(h_\theta(x^{(i)}) - y^{(i)})$: $-3, -5, -7, -9$.
2. **Initial Cost:**
   $$J(0, 0) = \frac{1}{2(4)} \left[(-3)^2 + (-5)^2 + (-7)^2 + (-9)^2\right] = \frac{9 + 25 + 49 + 81}{8} = \frac{164}{8} = 20.5$$
3. **Gradients:**
   $$\frac{\partial J}{\partial \theta_0} = \frac{(-3) + (-5) + (-7) + (-9)}{4} = \frac{-24}{4} = -6.0$$
   $$\frac{\partial J}{\partial \theta_1} = \frac{(-3)(1) + (-5)(2) + (-7)(3) + (-9)(4)}{4} = \frac{-3 - 10 - 21 - 36}{4} = \frac{-70}{4} = -17.5$$
4. **Simultaneous Parameter Updates ($\alpha = 0.1$):**
   $$\theta_0^{\text{new}} = 0 - 0.1(-6.0) = 0.6$$
   $$\theta_1^{\text{new}} = 0 - 0.1(-17.5) = 1.75$$
5. **Verify New Cost:** Predictions $\hat{y} = 0.6 + 1.75x \Rightarrow (2.35, 4.10, 5.85, 7.60)$; squared errors $(0.4225 + 0.81 + 1.3225 + 1.96) = 4.515 \Rightarrow J = 4.515/8 = 0.5644$ (sharply reduced from $20.5$!).

**Common Exam Mistake:** Updating $\theta_0$ first and plugging $\theta_0^{\text{new}}$ into the gradient for $\theta_1$ instead of performing a **simultaneous** update.

---

### Problem 2: Entropy and Information Gain in ID3 (`5305/3` Q3a, `5305/5` Q1b–1c, `6454/1` Q1c, Q3b)
**Problem:** Using the classic *PlayTennis* dataset of $14$ days ($9$ `Yes`, $5$ `No`), determine which attribute (`Outlook`, `Humidity`, or `Wind`) ID3 selects as the **root node** given:
- `Outlook`: `Sunny` ($2+, 3-$), `Overcast` ($4+, 0-$), `Rain` ($3+, 2-$)
- `Humidity`: `High` ($3+, 4-$), `Normal` ($6+, 1-$)
- `Wind`: `Weak` ($6+, 2-$), `Strong` ($3+, 3-$)

**Step-by-Step Solution:**
1. **Parent Entropy $E(S)$:**
   $$E([9+, 5-]) = -\frac{9}{14}\log_2\left(\frac{9}{14}\right) - \frac{5}{14}\log_2\left(\frac{5}{14}\right) = -(0.6429)(-0.6374) - (0.3571)(-1.4854) = 0.9403\text{ bits}$$
2. **Gain(S, Outlook):**
   - $E(\text{Sunny}) = E([2+,3-]) = -\frac{2}{5}\log_2\frac{2}{5} - \frac{3}{5}\log_2\frac{3}{5} = 0.9710$
   - $E(\text{Overcast}) = E([4+,0-]) = 0$ (pure node!)
   - $E(\text{Rain}) = E([3+,2-]) = 0.9710$
   $$\text{Gain}(S, \text{Outlook}) = 0.9403 - \left[\frac{5}{14}(0.9710) + \frac{4}{14}(0) + \frac{5}{14}(0.9710)\right] = 0.9403 - 0.6936 = \mathbf{0.2467}$$
3. **Gain(S, Humidity):**
   - $E(\text{High}) = E([3+,4-]) = 0.9852$, $E(\text{Normal}) = E([6+,1-]) = 0.5917$
   $$\text{Gain}(S, \text{Humidity}) = 0.9403 - \left[\frac{7}{14}(0.9852) + \frac{7}{14}(0.5917)\right] = 0.9403 - 0.7885 = \mathbf{0.1518}$$
4. **Gain(S, Wind):**
   - $E(\text{Weak}) = E([6+,2-]) = 0.8113$, $E(\text{Strong}) = E([3+,3-]) = 1.0000$
   $$\text{Gain}(S, \text{Wind}) = 0.9403 - \left[\frac{8}{14}(0.8113) + \frac{6}{14}(1.0)\right] = 0.9403 - 0.8922 = \mathbf{0.0481}$$
5. **Decision:** Since $\text{Gain}(S, \text{Outlook}) = 0.2467$ is highest, **`Outlook`** is chosen as the root node.

**Common Exam Mistake:** Using natural log $\ln$ instead of $\log_2$, or forgetting to weight each child's entropy by $\frac{|S_v|}{|S|}$.

---

### Problem 3: CART Gini Impurity Split Cost (`6333/6` Q5b)
**Problem:** A node contains $10$ samples ($6$ Positive, $4$ Negative). A candidate binary split $x_k \le t_k$ sends $5$ samples to the left child ($4$ Positive, $1$ Negative) and $5$ samples to the right child ($2$ Positive, $3$ Negative). Compute the parent Gini impurity and the CART split cost $J(k, t_k)$.

**Solution:**
1. **Parent Gini:** $G_{\text{parent}} = 1 - (0.6^2 + 0.4^2) = 1 - (0.36 + 0.16) = \mathbf{0.48}$
2. **Left Child Gini:** $G_{\text{left}} = 1 - \left((4/5)^2 + (1/5)^2\right) = 1 - (0.64 + 0.04) = \mathbf{0.32}$
3. **Right Child Gini:** $G_{\text{right}} = 1 - \left((2/5)^2 + (3/5)^2\right) = 1 - (0.16 + 0.36) = \mathbf{0.48}$
4. **CART Weighted Cost:**
   $$J(k, t_k) = \frac{5}{10}(0.32) + \frac{5}{10}(0.48) = 0.16 + 0.24 = \mathbf{0.40}$$
   *(Since $0.40 < 0.48$, the split reduces Gini impurity by $0.08$.)*

---

### Problem 4: Bayes' Theorem (Medical Diagnosis — `5305/3` Q4b)
**Problem:** A rare disease affects $0.8\%$ of the population ($P(C) = 0.008$). A diagnostic test gives a positive result for $98\%$ of diseased patients ($P(+|C) = 0.98$) and gives a false positive for $3\%$ of healthy individuals ($P(+|\neg C) = 0.03$). If a patient tests positive, what is the probability they actually have the disease?

**Solution:**
1. **Total Probability of Testing Positive $P(+)$:**
   $$P(+) = P(+|C)P(C) + P(+|\neg C)P(\neg C) = (0.98)(0.008) + (0.03)(0.992) = 0.00784 + 0.02976 = 0.0376$$
2. **Posterior Probability $P(C|+)$:**
   $$P(C|+) = \frac{P(+|C)P(C)}{P(+)} = \frac{0.00784}{0.0376} = \mathbf{0.2085} \text{ (or } 20.85\%\text{)}$$
**Common Exam Mistake:** Assuming $P(C|+) \approx 98\%$ while ignoring the low base rate $P(C) = 0.008$ (base-rate fallacy).

---

### Problem 5: Naive Bayes Classifier Prediction (`5305/3` Q5a, `5305/5` Q5a)
**Problem:** Using *PlayTennis* conditional counts from $14$ training days ($9$ `Yes`, $5$ `No`):
- `Outlook=Sunny`: $2/9$ (`Yes`), $3/5$ (`No`)
- `Temp=Cool`: $3/9$ (`Yes`), $1/5$ (`No`)
- `Humidity=High`: $3/9$ (`Yes`), $4/5$ (`No`)
- `Wind=Strong`: $3/9$ (`Yes`), $3/5$ (`No`)
Classify the unseen instance $\mathbf{x} = \langle \text{Outlook}=\text{Sunny}, \text{Temp}=\text{Cool}, \text{Humidity}=\text{High}, \text{Wind}=\text{Strong}\rangle$.

**Solution:**
1. **Score for `Yes`:**
   $$v(\text{Yes}) = P(\text{Yes})\prod P(a_i|\text{Yes}) = \frac{9}{14} \times \frac{2}{9} \times \frac{3}{9} \times \frac{3}{9} \times \frac{3}{9} = 0.6429 \times 0.2222 \times 0.3333 \times 0.3333 \times 0.3333 = \mathbf{0.005291}$$
2. **Score for `No`:**
   $$v(\text{No}) = P(\text{No})\prod P(a_i|\text{No}) = \frac{5}{14} \times \frac{3}{5} \times \frac{1}{5} \times \frac{4}{5} \times \frac{3}{5} = 0.3571 \times 0.6 \times 0.2 \times 0.8 \times 0.6 = \mathbf{0.020571}$$
3. **Classification & Normalized Probability:** Since $0.020571 > 0.005291$, predict **`No`**, with posterior probability:
   $$P(\text{No}|\mathbf{x}) = \frac{0.020571}{0.005291 + 0.020571} = \mathbf{0.7954} \text{ (}79.54\%\text{)}$$

---

### Problem 6: Confusion Matrix, Precision, Recall, F1-Score & FPR (`6333/6` Q3b, `6454/1` Q4b)
**Problem:** On $100$ test emails, a spam classifier produces $TP = 40$, $FP = 10$, $FN = 20$, $TN = 30$. Compute Accuracy, Precision, Recall (TPR), F1-score, and FPR.

**Solution:**
- $\text{Accuracy} = \frac{TP + TN}{TP + FP + FN + TN} = \frac{40 + 30}{100} = \mathbf{0.70}$ ($70\%$)
- $\text{Precision} = \frac{TP}{TP + FP} = \frac{40}{40 + 10} = \frac{40}{50} = \mathbf{0.80}$ ($80\%$)
- $\text{Recall (TPR)} = \frac{TP}{TP + FN} = \frac{40}{40 + 20} = \frac{40}{60} = \mathbf{0.6667}$ ($66.67\%$)
- $F_1 = \frac{2 \times P \times R}{P + R} = \frac{2 \times 0.80 \times 0.6667}{0.80 + 0.6667} = \frac{1.0667}{1.4667} = \mathbf{0.7273}$ ($72.73\%$)
- $\text{FPR} = \frac{FP}{FP + TN} = \frac{10}{10 + 30} = \frac{10}{40} = \mathbf{0.25}$ ($25\%$)

---

### Problem 7: Perceptron vs. Delta Rule Weight Update (`5305/5` Q5b)
**Problem:** Given weight vector $\mathbf{w} = (0.1, 0.2, -0.1)$, input $\mathbf{x} = (1, 2, -1)$ (where $x_0 = 1$), target $t = 1$, and learning rate $\eta = 0.2$, compare the **Perceptron** update vs. the **Delta Rule (SGD)** update.

**Solution:**
1. **Net Input:** $\text{net} = \mathbf{w}\cdot\mathbf{x} = (0.1)(1) + (0.2)(2) + (-0.1)(-1) = 0.1 + 0.4 + 0.1 = 0.6$.
2. **Perceptron Update:** Since $\text{net} = 0.6 > 0$, thresholded output $o = +1$. Because $t - o = 1 - 1 = 0$, **Perceptron weights remain unchanged**: $\mathbf{w}_{\text{new}} = (0.1, 0.2, -0.1)$.
3. **Delta Rule (SGD) Update:** Uses unthresholded output $o = \text{net} = 0.6$, so error $(t - o) = 1 - 0.6 = 0.4$:
   $$\Delta w_i = \eta(t - o)x_i = 0.2(0.4)x_i = 0.08\,x_i$$
   - $w_0^{\text{new}} = 0.1 + 0.08(1) = \mathbf{0.18}$
   - $w_1^{\text{new}} = 0.2 + 0.08(2) = \mathbf{0.36}$
   - $w_2^{\text{new}} = -0.1 + 0.08(-1) = \mathbf{-0.18}$

---

### Problem 8: Backpropagation Single-Sample Trace (`5305/3` Q5b, `6454/1` Q5b)
**Problem:** Consider a simple 1-input, 1-hidden, 1-output sigmoid network with $x = 1.0$, target $t = 1.0$, initial weights $w_h = 0.5$ (input $\to$ hidden) and $w_o = 0.8$ (hidden $\to$ output), no biases, and $\eta = 0.5$. Perform one forward and backward pass.

**Solution:**
1. **Forward Pass:**
   - $o_h = \sigma(w_h \cdot x) = \frac{1}{1 + e^{-0.5(1.0)}} = \frac{1}{1 + 0.6065} = \mathbf{0.6225}$
   - $o_k = \sigma(w_o \cdot o_h) = \frac{1}{1 + e^{-0.8(0.6225)}} = \frac{1}{1 + e^{-0.4980}} = \mathbf{0.6220}$
2. **Output Error Term ($\delta_k$):**
   $$\delta_k = o_k(1 - o_k)(t - o_k) = 0.6220(1 - 0.6220)(1.0 - 0.6220) = 0.2351 \times 0.3780 = \mathbf{0.0889}$$
3. **Hidden Error Term ($\delta_h$):**
   $$\delta_h = o_h(1 - o_h)(w_o \delta_k) = 0.6225(1 - 0.6225)(0.8 \times 0.0889) = 0.2350 \times 0.0711 = \mathbf{0.0167}$$
4. **Weight Updates ($\Delta w = \eta \delta \cdot \text{input}$):**
   - $w_o^{\text{new}} = 0.8 + 0.5(0.0889)(0.6225) = 0.8 + 0.0277 = \mathbf{0.8277}$
   - $w_h^{\text{new}} = 0.5 + 0.5(0.0167)(1.0) = 0.5 + 0.0084 = \mathbf{0.5084}$

---

### Problem 9: k-NN Regression (Continuous Target) & Residual (`5305/5` Q1e, Q6a)
**Problem:** Given training points $\langle (1,2), 10\rangle$, $\langle (2,3), 14\rangle$, $\langle (4,5), 20\rangle$, $\langle (5,6), 25\rangle$, predict the continuous target at query $\mathbf{x}_q = (2, 2)$ using $k = 3$ with (a) standard k-NN and (b) distance-weighted k-NN. If the true value at $(2,2)$ is $13$, compute the residual for standard k-NN.

**Solution:**
1. **Euclidean Distances to $\mathbf{x}_q = (2,2)$:**
   - $d_1 = \sqrt{(1-2)^2 + (2-2)^2} = \sqrt{1} = \mathbf{1.0000}$ ($f = 10$)
   - $d_2 = \sqrt{(2-2)^2 + (3-2)^2} = \sqrt{1} = \mathbf{1.0000}$ ($f = 14$)
   - $d_3 = \sqrt{(4-2)^2 + (5-2)^2} = \sqrt{4+9} = \sqrt{13} = \mathbf{3.6056}$ ($f = 20$)
   - $d_4 = \sqrt{(5-2)^2 + (6-2)^2} = \sqrt{9+16} = \mathbf{5.0000}$ ($f = 25$)
   The $k=3$ nearest neighbors are $P_1, P_2, P_3$.
2. **(a) Standard Continuous k-NN:**
   $$\hat{f}(\mathbf{x}_q) = \frac{10 + 14 + 20}{3} = \frac{44}{3} = \mathbf{14.6667}$$
   **Residual:** $e = y - \hat{y} = 13 - 14.6667 = \mathbf{-1.6667}$.
3. **(b) Distance-Weighted k-NN ($w_i = 1/d_i^2$):**
   - $w_1 = 1/1^2 = 1.0$, $w_2 = 1/1^2 = 1.0$, $w_3 = 1/(\sqrt{13})^2 = 1/13 = 0.07692$
   $$\hat{f}(\mathbf{x}_q) = \frac{1.0(10) + 1.0(14) + 0.07692(20)}{1.0 + 1.0 + 0.07692} = \frac{25.5385}{2.07692} = \mathbf{12.2963}$$

---

### Problem 10: Gaussian RBF Kernel Similarity (`6333/6` Q4a, `5305/3` Q6b)
**Problem:** Compute the Gaussian RBF kernel similarity between $\mathbf{a} = (1, 2)$ and $\mathbf{b} = (3, 1)$ for $\gamma = 0.5$.

**Solution:**
$$\|\mathbf{a} - \mathbf{b}\|^2 = (1 - 3)^2 + (2 - 1)^2 = (-2)^2 + 1^2 = 4 + 1 = 5$$
$$K(\mathbf{a}, \mathbf{b}) = \exp\left(-\gamma \|\mathbf{a} - \mathbf{b}\|^2\right) = \exp(-0.5 \times 5) = e^{-2.5} = \mathbf{0.0821}$$

---

### Problem 11: k-Means Clustering Iterations & Centroid Update (`6333/6` Q6b)
**Problem:** Cluster the 4 points $A(1,1), B(2,1), C(4,3), D(5,4)$ into $k=2$ clusters using initial centroids $\boldsymbol{\mu}_1 = A(1,1)$ and $\boldsymbol{\mu}_2 = B(2,1)$.

**Solution:**
- **Iteration 1 Assignment:**
  - $A(1,1)$: $d(A,\mu_1)=0$, $d(A,\mu_2)=1 \Rightarrow \mathbf{C_1}$
  - $B(2,1)$: $d(B,\mu_1)=1$, $d(B,\mu_2)=0 \Rightarrow \mathbf{C_2}$
  - $C(4,3)$: $d(C,\mu_1)=\sqrt{13}=3.61$, $d(C,\mu_2)=\sqrt{8}=2.83 \Rightarrow \mathbf{C_2}$
  - $D(5,4)$: $d(D,\mu_1)=5$, $d(D,\mu_2)=\sqrt{18}=4.24 \Rightarrow \mathbf{C_2}$
  Clusters: $C_1 = \{A\}$, $C_2 = \{B, C, D\}$.
- **Iteration 1 Centroid Update:**
  $$\boldsymbol{\mu}_1^{(1)} = (1, 1), \qquad \boldsymbol{\mu}_2^{(1)} = \left(\frac{2+4+5}{3}, \frac{1+3+4}{3}\right) = \left(\frac{11}{3}, \frac{8}{3}\right) = (3.6667, 2.6667)$$
- **Iteration 2 Assignment:**
  - $A(1,1)$: $d_1=0.000, d_2=3.145 \Rightarrow \mathbf{C_1}$
  - $B(2,1)$: $d_1=1.000, d_2=2.357 \Rightarrow \mathbf{C_1}$ *(reassigned!)*
  - $C(4,3)$: $d_1=3.606, d_2=0.471 \Rightarrow \mathbf{C_2}$
  - $D(5,4)$: $d_1=5.000, d_2=1.886 \Rightarrow \mathbf{C_2}$
  Clusters: $C_1 = \{A, B\}$, $C_2 = \{C, D\}$.
- **Iteration 2 Centroid Update:**
  $$\boldsymbol{\mu}_1^{(2)} = \left(\frac{1+2}{2}, \frac{1+1}{2}\right) = \mathbf{(1.5, 1.0)}, \qquad \boldsymbol{\mu}_2^{(2)} = \left(\frac{4+5}{2}, \frac{3+4}{2}\right) = \mathbf{(4.5, 3.5)}$$
- **Iteration 3 Check:** Distances keep $A,B$ closest to $(1.5,1.0)$ (distance $0.5$) and $C,D$ closest to $(4.5,3.5)$ (distance $0.707$). Assignments stop changing $\Rightarrow$ **Converged!**

---

## 11. Python Programming Examples

*(Covers Pandas, NumPy, Matplotlib, Seaborn, and Scikit-learn exam patterns, including `6333/6` Q5a.)*

### 11.1 Complete House Price Bagging Model (`6333/6` Q5a)
```python
import numpy as np
import pandas as pd
from sklearn.datasets import fetch_california_housing
from sklearn.model_selection import train_test_split
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import Pipeline
from sklearn.tree import DecisionTreeRegressor
from sklearn.ensemble import BaggingRegressor
from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score

# 1. Data Preparation
housing = fetch_california_housing(as_frame=True)
df = housing.frame
X = df.drop(columns=["MedHouseVal"])
y = df["MedHouseVal"]

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

prep_pipeline = Pipeline([
    ("imputer", SimpleImputer(strategy="median")),
    ("scaler", StandardScaler()),
])
X_train_prep = prep_pipeline.fit_transform(X_train)
X_test_prep = prep_pipeline.transform(X_test)

# 2. Model Training (Bagging with Decision Trees)
bag_reg = BaggingRegressor(
    estimator=DecisionTreeRegressor(random_state=42),
    n_estimators=100,
    max_samples=0.8,
    bootstrap=True,       # True = Bagging (with replacement); False = Pasting
    oob_score=True,
    n_jobs=-1,
    random_state=42,
)
bag_reg.fit(X_train_prep, y_train)

# 3. Evaluation
y_pred = bag_reg.predict(X_test_prep)
rmse = np.sqrt(mean_squared_error(y_test, y_pred))
mae = mean_absolute_error(y_test, y_pred)
r2 = r2_score(y_test, y_pred)

print(f"OOB R2 Score : {bag_reg.oob_score_:.4f}")
print(f"Test RMSE    : {rmse:.4f}")
print(f"Test MAE     : {mae:.4f}")
print(f"Test R2 Score: {r2:.4f}")
```

### 11.2 Binary Classification Pipeline with Metrics & ROC Curve (`6333/6` Q3b, `6454/1` Q4b)
```python
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.datasets import load_breast_cancer
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import make_pipeline
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import (
    confusion_matrix, classification_report, roc_curve, roc_auc_score
)

X, y = load_breast_cancer(return_X_y=True)
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.25, stratify=y, random_state=42
)

clf = make_pipeline(StandardScaler(), LogisticRegression(max_iter=1000))
clf.fit(X_train, y_train)

y_pred = clf.predict(X_test)
y_prob = clf.predict_proba(X_test)[:, 1]

cm = confusion_matrix(y_test, y_pred)
print(classification_report(y_test, y_pred))
print("ROC AUC:", round(roc_auc_score(y_test, y_prob), 4))

# Plot Confusion Matrix & ROC Curve
fig, axes = plt.subplots(1, 2, figsize=(10, 4))
sns.heatmap(cm, annot=True, fmt="d", cmap="Blues", ax=axes[0])
axes[0].set_title("Confusion Matrix")
fpr, tpr, _ = roc_curve(y_test, y_prob)
axes[1].plot(fpr, tpr, label=f"AUC = {roc_auc_score(y_test, y_prob):.3f}")
axes[1].plot([0, 1], [0, 1], "k--")
axes[1].set_xlabel("False Positive Rate")
axes[1].set_ylabel("True Positive Rate")
axes[1].set_title("ROC Curve")
axes[1].legend()
plt.tight_layout()
```

### 11.3 k-NN, SVM (RBF), Decision Tree (CART), PCA, and k-Means Comparison Snippet
```python
from sklearn.datasets import load_wine
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import make_pipeline
from sklearn.neighbors import KNeighborsClassifier
from sklearn.svm import SVC
from sklearn.tree import DecisionTreeClassifier
from sklearn.decomposition import PCA
from sklearn.cluster import KMeans
from sklearn.metrics import accuracy_score, silhouette_score

X, y = load_wine(return_X_y=True)
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.25, stratify=y, random_state=42
)

models = {
    "k-NN (k=5)": make_pipeline(StandardScaler(), KNeighborsClassifier(n_neighbors=5)),
    "SVM (RBF)": make_pipeline(StandardScaler(), SVC(kernel="rbf", C=1.0, gamma="scale")),
    "CART (Gini)": DecisionTreeClassifier(criterion="gini", max_depth=4, random_state=42),
}

for name, model in models.items():
    model.fit(X_train, y_train)
    acc = accuracy_score(y_test, model.predict(X_test))
    print(f"{name:12s} Test Accuracy: {acc:.4f}")

# PCA Dimensionality Reduction + k-Means Clustering
X_scaled = StandardScaler().fit_transform(X)
X_pca = PCA(n_components=2, random_state=42).fit_transform(X_scaled)
kmeans = KMeans(n_clusters=3, n_init=10, random_state=42).fit(X_pca)
print("k-Means Inertia:", round(kmeans.inertia_, 2),
      "| Silhouette:", round(silhouette_score(X_pca, kmeans.labels_), 4))
```

---
## 12. Previous-Year Questions with Complete Model Answers

*(Original question wording from all 4 unique university papers is preserved verbatim. Where a question overlaps closely with an earlier paper, a complete self-contained answer is still provided or cross-referenced with paper-specific nuance so you can reproduce it directly in the exam.)*

---

### 12.1 Paper 1: `5305/3` — B.Tech. (CSE) VII-Semester (CBCS), Prof. Elective-V(a)

#### Part A (5 × 2 = 10 Marks)

**1(a) What are the applications of Machine Learning? [2 Marks]**
- **Healthcare:** Disease diagnosis from MRI/X-ray images, drug discovery, patient readmission risk prediction.
- **Finance:** Credit card fraud detection, credit scoring, algorithmic trading.
- **NLP & Vision:** Spam filtering, sentiment analysis, machine translation, autonomous driving perception.
- **E-Commerce:** Product/movie recommendation engines, customer churn prediction.

**1(b) Define hypothesis space used for decision tree. [2 Marks]**
The **hypothesis space $H$** in decision tree learning is the set of all possible decision trees that can be formed over the instance attributes. Expressively, $H$ represents the **complete space of finite discrete-valued functions** (equivalently, all disjunctions of conjunctions of attribute constraints), guaranteeing that the true target concept belongs to $H$.

**1(c) What is inductive bias? [2 Marks]**
**Inductive bias** is the set of assumptions a learning algorithm makes (beyond the observed training examples) in order to generalize and classify unseen instances. For example, ID3's inductive bias is a *preference bias* favoring shorter trees that place high-information-gain attributes near the root.

**1(d) What is the purpose of Bayesian belief network? [2 Marks]**
A **Bayesian Belief Network (BBN)** represents the joint probability distribution over a set of random variables compactly as a Directed Acyclic Graph (DAG) with local Conditional Probability Tables (CPTs). Its purpose is to model **selective conditional dependencies** (avoiding Naive Bayes' overly strict independence assumption and avoiding the exponential $O(2^n)$ full joint table) to support probabilistic diagnostic and causal inference.

**1(e) Write short notes on k-nearest neighbor algorithm. [2 Marks]**
**k-Nearest Neighbor (k-NN)** is a non-parametric, lazy, instance-based supervised learning algorithm. It stores all training instances $\langle \mathbf{x}_i, f(\mathbf{x}_i)\rangle$ in $n$-dimensional Euclidean space; given a query $\mathbf{x}_q$, it finds the $k$ closest training neighbors and returns the **majority class** (for discrete classification) or the **mean/weighted average** of their target values (for continuous regression).

---

#### Part B (5 × 12 = 60 Marks)

**2(a) Explain the classification of learning systems with suitable examples. [12 Marks]**
- **Introduction:** Machine Learning systems can be classified according to (1) **degree of human supervision**, (2) **ability to learn incrementally**, and (3) **how they generalize** from examples.
- **1. Based on Human Supervision:**
  - **Supervised Learning:** Learns from labeled pairs $(\mathbf{x}, y)$.
    - *Classification:* Predicts discrete categories (e.g., Spam vs. Ham email filtering, tumor classification).
    - *Regression:* Predicts continuous numeric values (e.g., house price prediction using area and location).
  - **Unsupervised Learning:** Learns patterns from unlabeled data $\mathbf{x}$.
    - *Clustering:* Groups similar items (e.g., customer segmentation via $k$-Means).
    - *Dimensionality Reduction:* Compresses features (e.g., PCA on images).
    - *Association Rule Learning:* Discovers item co-occurrence (e.g., market basket analysis).
  - **Semi-Supervised Learning:** Uses a small labeled dataset plus a large unlabeled dataset (e.g., photo album face grouping where user names a few photos).
  - **Reinforcement Learning (RL):** An agent interacts with an environment via actions and receives scalar rewards/penalties to learn a policy maximizing cumulative reward (e.g., AlphaGo, autonomous robot navigation).
- **2. Based on Incremental Training:**
  - **Batch (Offline) Learning:** Trains once on the full dataset (e.g., quarterly churn model).
  - **Online Learning:** Updates continuously on streaming data (e.g., stock price forecasting, real-time fraud detection).
- **3. Based on Generalization Strategy:**
  - **Instance-Based Learning:** Compares new queries directly against stored examples using similarity (e.g., $k$-NN).
  - **Model-Based Learning:** Fits explicit model parameters via optimization (e.g., Linear Regression, SVM, Neural Networks).
- **Summary Table:**

| Category | Feedback / Mechanism | Representative Algorithms | Example |
|---|---|---|---|
| Supervised | Labeled $(x, y)$ | Linear Regression, ID3, SVM | House prices, Spam filter |
| Unsupervised | Unlabeled $(x)$ | $k$-Means, PCA, Apriori | Customer segmentation |
| Semi-Supervised | Partial labels | Label Propagation, Deep Generative | Medical scan labeling |
| Reinforcement | Reward signal | Q-Learning, Policy Gradient | Chess/Go, Robotics |

- **Conclusion:** Choosing the right category of learning system depends on label availability, data velocity, and whether interpretability or predictive accuracy is prioritized.

**OR**

**2(b) Discuss the basic concepts of designing a learning system in Machine Learning. [12 Marks]**
- **Introduction:** Designing a well-posed learning system requires specifying Task $T$, Performance measure $P$, and Training experience $E$, followed by five structured design stages (illustrated via Tom Mitchell's Checkers example: $T=$ playing checkers, $P=$ % games won, $E=$ self-play games).
- **Step 1 — Choosing the Training Experience ($E$):**
  - *Direct vs. Indirect Feedback:* Direct specifies exact optimal moves per state; indirect gives only final win/loss (requiring credit assignment).
  - *Learner Control:* Teacher-supplied vs. learner-queried vs. autonomous exploration.
  - *Representativeness:* Training distribution must reflect test conditions.
- **Step 2 — Choosing the Target Function ($V$):** Choose an evaluation function $V: B \rightarrow \mathbb{R}$ scoring board states $b$ (e.g., $+100$ win, $-100$ loss, $0$ draw) rather than `ChooseMove` directly.
- **Step 3 — Choosing a Representation for the Target Function ($\hat{V}$):** Linear combination of 6 board features ($x_1$: black pieces, $x_2$: red pieces, $x_3$: black kings, $x_4$: red kings, $x_5$: threatened black pieces, $x_6$: threatened red pieces):
  $$\hat{V}(b) = w_0 + w_1 x_1 + w_2 x_2 + w_3 x_3 + w_4 x_4 + w_5 x_5 + w_6 x_6$$
- **Step 4 — Choosing a Function Approximation Algorithm:**
  - *Estimating Training Values:* $V_{\text{train}}(b) \leftarrow \hat{V}(\text{Successor}(b))$.
  - *Adjusting Weights (LMS Rule):* Minimize $E = \sum (V_{\text{train}}(b) - \hat{V}(b))^2$ via $w_i \leftarrow w_i + \eta(V_{\text{train}}(b) - \hat{V}(b))x_i$.
- **Step 5 — Final Software Design (4 Modules):**
  ```
  Experiment Generator ---> Performance System ---> Critic ---> Generalizer
           ^                                                       |
           +------------------- Updated Hypothesis H --------------+
  ```
  1. *Performance System:* Plays the game using current $\hat{V}$.
  2. *Critic:* Generates $\langle b, V_{\text{train}}(b)\rangle$ training pairs from game trace.
  3. *Generalizer:* Updates weights $w_i$ via LMS.
  4. *Experiment Generator:* Proposes new starting states to explore.
- **Conclusion:** This 5-step modular blueprint separates task execution, credit assignment, parameter optimization, and exploration cleanly.

**3(a) Explain the working of decision tree learning algorithm with an example. [12 Marks]**
- **Introduction:** Decision tree learning (ID3) approximates discrete-valued target functions by constructing a hierarchical tree of attribute tests, equivalent to a disjunction of conjunctions.
- **Key Measures:**
  - $\text{Entropy}(S) = -\sum_{i=1}^c p_i \log_2 p_i$
  - $\text{Gain}(S, A) = \text{Entropy}(S) - \sum_{v \in \text{Values}(A)} \frac{|S_v|}{|S|}\text{Entropy}(S_v)$
- **ID3 Algorithm Steps:**
  1. Start with full dataset $S$ at the root. If pure, return leaf with class label; if attribute list is empty, return majority label.
  2. Compute Entropy($S$) and Information Gain for every remaining attribute.
  3. Choose attribute $A^*$ with maximum Gain as the decision node.
  4. Create a branch for each value $v$ of $A^*$, partition $S$ into $S_v$, and recurse on each non-empty $S_v$ with remaining attributes $A \setminus \{A^*\}$.
- **Worked Example (*PlayTennis*, 14 days: 9 Yes, 5 No):**
  - $E(S) = -\frac{9}{14}\log_2\frac{9}{14} - \frac{5}{14}\log_2\frac{5}{14} = 0.9403$.
  - Computing Gain yields: $\text{Gain}(S, \text{Outlook}) = 0.2467$, $\text{Gain}(S, \text{Humidity}) = 0.1518$, $\text{Gain}(S, \text{Wind}) = 0.0481$.
  - `Outlook` becomes Root. For `Overcast` ($4+,0-$) $\rightarrow$ Leaf `Yes`. For `Sunny` ($2+,3-$), recurse $\rightarrow$ selects `Humidity` (`High` $\to$ `No`, `Normal` $\to$ `Yes`). For `Rain` ($3+,2-$), recurse $\rightarrow$ selects `Wind` (`Strong` $\to$ `No`, `Weak` $\to$ `Yes`).
- **Advantages & Limitations:** Interpretable, fast inference; prone to overfitting without pruning and biased toward multi-valued attributes.
- **Conclusion:** ID3 builds compact, human-readable trees via greedy entropy reduction.

**OR**

**3(b) Describe linear regression, with an example. [12 Marks]**
- **Introduction:** Linear Regression is a supervised learning algorithm modeling the relationship between independent input feature(s) $X$ and a continuous dependent target $Y$ using a linear equation.
- **Types:** *Simple Linear Regression* (1 feature: $\hat{y} = \theta_0 + \theta_1 x$) and *Multiple Linear Regression* ($n$ features: $\hat{y} = \theta_0 + \sum_{j=1}^n \theta_j x_j = \boldsymbol{\theta}^T\mathbf{x}$).
- **Assumptions:** Linearity between $X$ and $Y$, independence of residuals, homoscedasticity (constant error variance), normality of errors, and minimal multicollinearity.
- **Cost Function & Optimization:** Minimize MSE $J(\boldsymbol{\theta}) = \frac{1}{2m}\sum_{i=1}^m (\hat{y}^{(i)} - y^{(i)})^2$ either via **Normal Equation** $\hat{\boldsymbol{\theta}} = (\mathbf{X}^T\mathbf{X})^{-1}\mathbf{X}^T\mathbf{y}$ (for Simple Linear Regression: $\theta_1 = \frac{\sum (x_i - \bar{x})(y_i - \bar{y})}{\sum (x_i - \bar{x})^2}$, $\theta_0 = \bar{y} - \theta_1\bar{x}$) or **Gradient Descent** $\theta_j := \theta_j - \alpha \frac{1}{m}\sum (h_\theta(\mathbf{x}^{(i)}) - y^{(i)})x_j^{(i)}$.
- **Worked Example:** Study hours $x = [1, 2, 3, 4]$, Marks $y = [3, 5, 7, 9]$.
  - $\bar{x} = 2.5$, $\bar{y} = 6.0$.
  - $\sum (x_i - \bar{x})(y_i - \bar{y}) = (-1.5)(-3) + (-0.5)(-1) + (0.5)(1) + (1.5)(3) = 4.5 + 0.5 + 0.5 + 4.5 = 10$.
  - $\sum (x_i - \bar{x})^2 = 2.25 + 0.25 + 0.25 + 2.25 = 5$.
  - $\theta_1 = 10/5 = 2$, $\theta_0 = 6 - 2(2.5) = 1$. Model: $\hat{y} = 1 + 2x$. For $x = 5$ hours, $\hat{y} = 11$.
- **Advantages/Limitations:** Simple, fast, interpretable; fails on non-linear data and sensitive to outliers.
- **Conclusion:** Linear regression provides an analytical baseline for continuous prediction and serves as the building block for generalized linear models.

**4(a) Discuss the issues in decision tree learning. [12 Marks]**
- **Introduction:** While ID3 effectively builds classification trees on clean discrete data, practical real-world datasets introduce five major challenges.
- **1. Avoiding Overfitting the Data:** Deep trees fit random training noise, hurting test accuracy.
  - *Pre-pruning:* Stop early via statistical significance tests ($\chi^2$) or `max_depth`.
  - *Post-pruning:* Grow full tree, then remove subtrees that fail to improve validation accuracy (**Reduced-Error Pruning**) or convert to rules and drop redundant preconditions sorted by accuracy (**Rule Post-Pruning** in C4.5).
- **2. Incorporating Continuous-Valued Attributes:** Sort values of continuous feature $A$, examine midpoints $c = \frac{a_i + a_{i+1}}{2}$ where adjacent examples change class, and pick the binary split $A > c$ maximizing Information Gain.
- **3. Alternative Measures for Selecting Attributes:** Standard Information Gain is biased toward attributes with many distinct values (e.g., `Date` or `ID`, yielding Gain near maximum with 1-item leaves). *Fix:* Use **Gain Ratio** $= \frac{\text{Gain}(S,A)}{\text{SplitInfo}(S,A)}$ where $\text{SplitInfo}(S,A) = -\sum \frac{|S_i|}{|S|}\log_2\frac{|S_i|}{|S|}$.
- **4. Handling Missing Attribute Values:** Impute most common value at node $n$ (overall or within same target class), or assign fractional weights proportional to branch frequencies.
- **5. Handling Attributes with Differing Costs:** Medical tests vary in cost; modify selection criterion to $\frac{\text{Gain}^2(S,A)}{\text{Cost}(A)}$ (Tan & Schlimmer) or $\frac{2^{\text{Gain}(S,A)}-1}{(\text{Cost}(A)+1)^w}$ (Núñez).
- **Conclusion:** Addressing overfitting, continuous features, gain bias, missing data, and attribute costs transforms basic ID3 into robust industrial algorithms like C4.5 and CART.

**OR**

**4(b) Explain the Bayes theorem with an example. [12 Marks]**
- **Introduction:** Bayes' Theorem provides a principled mathematical rule for updating belief in a hypothesis $h$ when new evidence/data $D$ is observed, forming the core of Bayesian Learning.
- **Formula & Terms:**
  $$P(h|D) = \frac{P(D|h)\,P(h)}{P(D)}$$
  where $P(h)$ = prior probability, $P(D|h)$ = likelihood, $P(D) = \sum_{h_i \in H} P(D|h_i)P(h_i)$ = marginal likelihood/evidence, and $P(h|D)$ = posterior probability.
- **MAP & ML Hypotheses:**
  - $h_{\text{MAP}} = \arg\max_{h \in H} P(D|h)P(h)$ (since $P(D)$ is constant across $h$).
  - $h_{\text{ML}} = \arg\max_{h \in H} P(D|h)$ (when all hypotheses have equal priors).
- **Worked Numerical Example (Cancer Screening):**
  - Prior disease prevalence: $P(C) = 0.008$, $P(\neg C) = 0.992$.
  - Test sensitivity: $P(+|C) = 0.98$; false positive rate: $P(+|\neg C) = 0.03$.
  - Evidence: $P(+) = (0.98)(0.008) + (0.03)(0.992) = 0.00784 + 0.02976 = 0.0376$.
  - Posterior: $P(C|+) = \frac{0.00784}{0.0376} = \mathbf{0.2085}$ ($20.85\%$), while $P(\neg C|+) = 79.15\%$. Thus $h_{\text{MAP}} = \neg C$ despite a positive test!
- **Applications & Limitations:** Used in medical diagnosis, spam filters, and Bayesian networks; requires accurate priors $P(h)$ and can be computationally intractable for large hypothesis spaces without independence assumptions.
- **Conclusion:** Bayes' theorem combines prior domain knowledge with observed likelihoods to yield optimal probabilistic decisions.

**5(a) Describe the Naive Bayes classifier with suitable example. [12 Marks]**
- **Introduction:** The Naive Bayes classifier applies Bayes' theorem with a strong ("naive") conditional independence assumption between features given the class label, making probabilistic classification tractable and highly effective.
- **Mathematical Formulation:** Given instance $\mathbf{x} = \langle a_1, \dots, a_n\rangle$ and class set $V$:
  $$v_{\text{MAP}} = \arg\max_{v_j \in V} P(v_j) P(a_1, \dots, a_n \mid v_j)$$
  Assuming conditional independence $P(a_1, \dots, a_n \mid v_j) = \prod_{i=1}^n P(a_i \mid v_j)$:
  $$v_{\text{NB}} = \arg\max_{v_j \in V} P(v_j) \prod_{i=1}^{n} P(a_i \mid v_j)$$
- **Zero-Frequency Handling ($m$-estimate smoothing):** $\hat{P}(a_i | v_j) = \frac{n_c + m p}{n + m}$.
- **Complete Worked Example (*PlayTennis*):** Classify $\mathbf{x} = \langle\text{Sunny}, \text{Cool}, \text{High}, \text{Strong}\rangle$ from 14 days ($9$ Yes, $5$ No):
  - $v(\text{Yes}) = \frac{9}{14} \cdot \frac{2}{9} \cdot \frac{3}{9} \cdot \frac{3}{9} \cdot \frac{3}{9} = 0.005291$
  - $v(\text{No}) = \frac{5}{14} \cdot \frac{3}{5} \cdot \frac{1}{5} \cdot \frac{4}{5} \cdot \frac{3}{5} = 0.020571$
  - Result: Predict **`No`** (normalized probability $0.020571 / (0.005291 + 0.020571) = 79.54\%$).
- **Advantages & Limitations:** Fast training/inference, immune to irrelevant features, works well on small datasets & text classification; conditional independence assumption can fail for correlated features.
- **Conclusion:** Despite its simplifying independence assumption, Naive Bayes remains a fast, accurate benchmark classifier especially for text and categorical domains.

**OR**

**5(b) Explain the back propagation algorithm used in Artificial Neural Networks. [12 Marks]**
- **Introduction:** Backpropagation is the standard supervised learning algorithm for training Multilayer Perceptrons (MLPs) with differentiable activations (e.g., Sigmoid) by minimizing output squared error via Gradient Descent.
- **Network Architecture:** Input layer $\rightarrow$ one or more Hidden layers (non-linear sigmoid units $o = \sigma(\text{net}) = \frac{1}{1+e^{-\text{net}}}$) $\rightarrow$ Output layer.
- **Objective Function:** $E(\mathbf{w}) = \frac{1}{2} \sum_{d \in D} \sum_{k \in \text{outputs}} (t_{kd} - o_{kd})^2$.
- **Step-by-Step Algorithm (Stochastic Backpropagation):**
  1. Initialize all weights $w_{ji}$ to small random values (e.g., $[-0.05, 0.05]$).
  2. **Forward Pass:** Present training input $\mathbf{x}$ and propagate activations forward: $\text{net}_j = \sum_i w_{ji} x_{ji}$, $o_j = \sigma(\text{net}_j)$.
  3. **Backward Pass — Output Layer:** Compute error term $\delta_k$ for each output unit $k$:
     $$\delta_k \leftarrow o_k(1 - o_k)(t_k - o_k)$$
  4. **Backward Pass — Hidden Layers:** Propagate $\delta_k$ backward to each hidden unit $h$:
     $$\delta_h \leftarrow o_h(1 - o_h)\sum_{k \in \text{outputs}(h)} w_{kh} \delta_k$$
  5. **Weight Update:** Update every network weight using learning rate $\eta$ (and optional momentum $\alpha$):
     $$w_{ji} \leftarrow w_{ji} + \eta\,\delta_j\,x_{ji}$$
  6. Repeat over epochs until termination condition (error threshold or max epochs) is reached.
- **Advantages & Limitations:** Learns rich non-linear feature hierarchies; converges to **local** (not necessarily global) minima, requires differentiable activations, and can suffer from vanishing gradients in deep sigmoid networks (solved via ReLU).
- **Conclusion:** Backpropagation efficiently computes exact gradients across arbitrary feedforward layers via the chain rule, making deep neural learning practical.

**6(a) Discuss lazy and eager learning, providing an example that uses these approaches. [12 Marks]**
- **Introduction:** ML algorithms differ fundamentally in *when* they generalize from training data: immediately upon receiving training examples (**eager**) or only when a test query arrives (**lazy**).
- **Lazy Learning:** Stores training examples verbatim and postpones processing until a query $\mathbf{x}_q$ must be classified. Constructs a different **local approximation** around each query.
  - *Example:* **$k$-Nearest Neighbor ($k$-NN)** (or Locally Weighted Regression). To classify a new patient $\mathbf{x}_q$, $k$-NN computes Euclidean distances to stored patients at query time and takes the majority diagnosis of the $k$ closest neighbors.
- **Eager Learning:** Analyzes the training set upfront to build a single **global hypothesis/model** covering the entire instance space, discarding raw examples before queries arrive.
  - *Example:* **Decision Tree (ID3) / MLP / Naive Bayes**. ID3 computes Information Gain during training to construct a fixed tree; at query time, it simply routes $\mathbf{x}_q$ down the tree in $O(\text{depth})$ steps.
- **Comparison Table:** *(See Unit V Table 2: Training time, Query time, Approximation type [local vs. global], Memory footprint, Incremental additions).*
- **Conclusion:** Lazy learners excel when data arrives continuously and boundaries are highly local, whereas eager learners excel when fast test-time inference and compact memory usage are critical.

**OR**

**6(b) Explain the radial basis function and its role in instance-based learning. [12 Marks]**
- **Introduction:** A **Radial Basis Function (RBF) Network** combines concepts from instance-based learning and neural networks, approximating a target function as a linear combination of locally tuned radial kernel functions.
- **Mathematical Model:**
  $$\hat{f}(\mathbf{x}) = w_0 + \sum_{u=1}^{k} w_u K_u(d(\mathbf{x}_u, \mathbf{x}))$$
  where the most common kernel is a **Gaussian RBF**:
  $$K_u(d(\mathbf{x}_u, \mathbf{x})) = \exp\left(-\frac{1}{2\sigma_u^2} d^2(\mathbf{x}_u, \mathbf{x})\right)$$
  Here $\mathbf{x}_u$ is the center of unit $u$, $d(\mathbf{x}_u, \mathbf{x})$ is Euclidean distance, $\sigma_u$ controls receptive field width, and $w_u$ are output weights.
- **Architecture:** 3 layers: Input layer $\rightarrow$ Hidden RBF layer (each node measures radial similarity to prototype $\mathbf{x}_u$) $\rightarrow$ Linear Output summation layer.
- **Two-Stage Training Process:**
  1. *Stage 1 (Unsupervised / Prototype Selection):* Select $k$ centers $\mathbf{x}_u$ (either all training points or $k \ll m$ centroids via $k$-Means/EM) and set widths $\sigma_u$.
  2. *Stage 2 (Supervised Linear Fit):* Holding hidden activations fixed, learn output weights $w_0, \dots, w_k$ globally via linear least squares / Delta rule (fast, convex!).
- **Role in Instance-Based Learning:**
  - Each Gaussian unit acts as a **soft local neighborhood kernel** centered on an exemplar $\mathbf{x}_u$—closely mirroring distance-weighted $k$-NN / kernel regression, where nearby instances strongly influence $\hat{f}(\mathbf{x})$ and distant ones decay exponentially to zero.
  - By summarizing $m$ points into $k$ prototype centers, RBF networks turn pure lazy instance-based learning into a **fast, smooth global-yet-local function approximator** avoiding $O(m)$ query scans.
- **Conclusion:** RBF networks bridge local instance-based reasoning and efficient linear-output training, delivering smooth interpolation and fast inference.

---

### 12.2 Paper 2: `5305/5` — B.Tech. (CSE) VII-Semester (CBCS), Prof. Elective-V(a)

#### Part A (5 × 2 = 10 Marks)

**1(a) Give the rule for estimating training values [2 Marks]**
In indirect-feedback learning systems (e.g., Checkers in Mitchell Ch. 1), intermediate board state training values $V_{\text{train}}(b)$ are estimated using the learner's current approximation $\hat{V}$ applied to the successor state:
$$V_{\text{train}}(b) \leftarrow \hat{V}(\text{Successor}(b))$$
where $\text{Successor}(b)$ denotes the next board state after both the learner and opponent have moved.

**1(b) Define Entropy [2 Marks]**
**Entropy** measures the impurity or uncertainty of a collection of examples $S$. For $c$ target classes with proportions $p_1, \dots, p_c$:
$$\text{Entropy}(S) = -\sum_{i=1}^{c} p_i \log_2 p_i$$
(For binary classes: $-p_+\log_2 p_+ - p_-\log_2 p_-$, ranging from $0$ for a pure set to $1$ for an equal 50–50 split.)

**1(c) Define Information gain [2 Marks]**
**Information Gain** is the expected reduction in entropy caused by partitioning a dataset $S$ according to an attribute $A$:
$$\text{Gain}(S, A) = \text{Entropy}(S) - \sum_{v \in \text{Values}(A)} \frac{|S_v|}{|S|} \text{Entropy}(S_v)$$

**1(d) List the two steps of EM algorithm for convergence. [2 Marks]**
1. **E-Step (Expectation Step):** Estimate the expected value of the log-likelihood over unobserved (latent) variables $Z$ using current parameters $h$: $Q(h'|h) = E_{Z|X,h}[\ln P(X, Z | h')]$.
2. **M-Step (Maximization Step):** Update parameters to $h \leftarrow h'$ maximizing $Q(h'|h)$: $h^{(t+1)} = \arg\max_{h'} Q(h'|h^{(t)})$.

**1(e) Define Residual [2 Marks]**
A **residual** is the difference between the actual observed target value $y^{(i)}$ (or $f(\mathbf{x}_i)$) and the value predicted by a model $\hat{y}^{(i)}$ (or $\hat{f}(\mathbf{x}_i)$):
$$\text{Residual } e^{(i)} = y^{(i)} - \hat{y}^{(i)}$$

---

#### Part B (5 × 12 = 60 Marks)

**2(a) Explain the process of learning a system. [12 Marks]**
*(Same core topic as `5305/3` Q2(b) — "Designing a Learning System".)* Present the formal definition ($T, P, E$), the 5 design stages (1. Choosing Training Experience $E$, 2. Choosing Target Function $V$, 3. Choosing Representation $\hat{V} = w_0 + \sum w_i x_i$, 4. Choosing Function Approximation via $V_{\text{train}}(b) \leftarrow \hat{V}(\text{Successor}(b))$ and LMS update $w_i \leftarrow w_i + \eta(V_{\text{train}}(b) - \hat{V}(b))x_i$, 5. Final 4-module architecture: Performance System, Critic, Generalizer, Experiment Generator with diagram), and conclusion.

**Or**

**2(b) Discuss applications of machine learning. [12 Marks]**
Expand on 6–8 major domains with concrete ML tasks, inputs, algorithms, and impact: (1) Healthcare & Medical Imaging (tumor detection, disease risk), (2) Finance & Banking (fraud detection, credit scoring), (3) Natural Language Processing (spam filtering, machine translation, sentiment analysis), (4) Computer Vision & Autonomous Vehicles (object detection, OCR), (5) E-Commerce & Recommendation Systems (personalized feeds, churn prediction), (6) Cybersecurity & Predictive Maintenance (intrusion detection, equipment failure prediction). Include a summary table (`Domain | ML Problem | Learning Type | Algorithm`) and conclusion.

**3(a) Describe the decision tree representation and problems for decision tree learning [12 Marks]**
- **Part 1 — Decision Tree Representation:** Define internal nodes (attribute tests), branches (attribute values), and leaf nodes (classifications). Explain how a tree corresponds mathematically to a **disjunction of conjunctions** of attribute constraints, illustrated with the *PlayTennis* tree and expression $(\text{Outlook}=\text{Sunny} \land \text{Humidity}=\text{Normal}) \lor (\text{Outlook}=\text{Overcast}) \lor (\text{Outlook}=\text{Rain} \land \text{Wind}=\text{Weak})$. State appropriate problem characteristics (attribute-value pairs, discrete outputs, disjunctive hypotheses, noisy/missing data).
- **Part 2 — Problems (Issues) in Decision Tree Learning:** Detail the 5 standard issues and solutions as in `5305/3` Q4(a): (1) Overfitting (pre-pruning, Reduced-Error Pruning, Rule Post-Pruning), (2) Continuous-valued attributes (threshold midpoints), (3) Gain bias toward multi-valued attributes (Gain Ratio), (4) Missing attribute values, (5) Attributes with differing costs.

**Or**

**3(b) Discuss Hypothesis space search in decision tree learning. [12 Marks]**
- **Introduction:** ID3 searches the hypothesis space $H$ of all possible decision trees to find a tree consistent with training examples.
- **Nature of $H$ and Search Strategy:**
  - $H$ is **complete** for finite discrete functions (any discrete function has a tree representation).
  - ID3 conducts a **greedy, hill-climbing (simple-to-complex) search** starting from an empty tree, guided by Information Gain as its heuristic evaluation function.
- **4 Key Capabilities & Limitations vs. Candidate-Elimination:**
  1. *Complete $H$, Incomplete Search vs. Incomplete $H$, Complete Search:* ID3 searches a complete space $H$ incompletely (may miss global optimum), whereas Candidate-Elimination searches a restricted space exhaustively.
  2. *Single Current Hypothesis:* ID3 maintains only one hypothesis at any step (cannot represent all consistent trees or select optimal active queries).
  3. *No Backtracking:* Once an attribute is placed, ID3 never backtracks; thus it can get stuck in **local optima** (not guaranteed to find the smallest consistent tree).
  4. *Statistical Robustness to Noise:* Because Information Gain aggregates statistics across all examples at each step rather than testing one instance at a time, ID3 handles noisy training data gracefully.
- **Diagram:** Show simple-to-complex tree expansion from root `Outlook` to subtrees.
- **Conclusion:** ID3 trades exhaustive optimality for fast, noise-tolerant hill-climbing over a complete hypothesis space.

**4(a) Describe Inductive Bias in decision tree learning. [12 Marks]**
- **Introduction:** Define Inductive Bias (assumptions enabling generalization beyond training data).
- **ID3's Inductive Bias:**
  - *Approximate:* Shorter trees are preferred over longer trees.
  - *Precise:* Shorter trees are preferred over larger trees, and trees placing high Information Gain attributes near the root are preferred over those that do not.
  - *Why approximate?* ID3's greedy search without backtracking does not strictly find the shortest consistent tree (unlike breadth-first search over tree sizes), only an approximation toward shorter trees.
- **Restriction Bias vs. Preference Bias:**
  - **Preference (Search) Bias (ID3):** Searches a complete hypothesis space $H$ and uses a search heuristic to *prefer* certain hypotheses (short trees).
  - **Restriction (Language) Bias (Candidate-Elimination):** Restricts $H$ itself (e.g., conjunctive constraints only) and accepts any hypothesis in $H$ matching data.
  - *Comparison:* Preference bias is generally superior because it never excludes the true target function from $H$, whereas restriction bias fails if the true concept cannot be expressed in the restricted language.
- **Why Prefer Short Hypotheses? (Occam's Razor):** Fewer short hypotheses exist than long ones; hence a short hypothesis fitting the training data is far less likely to be a coincidence than a huge complex hypothesis overfitting noise.
- **Conclusion:** ID3 achieves effective generalization through a preference bias aligned with Occam's Razor while keeping $H$ expressive.

**Or**

**4(b) Describe Minimum Description Length principle. [12 Marks]**
- **Introduction:** The **Minimum Description Length (MDL)** principle formalizes Occam's Razor using information theory, balancing model complexity against data-fitting accuracy.
- **Mathematical Derivation from Bayes' Rule:**
  $$h_{\text{MAP}} = \arg\max_{h \in H} P(D|h)P(h) = \arg\max_{h \in H} \left[\log_2 P(D|h) + \log_2 P(h)\right]$$
  $$h_{\text{MAP}} = \arg\min_{h \in H} \left[-\log_2 P(h) - \log_2 P(D|h)\right]$$
  By Shannon's coding theorem, the shortest expected code length for event of probability $p$ is $-\log_2 p$ bits. Defining optimal code $C_1$ for hypotheses ($L_{C_1}(h) = -\log_2 P(h)$) and $C_2$ for data given hypothesis ($L_{C_2}(D|h) = -\log_2 P(D|h)$):
  $$h_{\text{MDL}} = \arg\min_{h \in H} \left[L_{C_1}(h) + L_{C_2}(D|h)\right]$$
- **Interpretation of Both Terms:**
  1. $L_{C_1}(h)$: Bits required to encode the hypothesis (e.g., tree nodes/splits). Smaller/simpler trees require fewer bits.
  2. $L_{C_2}(D|h)$: Bits required to encode the misclassified training examples (exceptions) given $h$. Accurate hypotheses require fewer exception bits ($0$ if error-free).
- **Application to Decision Trees:** Favors a slightly smaller tree with a few tolerable exceptions over an overgrown tree memorizing noise—providing a principled pruning criterion.
- **Limitations:** Choosing optimal encodings $C_1, C_2$ corresponds to specifying priors $P(h)$ and noise likelihood $P(D|h)$; poor encodings can still misbalance complexity vs. fit.
- **Conclusion:** MDL unifies Bayesian MAP estimation and information theory into a practical criterion against overfitting.

**5(a) Explain Naïve Bayes classifier with example. [12 Marks]**
*(Same core question as `5305/3` Q5(a).)* Provide definition, conditional independence assumption $v_{\text{NB}} = \arg\max_{v_j} P(v_j)\prod_i P(a_i|v_j)$, $m$-estimate Laplace smoothing formula, full *PlayTennis* worked calculation (`Sunny, Cool, High, Strong` $\rightarrow$ `No` with 79.54%), advantages/limitations, and conclusion.

**Or**

**5(b) Describe the Gradient Descent and Stochastic GD, Perceptron and Delta Rule. Compare and contrast. [12 Marks]**
- **1. Perceptron Training Rule:** Thresholded unit $o = \text{sgn}(\mathbf{w}\cdot\mathbf{x}) \in \{-1, +1\}$; weight update $w_i \leftarrow w_i + \eta(t - o)x_i$. Guaranteed to converge in finite iterations **only when data is linearly separable**.
- **2. Delta Rule & Batch Gradient Descent:** Drops threshold to use linear unit $o = \mathbf{w}\cdot\mathbf{x}$, minimizing $E(\mathbf{w}) = \frac{1}{2}\sum_{d \in D}(t_d - o_d)^2$. Taking $\nabla E$ gives Batch GD update once per epoch:
  $$\Delta w_i = \eta \sum_{d \in D} (t_d - o_d) x_{i,d}$$
  Converges asymptotically to the **global minimum squared error** even if data is **not linearly separable**.
- **3. Stochastic Gradient Descent (Incremental Delta Rule):** Approximates Batch GD by updating immediately after each single training example $d$:
  $$\Delta w_i = \eta (t_d - o_d) x_{i,d}$$
  Faster per step, escapes shallow local minima in non-convex surfaces, and requires smaller/decaying $\eta$ to avoid bouncing near minimum.
- **Compare & Contrast Table:** *(Include Unit V Table 1 comparing Output type, Update frequency, Linearly separable behavior, Non-separable behavior, and Step noise).*
- **Conclusion:** While the Perceptron rule handles separable classification cleanly, the Delta rule and SGD extend gradient optimization reliably to non-separable and large-scale problems.

**6(a) Describe K-nearest Neighbor learning Algorithm for continues [continuous] valued target function. [12 Marks]**
- **Introduction:** $k$-NN is a lazy instance-based algorithm that can approximate continuous-valued functions $f: \mathbb{R}^n \rightarrow \mathbb{R}$ by averaging target values of nearby training examples.
- **Algorithm Steps:**
  1. **Training:** Store all training examples $\langle \mathbf{x}_i, f(\mathbf{x}_i)\rangle \in D$.
  2. **Query $\mathbf{x}_q$:** Compute Euclidean distance $d(\mathbf{x}_q, \mathbf{x}_i) = \sqrt{\sum_{r=1}^n (a_r(\mathbf{x}_q) - a_r(\mathbf{x}_i))^2}$ to every stored instance.
  3. Select the $k$ instances $\mathbf{x}_1, \dots, \mathbf{x}_k$ closest to $\mathbf{x}_q$.
  4. **Standard Prediction:** $\hat{f}(\mathbf{x}_q) \leftarrow \frac{\sum_{i=1}^k f(\mathbf{x}_i)}{k}$.
  5. **Distance-Weighted Refinement:** Weight closer neighbors more strongly using $w_i = \frac{1}{d(\mathbf{x}_q, \mathbf{x}_i)^2}$ (returning $f(\mathbf{x}_i)$ if $d=0$):
     $$\hat{f}(\mathbf{x}_q) \leftarrow \frac{\sum_{i=1}^k w_i f(\mathbf{x}_i)}{\sum_{i=1}^k w_i}$$
- **Worked Example:** Use Problem 9 from §10 (`(1,2)->10, (2,3)->14, (4,5)->20`, query `(2,2)` $\Rightarrow$ standard mean $14.67$, weighted $12.30$).
- **Advantages & Limitations:** Zero training time, adapts locally to complex curves; slow $O(mn)$ query time, sensitive to feature scaling and Curse of Dimensionality (irrelevant attributes).
- **Conclusion:** Continuous $k$-NN (especially distance-weighted) provides flexible non-parametric regression when local smoothness holds.

**Or**

**6(b) Compare and contrast Lazy Learning and easy [eager] learning. [12 Marks]**
*(Note in exam answer: treat "easy learning" as the standard term **Eager Learning**, matching `5305/3` Q6a.)* Define both paradigms, give clear examples ($k$-NN / Locally Weighted Regression vs. Decision Trees / MLP / Naive Bayes / SVM), explain local vs. global approximation, provide the 6-dimension comparison table (Training cost, Query cost, Memory, Generalization scope, Adaptability to new data, Computational tradeoffs), discuss hybrid approaches like RBF networks, and conclude.

---
### 12.3 Paper 3: `6333/6` — B.Tech. (AI&ML) V-Semester (CBCS)

#### Part A (5 × 2 = 10 Marks)

**1(a) Discuss the effects of overfitting and underfitting with examples. [2 Marks]**
- **Overfitting:** Model fits random noise in training data, causing very low training error but high test error (e.g., fitting a 15-degree polynomial to noisy quadratic data).
- **Underfitting:** Model is too simple to capture the underlying trend, causing high error on both training and test data (e.g., fitting a straight line to curved quadratic data).

**1(b) Define a binary classifier with an example. [2 Marks]**
A **binary classifier** is a supervised ML model that distinguishes between exactly two mutually exclusive classes (`Positive` vs. `Negative`, or `1` vs. `0`). *Example:* An email spam filter classifying messages as `Spam (1)` or `Not Spam (0)`, or a digit classifier distinguishing `"5"` from `"Not-5"`.

**1(c) Describe the purpose of a kernel in SVM. [2 Marks]**
A **kernel** $K(\mathbf{a}, \mathbf{b}) = \phi(\mathbf{a})^T \phi(\mathbf{b})$ allows an SVM to learn **non-linear decision boundaries** by implicitly computing dot products in a high-dimensional feature space directly from original inputs, **without** explicitly constructing or storing high-dimensional feature vectors $\phi(\mathbf{x})$ (the *Kernel Trick*).

**1(d) What is bagging, and how is it different from pasting? [2 Marks]**
Both **Bagging** and **Pasting** train multiple instances of the same base predictor on random subsets of the training set and aggregate predictions. The key difference is sampling strategy: **Bagging** (*Bootstrap Aggregating*) samples **with replacement** (`bootstrap=True`), whereas **Pasting** samples **without replacement** (`bootstrap=False`).

**1(e) Explain how logical computations can be performed using artificial neurons. [2 Marks]**
A Threshold Logic Unit (TLU / McCulloch-Pitts neuron) computes $y = \text{step}(\sum w_i x_i + b)$ with binary inputs $x_i \in \{0,1\}$:
- **AND:** $y = \text{step}(x_1 + x_2 - 1.5)$ (fires only if both $x_1=1, x_2=1$).
- **OR:** $y = \text{step}(x_1 + x_2 - 0.5)$ (fires if at least one input is $1$).
- **NOT:** $y = \text{step}(-x_1 + 0.5)$ (inhibitory weight flips $0 \leftrightarrow 1$).

---

#### Part B (5 × 12 = 60 Marks)

**2(a) Compare and contrast instance-based learning and model-based learning. How do algorithms like k-NN fit into instance-based learning? [12 Marks]**
- **Introduction:** ML models generalize to unseen data either by memorizing instances and measuring similarity (**instance-based**) or by fitting an explicit parameterized model (**model-based**).
- **Instance-Based Learning:** Stores training examples directly and generalizes to a new instance by comparing it against stored examples via a distance/similarity function (Euclidean, Manhattan, Cosine). Training is trivial; inference performs local comparison.
- **Model-Based Learning:** Builds an explicit mathematical model (e.g., $\hat{y} = \theta_0 + \theta_1 x_1$) by choosing a model family, defining a utility/cost function, and optimizing parameters via training data—then uses the fitted model to predict unseen points.
- **Comparison Table:** *(Training phase, Prediction phase, Data storage, Adaptability, Interpretability, Examples: $k$-NN/RBF vs. Linear Regression/SVM/MLP).*
- **How $k$-NN Fits Into Instance-Based Learning:**
  - $k$-NN embodies pure instance-based learning: it builds **no parametric equation** during training.
  - Given query $\mathbf{x}_q$, it computes distances $d(\mathbf{x}_q, \mathbf{x}_i)$ to all stored instances, retrieves the $k$ closest neighbors, and predicts majority class (classification) or average target (regression).
  - *Crucial practical point:* Distance depends on feature scales (requiring `StandardScaler`) and degrades in high dimensions (*Curse of Dimensionality*).
- **Conclusion:** Instance-based learners like $k$-NN excel at local, flexible boundaries with zero training delay, while model-based learners deliver fast inference and compact deployment.

**OR**

**2(b) Describe the different types of machine learning systems. What are the main challenges faced in machine learning? Discuss challenges such as data quality, model complexity. [12 Marks]**
- **Part 1 — Types of ML Systems (3 Axes):**
  1. *Supervision:* Supervised (Regression/Classification), Unsupervised (Clustering, PCA, Anomaly detection), Semi-Supervised, Reinforcement Learning.
  2. *Incremental Capability:* Batch (offline) vs. Online (incremental/out-of-core).
  3. *Generalization:* Instance-based vs. Model-based.
- **Part 2 — Main Challenges in ML:**
  1. **Insufficient Quantity of Training Data:** Algorithms need thousands/millions of samples to generalize reliably.
  2. **Nonrepresentative Training Data:** Sampling bias or small sample noise skews predictions.
  3. **Poor Data Quality:** Missing fields, outliers, noisy sensors, and erroneous labels must be cleaned/imputed before modeling.
  4. **Irrelevant Features:** Garbage features increase noise; requires feature selection and engineering.
  5. **Model Complexity — Overfitting (High Variance):** Model has excess degrees of freedom relative to dataset size, memorizing noise. *Fixes:* more data, simplify model, $L_1/L_2$ regularization, reduce noise.
  6. **Model Complexity — Underfitting (High Bias):** Model is too rigid to learn true relationships. *Fixes:* more expressive model, better features, relax regularization.
- **Conclusion:** Successful ML systems balance appropriate system architecture with rigorous data quality control and model-complexity regularization.

**3(a) Describe multi label classification and how it differs from multiclass classification. Provide an example where multi label classification might be more appropriate. [12 Marks]**
- **Introduction:** Classification extends beyond binary tasks into **multiclass** and **multilabel** paradigms depending on whether class labels are mutually exclusive.
- **Multiclass Classification:** Assigns **exactly one** label per instance from $K \ge 3$ mutually exclusive classes. Handled natively by Random Forest, Naive Bayes, or Softmax, or wrapped via **One-vs-Rest (OvR)** / **One-vs-One (OvO)** binary strategies. *Example:* Digit recognition (`0–9`), Iris species (`Setosa`, `Versicolor`, `Virginica`).
- **Multilabel Classification:** Outputs **multiple binary tags simultaneously** for a single instance; labels are **non-exclusive** (zero, one, or multiple classes may be `1` at the same time). Evaluated using macro/micro-averaged F1 or Hamming loss.
- **Detailed Example Where Multilabel Is Appropriate:**
  - *Face Recognition in Group Photos:* Suppose a classifier detects `[Alice, Bob, Charlie]`. A photo showing Alice and Charlie must output **`[1, 0, 1]`**—impossible under multiclass classification which forces only one winner!
  - *Other realistic examples:* News article topic tagging (`[Politics, Economy, Tech]`), movie genre tagging (`[Action, Sci-Fi]`), medical multi-symptom diagnosis.
- **Comparison Table:** *(Labels per sample, Mutual exclusivity, Output representation, Loss/Activation [Softmax vs. independent Sigmoids], Evaluation metrics).*
- **Conclusion:** Multilabel classification is essential whenever real-world objects simultaneously belong to multiple overlapping categories.

**OR**

**3(b) What are the key steps involved, and how is the decision boundary determined in a binary classification problem? What are the main performance metrics for classification models, and how do accuracy, precision, recall, and F1 score contribute to evaluating the model's performance? [12 Marks]**
- **Part 1 — Key Steps in Binary Classification:**
  1. Frame problem & binarize target ($y \in \{0, 1\}$).
  2. Stratified train/test split & preprocessing (imputation, feature scaling).
  3. Train binary classifier (e.g., Logistic Regression, SGDClassifier, Linear SVM).
  4. **Determining the Decision Boundary:** The classifier computes a linear/non-linear decision score $z(\mathbf{x}) = \mathbf{w}^T\mathbf{x} + b$ (or probability $\hat{p} = \sigma(z)$). The **decision boundary** is the hypersurface where $z(\mathbf{x}) = 0$ (equivalently $\hat{p} = 0.5$, or a custom threshold $\tau$). Instances with $z(\mathbf{x}) \ge \tau$ map to class `1`; others map to class `0`. Adjusting $\tau$ shifts the boundary to trade off Precision vs. Recall.
  5. Cross-validation & test evaluation.
- **Part 2 — Performance Metrics & Their Contributions:**
  - Define Confusion Matrix ($TP, FP, FN, TN$).
  - **Accuracy** $= \frac{TP+TN}{TP+FP+FN+TN}$: Overall correctness; unreliable on imbalanced datasets.
  - **Precision** $= \frac{TP}{TP+FP}$: Reliability of positive predictions (minimizes False Positives—critical for spam/safe-content filters).
  - **Recall** $= \frac{TP}{TP+FN}$: Coverage of actual positives (minimizes False Negatives—critical for cancer/fraud detection).
  - **F1-Score** $= \frac{2PR}{P+R}$: Harmonic mean balancing Precision and Recall into a single metric that stays low if either Precision or Recall collapses.
- **Conclusion:** Combining threshold-aware decision boundaries with Precision, Recall, and F1 prevents accuracy illusions and aligns evaluation with domain error costs.

**4(a) Describe online SVMs and how they differ from traditional batch SVMs. Explain the Gaussian Radial Basis Function (RBF) kernel in SVM, how it works? [12 Marks]**
- **Part 1 — Online SVMs vs. Traditional Batch SVMs:**
  - *Traditional Batch SVM:* Solves the dual convex Quadratic Programming (QP) problem over the entire training set at once ($O(m^2)$ to $O(m^3)$). Cannot update incrementally on arriving data.
  - *Online SVM:* Trains incrementally one instance or mini-batch at a time using **Stochastic Gradient Descent** on the primal hinge-loss objective $J(\mathbf{w}, b) = \frac{1}{2}\mathbf{w}^T\mathbf{w} + C\sum \max(0, 1 - t^{(i)}(\mathbf{w}^T\mathbf{x}^{(i)} + b))$ (or bounded-SV kernel methods like LASVM). Scales in $O(m)$ time, supports streaming and out-of-core datasets.
  - Include **Batch SVM vs. Online SVM Comparison Table** (from Unit IV §7.4.L).
- **Part 2 — Gaussian RBF Kernel in SVM:**
  - Formula: $K(\mathbf{a}, \mathbf{b}) = \exp\left(-\gamma \|\mathbf{a} - \mathbf{b}\|^2\right)$, $\gamma > 0$.
  - *How It Works:* Measures radial similarity between input $\mathbf{a}$ and landmark/support vector $\mathbf{b}$ on a bell-shaped Gaussian curve in $(0, 1]$. Implicitly maps data into an **infinite-dimensional** feature space without computing $\phi(\mathbf{x})$ explicitly, letting a linear hyperplane in that space carve smooth, non-linear boundaries in original space.
  - *Role of Hyperparameter $\gamma$:* Acts as regularization—small $\gamma$ produces a wide bell and smooth boundary (risk of underfitting); large $\gamma$ produces narrow spikes around individual points and complex wiggly boundaries (risk of overfitting).
- **Conclusion:** Online SVMs scale linear margin optimization to streaming big data, while the Gaussian RBF kernel gives batch SVMs powerful non-linear expressivity.

**OR**

**4(b) Explain how quadratic programming is used in training SVM. What is the optimization problem that SVM solves, and how does quadratic programming help find the optimal hyper plane? [12 Marks]**
- **Introduction:** SVM aims to find the **Large Margin Classifier**—the separating hyperplane $\mathbf{w}^T\mathbf{x} + b = 0$ maximizing the distance ($\frac{2}{\|\mathbf{w}\|_2}$) to the nearest training points of each class (*Support Vectors*).
- **The Optimization Problem:**
  - *Hard-Margin Primal:*
    $$\min_{\mathbf{w}, b} \frac{1}{2} \mathbf{w}^T \mathbf{w} \quad \text{subject to} \quad t^{(i)}(\mathbf{w}^T \mathbf{x}^{(i)} + b) \ge 1 \quad (i = 1, \dots, m)$$
    (Minimizing $\frac{1}{2}\mathbf{w}^T\mathbf{w}$ maximizes margin $\frac{2}{\|\mathbf{w}\|}$ while remaining differentiable).
  - *Soft-Margin Primal (for non-separable data / outliers):*
    $$\min_{\mathbf{w}, b, \boldsymbol{\zeta}} \frac{1}{2} \mathbf{w}^T \mathbf{w} + C \sum_{i=1}^m \zeta^{(i)} \quad \text{s.t.} \quad t^{(i)}(\mathbf{w}^T \mathbf{x}^{(i)} + b) \ge 1 - \zeta^{(i)},\; \zeta^{(i)} \ge 0$$
- **How Quadratic Programming (QP) Finds the Optimal Hyperplane:**
  1. Standard QP form: $\min_{\mathbf{p}} \frac{1}{2}\mathbf{p}^T\mathbf{H}\mathbf{p} + \mathbf{f}^T\mathbf{p}$ subject to $\mathbf{A}\mathbf{p} \le \mathbf{b}$.
  2. Because the objective $\frac{1}{2}\mathbf{w}^T\mathbf{w}$ is **convex quadratic** ($\mathbf{H}$ positive semidefinite) and all margin constraints are **linear inequalities**, QP solvers are mathematically guaranteed to find the **unique global minimum** (zero risk of local minima!).
  3. Converting to the **Lagrangian Dual QP** optimizes $\alpha^{(i)} \ge 0$ over dot products $(\mathbf{x}^{(i)})^T\mathbf{x}^{(j)}$, identifying support vectors ($\alpha^{(i)} > 0$), recovering $\hat{\mathbf{w}} = \sum_{i=1}^m \hat{\alpha}^{(i)} t^{(i)} \mathbf{x}^{(i)}$ and $\hat{b}$, and directly enabling the Kernel Trick.
- **Conclusion:** Formulating maximum-margin separation as a convex QP problem guarantees a unique, mathematically optimal hyperplane and naturally unlocks non-linear kernels via duality.

**5(a) Implement a bagging model using Scikit-learn to predict house prices, detailing the steps involved in data preparation, model training, and evaluation. [12 Marks]**
- **Introduction:** Bagging (*Bootstrap Aggregating*) reduces variance in high-variance models like `DecisionTreeRegressor` by averaging predictions across multiple trees trained on bootstrap samples.
- **Step 1 — Data Preparation:** Load `fetch_california_housing` (or CSV housing dataset), separate features `X` and target `y`, split into `train` (80%) and `test` (20%) via `train_test_split`, handle missing values (`SimpleImputer(strategy="median")`) and optional scaling inside a Scikit-learn `Pipeline`.
- **Step 2 — Model Training:** Configure `BaggingRegressor` wrapping `DecisionTreeRegressor` with `n_estimators=100`, `max_samples=0.8`, `bootstrap=True`, `oob_score=True`, `n_jobs=-1`, and call `.fit(X_train_prep, y_train)`.
- **Step 3 — Model Evaluation:** Inspect out-of-bag validation score (`oob_score_`), predict on `X_test_prep`, and compute **RMSE**, **MAE**, and **$R^2$ score**.
- **Complete Code:** *(Provide the exact verified code from §11.1 with inline comments and explanation of each stage.)*
- **Conclusion:** Wrapping unpruned decision trees in `BaggingRegressor` substantially lowers prediction variance and yields accurate, well-generalized house price forecasts.

**OR**

**5(b) Explain how a decision tree is trained using the CART (Classification and Regression Trees) algorithm. [12 Marks]**
- **Introduction:** CART is a greedy, recursive binary splitting algorithm used by Scikit-learn's `DecisionTreeClassifier` and `DecisionTreeRegressor`.
- **Step-by-Step Training Mechanism:**
  1. At the current node with $m$ training instances, search over all features $k$ and all possible split thresholds $t_k$ to divide data into $S_{\text{left}} (x_k \le t_k)$ and $S_{\text{right}} (x_k > t_k)$.
  2. **Classification Cost Function (Gini Impurity):**
     $$G_i = 1 - \sum_{c=1}^{K} p_{i,c}^2, \qquad J(k, t_k) = \frac{m_{\text{left}}}{m} G_{\text{left}} + \frac{m_{\text{right}}}{m} G_{\text{right}}$$
  3. **Regression Cost Function (MSE):**
     $$\text{MSE}_{\text{node}} = \frac{1}{m_{\text{node}}} \sum_{i \in \text{node}} (\hat{y}_{\text{node}} - y^{(i)})^2, \qquad J(k, t_k) = \frac{m_{\text{left}}}{m} \text{MSE}_{\text{left}} + \frac{m_{\text{right}}}{m} \text{MSE}_{\text{right}}$$
     where $\hat{y}_{\text{node}} = \frac{1}{m_{\text{node}}}\sum_{i \in \text{node}} y^{(i)}$.
  4. Select $(k^*, t_{k^*})$ minimizing $J(k, t_k)$ and split recursively.
  5. **Stopping & Regularization:** Halt when a node is pure, `max_depth` is reached, or `min_samples_split` / `min_samples_leaf` prevents further splitting (preventing overfitting).
- **Worked Gini Calculation:** Include Problem 3 from §10 ($G_{\text{parent}}=0.48 \to J_{\text{split}}=0.40$).
- **Complexity & Limitations:** Greedy local splits take $O(n m \log_2 m)$ time (finding globally optimal trees is NP-complete); high variance unless regularized or bagged.
- **Conclusion:** CART provides a unified binary-splitting framework for both classification and regression through greedy impurity or MSE minimization.

**6(a) Compare dimensionality reduction using projection methods with manifold learning. Discuss the role of the activation function in Multi-Layer Perceptrons (MLPs) and its significance in model performance and learning. [12 Marks]**
- **Part 1 — Projection Methods vs. Manifold Learning (6 Marks):**
  - *Projection Methods (e.g., PCA):* Assume data lies close to a flat linear lower-dimensional subspace and project points orthogonally onto principal axes maximizing variance ($\mathbf{X}_{d\text{-proj}} = \mathbf{XW}_d$). Fast, supports easy `.transform()` for new data, but fails on twisted non-linear data (squashes Swiss Roll layers).
  - *Manifold Learning (e.g., LLE, Isomap, t-SNE):* Assumes data lies on a curved $d$-dimensional manifold in higher-dimensional space (*Manifold Hypothesis*) and preserves local neighborhoods or geodesic distances to unroll non-linear structures cleanly.
  - Include Comparison Table (Unit VI Table 2).
- **Part 2 — Role & Significance of Activation Functions in MLPs (6 Marks):**
  1. *Breaking Linearity:* Without non-linear activations, any multi-layer linear network collapses to a single linear matrix $W_L \cdots W_1 \mathbf{x}$, unable to solve non-linear tasks like XOR.
  2. *Enabling Backpropagation:* Smooth differentiable activations (Sigmoid, Tanh, ReLU) replace discontinuous step functions so gradients flow during training.
  3. *Learning Dynamics & Performance:* Sigmoid/Tanh saturate at extremes causing **vanishing gradients** in deep networks; **ReLU** ($\max(0,z)$) keeps gradient $=1$ for $z>0$, accelerating convergence and improving deep MLP performance; **Softmax** converts output logits to multiclass probabilities.
- **Conclusion:** Choosing projection vs. manifold reduction depends on data linearity, just as choosing non-saturating non-linear activation functions unlocks deep representation learning in MLPs.

**OR**

**6(b) Explain how k-means clustering works. Provide an example illustrating how data points are grouped into clusters and how centroids are updated during the process. Compare agglomerative and divisive hierarchical clustering. [12 Marks]**
- **Part 1 — How k-Means Clustering Works (4 Marks):**
  1. Specify $k$ and initialize $k$ centroids $\boldsymbol{\mu}_1, \dots, \boldsymbol{\mu}_k$ (randomly or via k-Means++).
  2. **Assignment Step:** Assign each point $\mathbf{x}^{(i)}$ to nearest centroid $\arg\min_j \|\mathbf{x}^{(i)} - \boldsymbol{\mu}_j\|$.
  3. **Update Step:** Recompute each centroid $\boldsymbol{\mu}_j = \frac{1}{|C_j|}\sum_{\mathbf{x}^{(i)} \in C_j} \mathbf{x}^{(i)}$.
  4. Repeat Steps 2–3 until assignments stabilize (minimizing Inertia $\sum_j \sum_{\mathbf{x}\in C_j}\|\mathbf{x}-\boldsymbol{\mu}_j\|^2$).
- **Part 2 — Worked Clustering & Centroid Update Example (4 Marks):**
  *(Present full numerical trace of Problem 11 from §10: $A(1,1), B(2,1), C(4,3), D(5,4)$ converging to $\boldsymbol{\mu}_1=(1.5, 1.0)$ for $\{A,B\}$ and $\boldsymbol{\mu}_2=(4.5, 3.5)$ for $\{C,D\}$.)*
- **Part 3 — Agglomerative vs. Divisive Hierarchical Clustering (4 Marks):**
  - *Agglomerative (Bottom-Up):* Starts with $m$ individual singleton clusters and merges closest pairs (using Single, Complete, Average, or Ward linkage) up to 1 root cluster.
  - *Divisive (Top-Down):* Starts with 1 global cluster and recursively splits heterogeneous clusters down to singletons.
  - Include Unit VI Table 3 comparison & dendrogram sketch.
- **Conclusion:** $k$-Means excels at fast flat partitioning when $k$ is known, whereas hierarchical clustering captures multi-scale nested structures via bottom-up merging or top-down splitting.

---

### 12.4 Paper 4: `6454/1` — B.Tech. (Data Science) VI-Semester (CBCS)

#### Part A (5 × 2 = 10 Marks)

**1(a) Define Batch Learning and Online Learning. [2 Marks]**
- **Batch Learning:** The model is trained offline using the entire dataset at once; updating it requires full retraining from scratch.
- **Online Learning:** The model learns incrementally by processing data sequentially (instance-by-instance or in mini-batches), adapting dynamically to new data.

**1(b) Define Overfitting. [2 Marks]**
**Overfitting** occurs when a model becomes overly complex relative to the amount and noisiness of the training data, fitting random noise instead of the true underlying pattern—resulting in very low training error but poor generalization on unseen test data.

**1(c) What is the role of Entropy in Decision Trees? [2 Marks]**
**Entropy** quantifies the impurity or disorder of class labels in a dataset node ($E(S) = -\sum p_i \log_2 p_i$). Decision trees (ID3) use Entropy to compute **Information Gain**, choosing at each step the attribute split that produces the purest child nodes (greatest entropy reduction).

**1(d) State the function of a Kernel in SVM. [2 Marks]**
A **Kernel** in SVM computes the dot product of two input vectors in an implicit high-dimensional feature space ($K(\mathbf{a},\mathbf{b}) = \phi(\mathbf{a})^T\phi(\mathbf{b})$), enabling SVMs to find non-linear decision boundaries without explicitly transforming the data.

**1(e) Mention one application of Dimensionality Reduction. [2 Marks]**
**Data visualization** (projecting high-dimensional datasets down to 2D or 3D using PCA or t-SNE so humans can inspect clusters) — or **training speedup / image compression** (e.g., compressing MNIST 784 features to 154 principal components while preserving 95% variance).

---

#### Part B (5 × 12 = 60 Marks)

**2(a) Describe various applications of Machine Learning across domains. [12 Marks]**
*(Same core question as `5305/5` Q2(b).)* Detail 6–8 domains (Healthcare, Finance, NLP, Computer Vision/Autonomous Driving, E-Commerce/Recommendations, Cybersecurity/Predictive Maintenance) with input features, ML problem types, algorithms, and summary table.

**Or**

**2(b) Analyze the convergence behavior of Gradient Descent based on learning rate. [12 Marks]**
- **Introduction:** Gradient Descent updates parameters via $\boldsymbol{\theta}^{(\text{next})} = \boldsymbol{\theta} - \eta \nabla_{\boldsymbol{\theta}} J(\boldsymbol{\theta})$, where the **learning rate $\eta$** is the single most critical hyperparameter governing convergence.
- **Three Regimes of Learning Rate $\eta$:**
  1. **Too Small ($\eta \ll \eta_{\text{opt}}$):** Steps are minuscule; cost decreases monotonically but takes an excessive number of iterations, risking timeout before reaching the optimum.
  2. **Optimal ($\eta \approx \eta_{\text{opt}}$):** Smooth, steady descent directly toward the global minimum (for convex MSE) in minimal iterations.
  3. **Too Large ($\eta > \eta_{\text{max}}$):** Steps jump completely across the valley, overshooting the minimum; cost oscillates wildly and **diverges** ($J(\boldsymbol{\theta}) \to \infty$).
- **Interaction with Feature Scales & Cost Topology:**
  - Unscaled features create narrow elongated bowls where GD zigzags perpendicular to the valley; `StandardScaler` creates spherical contours for rapid convergence.
  - Non-convex loss surfaces (MLPs) contain local minima and plateaus; **learning schedules** (decaying $\eta$ over epochs) help SGD settle precisely without bouncing.
- **Diagram:** Include the 3-panel Learning Rate Convergence diagram (Too Small / Optimal / Too Large) from Unit II §7.2.H.
- **Conclusion:** Tuning $\eta$ via grid search/learning curves alongside feature scaling and learning-rate schedules ensures stable, rapid convergence.

**3(a) Explain K-Nearest Neighbors algorithm with advantages and limitations. [12 Marks]**
- **Introduction & Working Principle:** Non-parametric, lazy, instance-based algorithm predicting discrete classes (majority vote) or continuous values (mean/weighted mean) from the $k$ closest training neighbors using Euclidean distance $d(\mathbf{x}_q, \mathbf{x}_i) = \sqrt{\sum (x_{qr} - x_{ir})^2}$.
- **Algorithm Steps & Role of $k$:** Too small $k$ ($k=1$) overfits noise (high variance); too large $k$ oversmooths boundaries (high bias); use odd $k$ in binary classification to avoid ties and cross-validate $k$.
- **Worked Numerical Example:** Show classification/regression calculation (Problem 9 from §10).
- **Advantages:** Simple and intuitive; zero training time; naturally handles non-linear/multi-class boundaries; adapts trivially to new data.
- **Limitations:** Slow $O(mn)$ prediction time; high memory footprint storing all instances; sensitive to feature scaling (`StandardScaler` mandatory); severely degraded by **Curse of Dimensionality** and irrelevant features.
- **Conclusion:** $k$-NN is an effective, assumption-free baseline for low-dimensional, well-scaled datasets when query latency is acceptable.

**Or**

**3(b) How is Information Gain calculated in the ID3 algorithm? [12 Marks]**
- **Introduction:** Explain ID3's greedy top-down tree construction and why an impurity reduction metric is needed to pick the best splitting attribute at each node.
- **Mathematical Formulation:**
  1. **Entropy:** $E(S) = -\sum_{i=1}^c p_i \log_2 p_i$ (explain $p_i$, pure node $E=0$, max uncertainty $E=1$ for binary 50–50).
  2. **Information Gain:** $\text{Gain}(S, A) = E(S) - \sum_{v \in \text{Values}(A)} \frac{|S_v|}{|S|} E(S_v)$ (explain weighted child entropy).
- **Step-by-Step Procedure & Complete Worked Example (*PlayTennis*):** Include the full calculation from Problem 2 (§10) showing $E(S)=0.9403$, $\text{Gain}(\text{Outlook})=0.2467$, $\text{Gain}(\text{Humidity})=0.1518$, $\text{Gain}(\text{Wind})=0.0481 \Rightarrow$ root = `Outlook`.
- **Note on Gain Bias:** Mention Information Gain's bias toward attributes with many distinct values and Gain Ratio fix.
- **Conclusion:** Information Gain guides ID3 to place the most discriminative attributes near the root, producing compact trees.

**4(a) Given a cost function for Linear Regression, derive the Gradient Descent steps. [12 Marks]**
- **Introduction:** State Linear Regression hypothesis $h_\theta(\mathbf{x}) = \boldsymbol{\theta}^T\mathbf{x} = \theta_0 + \sum_{j=1}^n \theta_j x_j$ (with $x_0=1$) and MSE cost function $J(\boldsymbol{\theta}) = \frac{1}{2m}\sum_{i=1}^m (h_\theta(\mathbf{x}^{(i)}) - y^{(i)})^2$.
- **Full Step-by-Step Partial Derivative Derivation:** Show chain rule step-by-step for $\frac{\partial J}{\partial \theta_0}$ and $\frac{\partial J}{\partial \theta_j}$, arriving at:
  $$\frac{\partial J(\boldsymbol{\theta})}{\partial \theta_j} = \frac{1}{m}\sum_{i=1}^{m} \left(h_\theta(\mathbf{x}^{(i)}) - y^{(i)}\right) x_j^{(i)}$$
  and simultaneous update rule $\theta_j := \theta_j - \alpha \frac{1}{m}\sum_{i=1}^{m} (h_\theta(\mathbf{x}^{(i)}) - y^{(i)}) x_j^{(i)}$, plus vectorized form $\boldsymbol{\theta}^{(\text{next})} = \boldsymbol{\theta} - \eta \frac{2}{m}\mathbf{X}^T(\mathbf{X}\boldsymbol{\theta}-\mathbf{y})$ (using $\frac{1}{m}$ MSE).
- **Worked Numerical Iteration:** Include Problem 1 (§10) showing one complete update step reducing cost from $20.5$ to $0.5644$.
- **Conclusion:** Because MSE for Linear Regression is strictly convex, Gradient Descent steps derived from its partial derivatives converge reliably to the unique global minimum.

**Or**

**4(b) Explain evaluation metrics: Precision, Recall, F1-score, and ROC Curve in detail. [12 Marks]**
- **Introduction & Confusion Matrix:** Why accuracy fails on imbalanced classes; define $TP, FP, FN, TN$ in a $2 \times 2$ matrix.
- **Detailed Metrics:**
  1. **Precision:** $\frac{TP}{TP+FP}$ — accuracy of positive predictions; use when FP cost is high (spam filter).
  2. **Recall (Sensitivity / TPR):** $\frac{TP}{TP+FN}$ — proportion of actual positives captured; use when FN cost is high (cancer diagnosis).
  3. **Precision/Recall Tradeoff:** Changing decision threshold moves Precision and Recall in opposite directions.
  4. **F1-Score:** $\frac{2PR}{P+R} = \frac{2TP}{2TP+FP+FN}$ — harmonic mean penalizing imbalance between P and R.
  5. **ROC Curve & AUC:** Plots **TPR (Recall)** vs. **FPR ($\frac{FP}{FP+TN}$)** across all thresholds; sketch ROC curve showing Random ($\text{AUC}=0.5$) vs. Ideal ($\text{AUC}=1.0$), and note when PR curves are preferred (very rare positive class).
- **Worked Numerical Example:** Include Problem 6 (§10) computing Precision ($0.80$), Recall ($0.6667$), F1 ($0.7273$), and FPR ($0.25$).
- **Conclusion:** Evaluating Precision, Recall, F1, and ROC-AUC provides a complete diagnostic profile across threshold choices and class imbalances.

**5(a) Explain how the Kernel Trick allows SVM to handle non-linear data. [12 Marks]**
- **Introduction:** Real datasets are often non-linearly separable in original coordinates (e.g., concentric circles or XOR).
- **Explicit Feature Mapping vs. Computational Bottleneck:** Mapping $\mathbf{x} \mapsto \phi(\mathbf{x})$ (e.g., adding polynomial combinations) into higher dimensions can make classes linearly separable, but high-degree or infinite-dimensional mappings explode memory and compute time.
- **Mathematical Mechanism of the Kernel Trick:**
  - In the Lagrangian Dual SVM optimization, training vectors appear **only as dot products** $\phi(\mathbf{x}^{(i)})^T\phi(\mathbf{x}^{(j)})$.
  - A **Kernel** $K(\mathbf{a}, \mathbf{b}) = \phi(\mathbf{a})^T\phi(\mathbf{b})$ computes the high-dimensional dot product directly in input space without ever computing $\phi(\mathbf{x})$!
  - Illustrate with degree-2 polynomial example: $K(\mathbf{a},\mathbf{b}) = (\mathbf{a}^T\mathbf{b})^2 = (a_1 b_1 + a_2 b_2)^2 = \phi(\mathbf{a})^T\phi(\mathbf{b})$ for $\phi(\mathbf{x}) = (x_1^2, \sqrt{2}x_1 x_2, x_2^2)^T$.
- **Common Kernels:** Linear, Polynomial $(\gamma\mathbf{a}^T\mathbf{b} + r)^d$, Gaussian RBF $\exp(-\gamma\|\mathbf{a}-\mathbf{b}\|^2)$, Sigmoid.
- **Advantages & Limitations:** Handles complex curved boundaries efficiently; requires tuning $C$ and $\gamma$ (or $d$) and scales poorly on huge $m$ in batch mode.
- **Conclusion:** The Kernel Trick grants SVMs infinite-dimensional expressive power at input-space computational cost.

**Or**

**5(b) What is the architecture of a Multilayer Perceptron (MLP)? How is it trained using Backpropagation? [12 Marks]**
- **Part 1 — MLP Architecture:** Input layer $\rightarrow$ 1 or more Hidden layers (dense connections + bias + non-linear activation functions like ReLU/Sigmoid/Tanh) $\rightarrow$ Output layer (Linear for regression, Sigmoid for binary, Softmax for multiclass). Draw architecture diagram. Explain universal approximation property and role of non-linear activations.
- **Part 2 — Training Using Backpropagation:** Explain Forward Pass, Loss calculation, Backward Pass via Chain Rule ($\delta_k = o_k(1-o_k)(t_k - o_k)$, $\delta_h = o_h(1-o_h)\sum_k w_{kh}\delta_k$), and Gradient Descent weight update ($w_{ji} \leftarrow w_{ji} + \eta\delta_j x_{ji}$), plus Worked Problem 8 (§10).
- **Conclusion:** Combining layered non-linear MLPs with backpropagation enables automatic hierarchical feature learning across complex non-linear problems.

**6(a) Differentiate between Bagging and Boosting with examples. [12 Marks]**
- **Introduction:** Define Ensemble Learning and explain why combining weak/unstable models improves generalization.
- **Bagging (Bootstrap Aggregating):** Trains base learners independently in **parallel** on bootstrap samples (with replacement), aggregating via vote/average. Primarily reduces **variance**. *Examples:* Bagged Decision Trees, **Random Forest** (adds random feature subsampling).
- **Boosting:** Trains weak learners **sequentially**, where each model focuses on previous misclassifications or residual errors. Primarily reduces **bias**. *Examples:* **AdaBoost** (reweights misclassified samples), **Gradient Boosting / XGBoost** (fits residual errors).
- **Detailed Comparison Table:** *(Include Unit VI Table 1: Training order, Sampling/weighting, Bias vs. Variance focus, Noise sensitivity, Aggregation, Examples).*
- **Conclusion:** Use Bagging/Random Forest to stabilize high-variance overfitting models, and Boosting to squeeze maximum accuracy out of high-bias weak learners.

**Or**

**6(b) Evaluate the benefits and limitations of Dimensionality Reduction in real-world sharing? [12 Marks]**
*(Note: Preserving exact paper wording `"real-world sharing?"`, which may mean real-world scenarios/applications or collaborative data sharing across systems/organizations—both are covered cleanly.)*
- **Introduction:** Dimensionality Reduction (via Projection like PCA or Manifold learning like LLE/t-SNE) transforms $n$-dimensional data into $d \ll n$ compact features.
- **Benefits in Real-World Scenarios & Data Sharing:**
  1. *Reduced Storage & Transmission Bandwidth:* Crucial when sharing large high-dimensional datasets (images, genomics, IoT logs) across networks or cloud pipelines.
  2. *Faster Training & Lower Compute:* Downstream models train much faster on compressed features.
  3. *Noise & Redundancy Removal:* Eliminates collinear/irrelevant features, reducing overfitting.
  4. *Privacy / Obfuscation in Data Sharing:* Sharing PCA projections or learned embeddings avoids exposing raw personally identifiable attributes directly.
  5. *2D/3D Visualization:* Lets teams visually inspect shared clusters and anomalies.
- **Limitations in Real-World Scenarios & Data Sharing:**
  1. *Information Loss:* Dropping trailing components discards variance, potentially reducing predictive accuracy.
  2. *Loss of Feature Interpretability:* Shared principal components are linear combinations of original columns, making domain auditing/compliance harder.
  3. *Shared Transformation Dependency:* Consumers receiving reduced data cannot process new unseen test samples without also receiving the exact fitted transformer ($\mathbf{W}_d$, scaler).
  4. *Computational Cost & Non-linear Distortion:* Large SVD/t-SNE runs are heavy; PCA misses curved manifolds while t-SNE distorts global cluster distances.
- **Conclusion:** Dimensionality reduction delivers major efficiency, compression, and visualization wins in real-world pipelines and shared workflows, provided information loss and interpretability tradeoffs are managed carefully.

---
## 13. Custom Question Paper Analysis

**Transparency Statement:** Upon exhaustive inspection of all 7 PDF files in the workspace, **no custom question papers, internal exam papers, or model papers were present**—all 4 unique PDFs (`5305/3`, `5305/5`, `6333/6`, `6454/1`) are official CBCS University Semester Question Papers.

### Cross-Track Overlap & Extrapolated Examination Insights
Comparing Track A (`5305/3`, `5305/5`) against Track B (`6333/6`, `6454/1`) highlights clear patterns for likely practice focus:
1. **Universal Core Across All Branches:** Every single paper tests **Decision Trees**, **k-Nearest Neighbors**, and **Artificial Neural Networks / Backpropagation**.
2. **Numerical / Derivation Hotspots:** Look for **Entropy & Information Gain** (`PlayTennis`), **Linear Regression Gradient Descent derivation**, **Naive Bayes probability calculation**, **Precision/Recall/F1**, and **k-Means centroid updates**.
3. **2-Mark Concept Pairs Likely to Rotate:** Since `5305/5` asked *EM two steps*, *Residual*, and *Estimating training values*, while `6333/6` & `6454/1` asked *Overfitting/Underfitting*, *Bagging vs. Pasting*, *Kernel purpose*, and *Batch vs. Online*, any adjacent concept (e.g., *Confusion Matrix*, *Curse of Dimensionality*, *Soft vs. Hard Margin SVM*, *Gain Ratio*, *Support Vectors*, *Silhouette Score*) is a prime candidate for 2-mark Part A or 12-mark sub-parts.

> **Important Distinction:** All questions in Sections 14, 15, and 16 below are **newly generated practice questions**, NOT historical university previous-year questions.

---

## 14. Short-Answer Question Bank

*(Generated Practice — 2 Marks Each)*

1. **[Practice] Define a well-posed learning problem with an example.**
   A learning problem is well-posed if Task $T$, Performance measure $P$, and Training experience $E$ are clearly defined. *Example:* Checkers: $T=$ playing checkers, $P=$ % games won in world tournament, $E=$ self-play games.
2. **[Practice] Differentiate between Bias and Variance.**
   **Bias** is error from overly simple model assumptions (causing underfitting); **Variance** is error from excessive sensitivity to training set fluctuations (causing overfitting).
3. **[Practice] What is the Curse of Dimensionality?**
   In high-dimensional spaces, data becomes sparse, pairwise distances between points converge and grow large, and the amount of data needed to generalize reliably grows exponentially—degrading distance-based algorithms like $k$-NN.
4. **[Practice] What is Gain Ratio and why is it used over Information Gain?**
   $\text{GainRatio}(S,A) = \frac{\text{Gain}(S,A)}{\text{SplitInfo}(S,A)}$. It penalizes attributes with many distinct values (like `Date` or `ID`), correcting Information Gain's bias toward broad splits.
5. **[Practice] Distinguish between Pre-pruning and Post-pruning in Decision Trees.**
   **Pre-pruning** stops tree growth early during construction (e.g., `max_depth`), whereas **Post-pruning** grows the full tree first and trims branches that fail to improve validation accuracy.
6. **[Practice] Define Support Vectors and Margin in SVM.**
   **Support Vectors** are the training instances lying on or inside the margin boundary ($\alpha^{(i)} > 0$) that fully determine the separating hyperplane; **Margin** is the perpendicular width ($\frac{2}{\|\mathbf{w}\|_2}$) between the closest opposing class boundaries.
7. **[Practice] What is the role of hyperparameter $C$ in Soft-Margin SVM?**
   $C$ controls the tradeoff between maximizing margin width and minimizing margin violations: small $C$ allows wider margins with more violations (stronger regularization), while large $C$ enforces fewer margin errors (risk of overfitting).
8. **[Practice] Why does Naive Bayes use Laplace ($m$-estimate) smoothing?**
   To prevent zero-probability collapse when an attribute value never appears alongside a class in training data, by adding a small pseudocount: $\hat{P}(a_i|v_j) = \frac{n_c + mp}{n + m}$.
9. **[Practice] State the difference between Hard Margin and Soft Margin SVM.**
   **Hard Margin** requires strictly linearly separable data with zero margin violations; **Soft Margin** introduces slack variables $\zeta^{(i)} \ge 0$ to tolerate overlapping classes and outliers.
10. **[Practice] What is Out-of-Bag (OOB) evaluation in Bagging?**
    Because bootstrap sampling with replacement leaves ~37% of training instances out of each predictor's sample, those unused OOB instances serve as a built-in validation set to estimate generalization error without a separate holdout split.
11. **[Practice] Define Inertia and Silhouette Score in $k$-Means Clustering.**
    **Inertia** is the within-cluster sum of squared distances between points and their assigned centroids; **Silhouette Score** ($s = \frac{b-a}{\max(a,b)} \in [-1, +1]$) measures how well-separated clusters are by comparing intra-cluster distance $a$ to nearest-cluster distance $b$.
12. **[Practice] Why is feature scaling essential for $k$-NN, SVM, and Gradient Descent, yet unnecessary for Decision Trees?**
    $k$-NN, SVM, and GD rely on Euclidean distances or isotropic gradient steps sensitive to feature magnitudes; Decision Trees test one feature threshold at a time independently of scale.

---

## 15. Long-Answer Question Bank

*(Generated Practice — 12 Marks Each)*

1. **[Practice — Track A/B] Explain the Bias-Variance Tradeoff and Regularization techniques (Ridge $L_2$, Lasso $L_1$, Early Stopping) to prevent overfitting.**
   *Key points to write:* Define Bias, Variance, Irreducible Error ($\text{Error} = \text{Bias}^2 + \text{Variance} + \sigma^2$); draw U-shaped test error vs. complexity curve; explain Ridge ($J + \alpha\sum\theta_j^2$, shrinks weights smoothly), Lasso ($J + \alpha\sum|\theta_j|$, performs sparse feature selection), and Early Stopping (halt GD when validation error starts rising).
2. **[Practice — Track A] Explain Bayesian Belief Networks (BBNs), Conditional Independence, and the Expectation-Maximization (EM) algorithm with a Gaussian Mixture example.**
   *Key points to write:* BBN DAG structure + CPTs + joint factorization $\prod P(Y_i|\text{Parents}(Y_i))$; EM motivation (unknown latent cluster labels $z_{ij}$); E-step (computing expected $z_{ij}$ given current means $\mu_j$) and M-step (recomputing $\mu_j$ weighted by $E[z_{ij}]$); monotonic convergence guarantee.
3. **[Practice — Track B] Explain Logistic Regression for binary classification, its Log-Loss cost function, and how Precision-Recall tradeoff & ROC curves guide threshold selection.**
   *Key points to write:* Logistic hypothesis $\hat{p} = \sigma(\boldsymbol{\theta}^T\mathbf{x})$; binary cross-entropy loss $J(\boldsymbol{\theta}) = -\frac{1}{m}\sum [y\log\hat{p} + (1-y)\log(1-\hat{p})]$; gradient formula; decision boundary $\boldsymbol{\theta}^T\mathbf{x} = 0$; P/R tradeoff vs. threshold $\tau$; ROC curve (TPR vs. FPR) and AUC.
4. **[Practice — Track B] Explain Principal Component Analysis (PCA) step by step, including Explained Variance Ratio and how to choose the optimal number of dimensions $d$.**
   *Key points to write:* Variance preservation objective; mean-centering; SVD / covariance eigenvectors; projecting $\mathbf{X}_{d\text{-proj}} = \mathbf{XW}_d$; Explained Variance Ratio; selecting $d$ to retain $\ge 95\%$ variance; MNIST compression example ($784 \to 154$).
5. **[Practice — Track B] Explain Random Forests and Gradient Boosted Decision Trees (GBDT), comparing how each reduces generalization error.**
   *Key points to write:* Random Forest = Bagging + random feature splits (`max_features`), feature importance, variance reduction; GBDT = sequential residual fitting ($y - \hat{y}_m$), shrinkage (`learning_rate`), early stopping, bias reduction.
6. **[Practice — Track A/B Numerical] Solve a complete 14-row ID3 tree construction + Naive Bayes classification + Confusion Matrix & $k$-Means iteration set.** *(Practice using Problems 2, 5, 6, and 11 in §10.)*

---

## 16. Model Examination Papers

> **Notice:** These are **newly generated mock papers** modeled strictly on the observed CBCS pattern (`Time: 3 Hours`, `Max Marks: 70`, `Part A: 5 × 2 = 10`, `Part B: 5 × 12 = 60` with `(a) OR (b)`).

### 16.1 Model Paper 1 (Track A: B.Tech. CSE Pattern — Based on `5305/3` & `5305/5`)

**Time: 3 Hours | Max. Marks: 70 | Answer all questions**

#### Part – A (Marks: 5 × 2 = 10)
1. a) Define a well-posed learning problem in Machine Learning.
   b) State the rule for estimating intermediate training values in a game-learning system.
   c) Differentiate between Preference Bias and Restriction Bias in Decision Trees.
   d) List the two steps of the EM algorithm and state what it optimizes.
   e) Define Residual in regression / instance-based learning.

#### Part – B (Marks: 5 × 12 = 60)
2. a) Explain the 5 stages of designing a learning system with the Checkers example and draw its 4-module architecture.
   **OR**
   b) Classify Machine Learning systems based on supervision, incremental learning, and generalization with suitable examples.
3. a) Explain the ID3 Decision Tree learning algorithm. Given $E([9+,5-])=0.9403$, calculate $\text{Gain}(S, \text{Outlook})$ and show how the root node is selected.
   **OR**
   b) Describe Linear Regression and derive the Batch Gradient Descent weight update equations from the MSE cost function.
4. a) Discuss the major issues in Decision Tree learning (overfitting, continuous attributes, attribute selection bias, missing values) and their remedies.
   **OR**
   b) State and prove Bayes' Theorem, explain MAP vs. ML hypotheses, and solve a numerical example for medical diagnosis.
5. a) Describe the Naive Bayes classifier with $m$-estimate smoothing and classify a weather test instance step by step.
   **OR**
   b) Explain the Backpropagation algorithm in Artificial Neural Networks and contrast the Perceptron rule with the Delta rule and SGD.
6. a) Explain the $k$-Nearest Neighbor algorithm for both discrete and continuous-valued targets with a numerical example.
   **OR**
   b) Compare Lazy Learning and Eager Learning, and explain the role of Radial Basis Function (RBF) networks in bridging them.

---

### 16.2 Model Paper 2 (Track B: B.Tech. AI&ML / Data Science Pattern — Based on `6333/6` & `6454/1`)

**Time: 3 Hours | Max. Marks: 70 | Answer all questions**

#### Part – A (Marks: 5 × 2 = 10)
1. a) Distinguish between Batch Learning and Online Learning.
   b) Define Overfitting and Underfitting with one example each.
   c) What is the purpose of a Kernel in Support Vector Machines?
   d) Differentiate between Bagging and Pasting.
   e) Show how a Threshold Logic Unit computes logical AND and OR.

#### Part – B (Marks: 5 × 12 = 60)
2. a) Compare Instance-Based Learning and Model-Based Learning, explaining where $k$-NN fits and listing its advantages and limitations.
   **OR**
   b) Discuss the main challenges in Machine Learning (data quantity, data quality, irrelevant features, overfitting, underfitting) and analyze Gradient Descent convergence across small, optimal, and large learning rates.
3. a) Differentiate between Binary, Multiclass, and Multilabel classification with examples, and explain how the decision boundary is determined in binary classification.
   **OR**
   b) Explain Confusion Matrix, Accuracy, Precision, Recall, F1-score, and ROC Curve in detail with a worked numerical example ($TP=40, FP=10, FN=20, TN=30$).
4. a) Explain how Convex Quadratic Programming finds the optimal separating hyperplane in SVM, and explain how the Kernel Trick and Gaussian RBF kernel handle non-linear data.
   **OR**
   b) Explain how the CART algorithm trains binary decision trees using Gini impurity and MSE, and compare CART with ID3.
5. a) Differentiate between Bagging and Boosting with examples, and write a complete Scikit-learn Python pipeline using `BaggingRegressor` to predict house prices (data prep, training, evaluation).
   **OR**
   b) Describe the architecture of a Multilayer Perceptron (MLP), the significance of activation functions (Sigmoid, Tanh, ReLU, Softmax), and Backpropagation training.
6. a) Compare Dimensionality Reduction using Projection methods (PCA) vs. Manifold Learning (LLE/Isomap/t-SNE), evaluating benefits and limitations in real-world scenarios.
   **OR**
   b) Explain the $k$-Means clustering algorithm with a step-by-step numerical centroid update example, and compare Agglomerative vs. Divisive hierarchical clustering.

---
## 17. Formula Sheet

| Concept / Algorithm | Exact Formula |
|---|---|
| **Designing Learning System (Training Value)** | $V_{\text{train}}(b) \leftarrow \hat{V}(\text{Successor}(b))$ |
| **LMS Weight Update** | $w_i \leftarrow w_i + \eta \left(V_{\text{train}}(b) - \hat{V}(b)\right) x_i$ |
| **Linear Regression Hypothesis & MSE** | $h_\theta(\mathbf{x}) = \boldsymbol{\theta}^T\mathbf{x}$, $\quad J(\boldsymbol{\theta}) = \frac{1}{2m}\sum_{i=1}^m (h_\theta(\mathbf{x}^{(i)}) - y^{(i)})^2$ |
| **Normal Equation** | $\hat{\boldsymbol{\theta}} = (\mathbf{X}^T\mathbf{X})^{-1}\mathbf{X}^T\mathbf{y}$ |
| **Batch GD Update (Linear Regression)** | $\theta_j := \theta_j - \eta \frac{1}{m}\sum_{i=1}^m (h_\theta(\mathbf{x}^{(i)}) - y^{(i)}) x_j^{(i)}$ |
| **Classification Accuracy** | $\text{Accuracy} = \frac{TP + TN}{TP + TN + FP + FN}$ |
| **Precision & Recall (TPR)** | $\text{Precision} = \frac{TP}{TP + FP}$, $\quad \text{Recall (TPR)} = \frac{TP}{TP + FN}$ |
| **F1-Score & FPR** | $F_1 = \frac{2 \cdot \text{Precision} \cdot \text{Recall}}{\text{Precision} + \text{Recall}} = \frac{2TP}{2TP + FP + FN}$, $\quad \text{FPR} = \frac{FP}{FP + TN}$ |
| **Entropy** | $\text{Entropy}(S) = -\sum_{i=1}^c p_i \log_2 p_i$ |
| **Information Gain** | $\text{Gain}(S, A) = \text{Entropy}(S) - \sum_{v \in \text{Values}(A)} \frac{|S_v|}{|S|}\text{Entropy}(S_v)$ |
| **Gain Ratio** | $\text{GainRatio}(S,A) = \frac{\text{Gain}(S,A)}{\text{SplitInfo}(S,A)}$, $\quad \text{SplitInfo}(S,A) = -\sum_v \frac{|S_v|}{|S|}\log_2\frac{|S_v|}{|S|}$ |
| **CART Gini Impurity & Split Cost** | $G_i = 1 - \sum_{k=1}^K p_{i,k}^2$, $\quad J(k, t_k) = \frac{m_L}{m}G_L + \frac{m_R}{m}G_R$ |
| **Minimum Description Length (MDL)** | $h_{\text{MDL}} = \arg\min_{h \in H} \left[L_{C_1}(h) + L_{C_2}(D \mid h)\right]$ |
| **Bayes' Theorem & MAP** | $P(h \mid D) = \frac{P(D \mid h)P(h)}{P(D)}$, $\quad h_{\text{MAP}} = \arg\max_{h \in H} P(D \mid h)P(h)$ |
| **Naive Bayes Classifier & m-Estimate** | $v_{\text{NB}} = \arg\max_{v_j \in V} P(v_j)\prod_{i=1}^n P(a_i \mid v_j)$, $\quad \hat{P}(a_i \mid v_j) = \frac{n_c + mp}{n + m}$ |
| **EM Algorithm Steps** | **E:** $Q(h' \mid h) = E_{Z \mid X,h}[\ln P(X, Z \mid h')]$; $\;$ **M:** $h^{(t+1)} = \arg\max_{h'} Q(h' \mid h^{(t)})$ |
| **SVM Hard & Soft Margin Primal** | $\min \frac{1}{2}\|\mathbf{w}\|^2 + C\sum_{i=1}^m \zeta^{(i)}$ s.t. $t^{(i)}(\mathbf{w}^T\mathbf{x}^{(i)} + b) \ge 1 - \zeta^{(i)}, \; \zeta^{(i)} \ge 0$ |
| **SVM Gaussian RBF & Poly Kernels** | $K_{\text{RBF}}(\mathbf{a},\mathbf{b}) = \exp(-\gamma\|\mathbf{a}-\mathbf{b}\|^2)$, $\quad K_{\text{Poly}}(\mathbf{a},\mathbf{b}) = (\gamma\mathbf{a}^T\mathbf{b}+r)^d$ |
| **Perceptron & Delta Rule** | Perceptron: $\Delta w_i = \eta(t-o)x_i$ ($o=\text{sgn}$); $\;$ Delta: $\Delta w_i = \eta\sum_d (t_d - \mathbf{w}^T\mathbf{x}_d)x_{i,d}$ |
| **Sigmoid & ReLU Activations** | $\sigma(z) = \frac{1}{1+e^{-z}}$, $\sigma'(z) = \sigma(z)(1-\sigma(z))$; $\quad \text{ReLU}(z) = \max(0, z)$ |
| **Backpropagation Error & Update** | $\delta_k = o_k(1-o_k)(t_k - o_k)$, $\;\delta_h = o_h(1-o_h)\sum_k w_{kh}\delta_k$, $\;\Delta w_{ji} = \eta\delta_j x_{ji}$ |
| **Euclidean Distance & Residual** | $d(\mathbf{x}_i,\mathbf{x}_q) = \sqrt{\sum_{r=1}^n (x_{ir}-x_{qr})^2}$, $\quad \text{Residual } e^{(i)} = y^{(i)} - \hat{y}^{(i)}$ |
| **k-NN Continuous & Distance-Weighted** | $\hat{f}(\mathbf{x}_q) = \frac{1}{k}\sum_{i=1}^k f(\mathbf{x}_i)$, $\quad \hat{f}_w(\mathbf{x}_q) = \frac{\sum_{i=1}^k w_i f(\mathbf{x}_i)}{\sum_{i=1}^k w_i}$ ($w_i = \frac{1}{d(\mathbf{x}_q,\mathbf{x}_i)^2}$) |
| **Radial Basis Function (RBF) Network** | $\hat{f}(\mathbf{x}) = w_0 + \sum_{u=1}^k w_u \exp\left(-\frac{d^2(\mathbf{x}_u,\mathbf{x})}{2\sigma_u^2}\right)$ |
| **k-Means Inertia & Centroid Update** | $J = \sum_{j=1}^k \sum_{\mathbf{x}\in C_j}\|\mathbf{x}-\boldsymbol{\mu}_j\|^2$, $\quad \boldsymbol{\mu}_j = \frac{1}{|C_j|}\sum_{\mathbf{x}\in C_j}\mathbf{x}$ |
| **Silhouette Score** | $s = \frac{b - a}{\max(a, b)} \in [-1, +1]$ |

---

## 18. Last-Minute Revision Notes

### A. Most Important Topics (Ranked by Exam Frequency)
1. **k-Nearest Neighbor (k-NN)** *(4/4 papers)*: Euclidean distance, discrete vote, continuous mean & weighted k-NN, advantages/limitations, lazy vs. eager learning.
2. **Decision Trees (ID3 & CART)** *(4/4 papers)*: Entropy, Information Gain, Gini impurity, Hypothesis space search, Inductive bias (Preference vs. Restriction), Overfitting/pruning, MDL.
3. **ANN / MLP / Backpropagation** *(4/4 papers)*: Logic gates with TLU, Perceptron vs. Delta Rule vs. GD/SGD, MLP architecture, Activation functions (ReLU/Sigmoid/Softmax), Backpropagation equations.
4. **Linear Regression & Gradient Descent** *(3/4 papers)*: MSE cost, partial derivative steps, learning rate regimes (too small / optimal / too large).
5. **ML Types, Challenges & Applications** *(3/4 papers)*: Supervised/Unsupervised/RL, Batch vs. Online, Instance vs. Model-based, Overfitting/Underfitting, Data quality.
6. **Naive Bayes & Bayes' Theorem** *(2/4 papers — heavy Track A)* + **SVM & Kernel Trick** *(2/4 papers — heavy Track B)* + **Classification Metrics (Precision, Recall, F1, ROC)** *(2/4 papers — Track B)* + **Bagging vs. Boosting & Dimensionality Reduction** *(2/4 papers — Track B)*.

### B. Important Definitions (Rapid-Fire 2-Mark Checklist)
- **Entropy:** $-\sum p_i \log_2 p_i$ (impurity).
- **Information Gain:** Parent entropy minus weighted child entropies.
- **Inductive Bias:** Assumptions allowing generalization beyond training data.
- **Residual:** $y^{(i)} - \hat{y}^{(i)}$.
- **EM Two Steps:** E-step (expectation over latent variables) + M-step (maximize expected log-likelihood).
- **Kernel in SVM:** Implicit dot product $K(\mathbf{a},\mathbf{b}) = \phi(\mathbf{a})^T\phi(\mathbf{b})$ in higher dimension.
- **Bagging vs. Pasting:** With replacement (`bootstrap=True`) vs. without replacement (`bootstrap=False`).
- **Batch vs. Online:** Full dataset offline vs. incremental streaming updates.

### C. Formula Sheet Essentials to Memorize Tonight
1. $E(S) = -\sum p_i \log_2 p_i$ & $\text{Gain}(S, A) = E(S) - \sum \frac{|S_v|}{|S|} E(S_v)$
2. $G_i = 1 - \sum p_{i,k}^2$ (CART Gini)
3. $\theta_j := \theta_j - \eta \frac{1}{m}\sum (h_\theta(\mathbf{x}^{(i)}) - y^{(i)}) x_j^{(i)}$
4. $P = \frac{TP}{TP+FP}$, $R = \frac{TP}{TP+FN}$, $F_1 = \frac{2PR}{P+R}$, $\text{FPR} = \frac{FP}{FP+TN}$
5. $v_{\text{NB}} = \arg\max_{v_j} P(v_j)\prod_i P(a_i|v_j)$
6. $K_{\text{RBF}}(\mathbf{a},\mathbf{b}) = \exp(-\gamma\|\mathbf{a}-\mathbf{b}\|^2)$
7. Backprop: $\delta_k = o_k(1-o_k)(t_k - o_k)$, $\delta_h = o_h(1-o_h)\sum_k w_{kh}\delta_k$
8. $\boldsymbol{\mu}_j = \frac{1}{|C_j|}\sum_{\mathbf{x}\in C_j}\mathbf{x}$

### D. Algorithm Steps Revision (1-Line Memory Hooks)
- **ID3:** Compute $E(S)$ $\to$ pick max $\text{Gain}(S,A)$ $\to$ split multi-way $\to$ recurse until pure/empty.
- **CART:** Test all $(k, t_k)$ $\to$ minimize weighted Gini (or MSE) $\to$ split strictly binary $\to$ stop at `max_depth`.
- **Naive Bayes:** Count priors $P(v_j)$ & likelihoods $P(a_i|v_j)$ (+ Laplace) $\to$ multiply & take $\arg\max$.
- **Backprop:** Forward activations $\to$ output $\delta_k$ $\to$ propagate hidden $\delta_h$ $\to$ update $w_{ji} += \eta\delta_j x_{ji}$.
- **SVM QP:** Maximize margin $\frac{2}{\|\mathbf{w}\|}$ $\equiv$ minimize $\frac{1}{2}\|\mathbf{w}\|^2$ via convex QP $\to$ Dual + Kernel.
- **k-NN:** Store all points $\to$ measure Euclidean distance to $\mathbf{x}_q$ $\to$ vote (class) or mean (regression).
- **k-Means:** Init $k$ centroids $\to$ assign nearest $\to$ recompute cluster means $\to$ repeat until static.

### E. Top Comparison Tables to Practice Drawing
1. **Batch vs. Online Learning**
2. **Instance-Based vs. Model-Based** (and **Lazy vs. Eager Learning**)
3. **Multiclass vs. Multilabel Classification**
4. **ID3 vs. CART**
5. **Perceptron vs. Delta Rule vs. GD vs. SGD**
6. **Batch SVM vs. Online SVM**
7. **Bagging vs. Pasting** and **Bagging vs. Boosting**
8. **Projection (PCA) vs. Manifold Learning**
9. **Agglomerative vs. Divisive Hierarchical Clustering**

### F. Diagrams You Must Practice Drawing by Hand
1. **Learning System 4-Module Architecture** (Performance System, Critic, Generalizer, Experiment Generator).
2. **Bias-Variance / Overfitting vs. Underfitting U-Curve** (Train vs. Test error vs. Model complexity).
3. **Gradient Descent Learning Rate Curves** (Too small, Optimal, Too large diverging).
4. **ROC Curve** (TPR vs. FPR with diagonal random line $\text{AUC}=0.5$ and bowed model curve).
5. **PlayTennis Decision Tree** (`Outlook` $\to$ `Humidity` / `Yes` / `Wind`).
6. **SVM Maximum Margin Hyperplane & Support Vectors** (showing $2/\|\mathbf{w}\|$ margin street).
7. **MLP Architecture** (Input $\to$ Hidden with Bias & Activations $\to$ Output) + **RBF Network**.
8. **Hierarchical Clustering Dendrogram** (Agglomerative bottom-up vs. Divisive top-down).

### G. Programming Revision Patterns (Scikit-Learn)
- **Standard Workflow:** `train_test_split` $\to$ `Pipeline([SimpleImputer, StandardScaler, Model])` $\to$ `.fit(X_train, y_train)` $\to$ `.predict(X_test)` $\to$ metrics (`accuracy_score`, `classification_report`, `roc_auc_score`, `mean_squared_error`, `r2_score`).
- **Remember for `6333/6` Q5a:** `BaggingRegressor(estimator=DecisionTreeRegressor(), n_estimators=100, bootstrap=True, oob_score=True)`.

### H. Common Examination Mistakes to Avoid
1. Using $\ln$ instead of $\log_2$ when computing Entropy and Information Gain.
2. Forgetting to weight child entropies or child Gini impurities by $\frac{|S_v|}{|S|}$ (or $\frac{m_L}{m}, \frac{m_R}{m}$).
3. Confusing **Precision** ($\frac{TP}{TP+FP}$) with **Recall** ($\frac{TP}{TP+FN}$), or taking arithmetic mean instead of harmonic mean for $F_1$.
4. Updating $\theta_0$ and using the *updated* $\theta_0$ inside $\theta_1$'s Gradient Descent calculation in the same iteration.
5. Claiming Perceptron converges on non-linearly separable data (only **Delta Rule / GD** converges to least-squares fit on non-separable data!).
6. Leaving **12-mark** answers as bare 3-line bullet points—always write **Definition/Intro $\to$ Steps/Math $\to$ Diagram/Table $\to$ Worked Example $\to$ Pros/Cons $\to$ Conclusion**.
7. Leaving *"easy learning"* (`5305/5` Q6b) unclarified—note politely that it refers to **Eager Learning** and answer Lazy vs. Eager completely.

### I. Final-Night Revision Checklist (2–3 Hours Before Sleep)
- [ ] Memorize all 2-mark definitions in §8 & §18.B.
- [ ] Write out from memory: Checkers 4-module diagram + $V_{\text{train}}(b)$ rule.
- [ ] Solve 1 Entropy + Information Gain calculation (`PlayTennis`) and 1 CART Gini split by hand.
- [ ] Derive Gradient Descent steps for Linear Regression once without looking.
- [ ] Trace 1 Naive Bayes calculation + 1 Confusion Matrix (P/R/F1/FPR) calculation.
- [ ] Memorize Backpropagation equations ($\delta_k$, $\delta_h$, $\Delta w_{ji}$) and Perceptron vs. Delta Rule table.
- [ ] Review SVM Primal/Dual intuition, RBF kernel formula, and BaggingRegressor house-price code skeleton.
- [ ] Trace 2 iterations of 2D $k$-Means clustering by hand and review Agglomerative vs. Divisive.

---

## 19. Final Preparation Checklist

- [x] All 7 workspace PDFs inspected visually (`5305/3`, `5305/5`, `6333/6`, `6454/1` + 3 duplicates identified).
- [x] Every Part A (`20/20`) and Part B (`40/40`) question across all 4 unique papers answered completely in §12.
- [x] Both Track A (CSE VII-Sem) and Track B (AI&ML V-Sem / DS VI-Sem) covered 100%.
- [x] All 11 numerical problem types solved step by step and verified.
- [x] Python Scikit-learn implementations included and syntax-verified.
- [x] Formula sheet, comparison tables, diagrams, mock papers, and last-night checklist ready.

---

## 20. References and Source Citations

### Primary Discovered Examination Sources (Workspace Files)
1. **`Machine learning previous year question paper.pdf`** (1 page; duplicate: **`sem paper (1).pdf`**) — Paper Code **`5305/3`**, Faculty of Engineering and Technology, B.Tech. (CSE) VII-Semester (CBCS), Prof. Elective-V(a) *Machine Learning*, Max. Marks: 70, Time: 3 Hours. Questions `1(a)–1(e)`, `2(a)–6(b)`.
2. **`sem paper 2025.pdf`** (1 page; duplicates: **`Sem 2026.pdf`**, **`sem 03-01-2026.pdf`**) — Paper Code **`5305/5`**, Faculty of Engineering and Technology, B.Tech. (CSE) VII-Semester (CBCS), Prof. Elective-V(a) *Machine Learning*, Max. Marks: 70, Time: 3 Hours. Questions `1(a)–1(e)`, `2(a)–6(b)`.
3. **`MACHINE LEARNING SEM QUESTION PAPER 2026.pdf`** (1 page) — Paper Code **`6333/6`**, Faculty of Engineering and Technology, B.Tech. (AI&ML) V-Semester (CBCS) *Machine Learning*, Max. Marks: 70, Time: 3 Hours. Questions `1(a)–1(e)`, `2(a)–6(b)`.
4. **`ML SEM PAPER 3-2 2026.pdf`** (1 page) — Paper Code **`6454/1`**, Faculty of Engineering and Technology, B.Tech. (Data Science) VI-Semester (CBCS) *Machine Learning*, Max. Marks: 70, Time: 3 Hours. Questions `1(a)–1(e)`, `2(a)–6(b)`.

### Supplementary Standard Textbook References (Not Present in Workspace; Used for Technical Explanations)
5. **Tom M. Mitchell**, *Machine Learning*, McGraw-Hill (1997) — Ch. 1 (Designing a Learning System, Checkers, $V_{\text{train}}$), Ch. 3 (Decision Tree Representation, ID3, Hypothesis Space Search, Inductive Bias, MDL, Issues), Ch. 4 (Perceptron, Gradient Descent, Delta Rule, Backpropagation), Ch. 6 (Bayes' Theorem, Naive Bayes, BBN, EM), Ch. 8 ($k$-NN Discrete/Continuous, Residual, RBF Networks, Lazy vs. Eager Learning).
6. **Aurélien Géron**, *Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow*, O'Reilly Media (2nd/3rd ed.) — Ch. 1 (Types & Challenges of ML), Ch. 3 (Binary/Multiclass/Multilabel Classification, Precision/Recall/F1/ROC), Ch. 4 (Linear Regression, Gradient Descent, Learning Rate), Ch. 5 (SVM, Quadratic Programming, Kernel Trick, Gaussian RBF, Online SVM), Ch. 6 (CART Algorithm, Gini/MSE), Ch. 7 (Bagging, Pasting, Boosting), Ch. 8 (Dimensionality Reduction, Projection vs. Manifold Learning), Ch. 9 ($k$-Means, Hierarchical Clustering), Ch. 10 (Logical Computations with TLUs, MLPs, Activation Functions).
