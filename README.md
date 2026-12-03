# 🎬 AI-Enabled Movie Recommendation System

An intelligent, similarity-based Movie Recommendation System that applies multiple mathematical similarity measures to identify and recommend movies based on user preferences and movie characteristics.

This project explores different recommendation techniques using **Cosine Similarity, Pearson Correlation, Euclidean Distance, and Jaccard Similarity** to analyze relationships between movies and generate relevant recommendations.

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Objectives](#-project-objectives)
- [Recommendation Techniques](#-recommendation-techniques)
- [Project Architecture](#-project-architecture)
- [Technologies Used](#-technologies-used)
- [Repository Structure](#-repository-structure)
- [Installation and Setup](#-installation-and-setup)
- [How to Run the Project](#-how-to-run-the-project)
- [Recommendation Workflow](#-recommendation-workflow)
- [Applications](#-real-world-applications)
- [Future Enhancements](#-future-enhancements)
- [Research Scope](#-research-scope)
- [Author](#-author)

---

## 📖 Project Overview

The **AI-Enabled Movie Recommendation System** is a machine learning-oriented project designed to explore how mathematical similarity measures can be used to identify relationships between movies and support personalized recommendation.

With the increasing volume of digital entertainment content, users often face difficulties selecting movies that match their interests. Recommendation systems address this challenge by analyzing similarities in data and identifying potentially relevant content.

This project implements and explores four different similarity-based approaches:

- Cosine Similarity
- Pearson Correlation
- Euclidean Distance
- Jaccard Similarity

Each technique measures similarity from a different mathematical perspective. Comparing these approaches provides an understanding of how different similarity metrics influence recommendation results.

The project is implemented using Python and Jupyter Notebook, providing an interactive environment for experimentation, mathematical analysis, and understanding recommendation algorithms.

## 🎯 Project Objectives

1. Develop an understanding of similarity-based recommendation systems.
2. Implement multiple mathematical similarity measures for movie recommendation.
3. Analyze relationships between movies using numerical similarity calculations.
4. Explore how different similarity metrics influence recommendation outcomes.
5. Compare recommendation approaches based on their mathematical properties.
6. Establish a foundation for developing more advanced AI-driven recommendation systems.

## 🧠 Recommendation Techniques

### 1. Cosine Similarity

Cosine Similarity measures the similarity between two vectors by calculating the cosine of the angle between them.

It is commonly used in recommendation systems to identify movies with similar feature or rating patterns.

**Mathematical Formula:**

Cosine Similarity = (A · B) / (||A|| × ||B||)

**Key Characteristics:**
- Measures directional similarity between vectors.
- Useful for high-dimensional numerical data.
- Less sensitive to differences in vector magnitude.
- Commonly applied in content-based and collaborative filtering approaches.

### 2. Pearson Correlation

Pearson Correlation measures the strength and direction of a linear relationship between two variables.

In recommendation systems, it can help identify relationships between users or movies based on their rating patterns.

**Mathematical Formula:**

r = Σ((xᵢ - x̄)(yᵢ - ȳ)) / √[Σ(xᵢ - x̄)² × Σ(yᵢ - ȳ)²]

**Key Characteristics:**
- Measures linear correlation.
- Produces values between -1 and +1.
- Accounts for differences in average rating patterns.
- Useful for identifying positively or negatively correlated preferences.

### 3. Euclidean Distance

Euclidean Distance calculates the straight-line distance between two points in a multidimensional space.

In recommendation systems, smaller distances indicate greater similarity between numerical representations of movies or rating profiles.

**Mathematical Formula:**

d(A, B) = √Σ(Aᵢ - Bᵢ)²

**Key Characteristics:**
- Measures numerical distance between vectors.
- Lower distance indicates greater similarity.
- Useful for comparing numerical feature representations.
- Sensitive to differences in feature scales.

### 4. Jaccard Similarity

Jaccard Similarity measures the similarity between two sets by calculating the ratio of their intersection to their union.

It can be used to compare movies based on shared categorical features, genres, tags, or other set-based attributes.

**Mathematical Formula:**

J(A, B) = |A ∩ B| / |A ∪ B|

**Key Characteristics:**
- Measures overlap between two sets.
- Produces values between 0 and 1.
- Useful for categorical and binary data.
- Helps identify movies sharing common characteristics.

---

## 🏗️ Project Architecture

The conceptual recommendation workflow consists of the following stages:

1. **Data Input:** Movie-related information and relevant numerical or categorical attributes.
2. **Data Processing:** Preparation of movie information into suitable representations.
3. **Similarity Calculation:** Application of the four similarity techniques.
4. **Similarity Analysis:** Examination of similarity scores or distances.
5. **Recommendation Generation:** Identification of movies with higher similarity or lower distance, depending on the metric.

### Conceptual Workflow

```text
       Movie Dataset
             |
             v
      Data Processing
             |
             v
   Feature Representation
             |
             v
  Similarity Calculation
             |
     +-------+-------+
     |       |       |
     v       v       v
  Cosine  Pearson  Euclidean
     |       |       |
     +-------+-------+
             |
       Jaccard Analysis
             |
             v
   Similarity Comparison
             |
             v
    Movie Recommendations
```

*Note: This is the conceptual workflow of the project, not a claim of a deployed production architecture.*

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Jupyter Notebook | Interactive development and experimentation |
| NumPy | Numerical computations |
| Pandas | Data manipulation and analysis |
| Scikit-learn | Similarity and machine learning utilities |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |

*Libraries listed above represent the recommended technology stack. Retain only those actually used in your notebooks.*

## 📂 Repository Structure

```text
AI-Enabled-Movie-Recommendation-System/
│
├── Cosine.ipynb
│
├── Pearson.ipynb
│
├── Project_Euclidean.ipynb
│
├── jaccard_similarity.ipynb
│
└── README.md
```

### Notebook Descriptions

| Notebook | Description |
|---|---|
| `Cosine.ipynb` | Implementation and exploration of Cosine Similarity |
| `Pearson.ipynb` | Implementation and exploration of Pearson Correlation |
| `Project_Euclidean.ipynb` | Implementation and exploration of Euclidean Distance |
| `jaccard_similarity.ipynb` | Implementation and exploration of Jaccard Similarity |

## ⚙️ Installation and Setup

### Prerequisites

Ensure that the following are installed:

- Python 3.9 or later
- Jupyter Notebook
- pip package manager

### Step 1: Clone the Repository

```bash
git clone https://github.com/PeerAnjum/AI-Enabled-Movie-Recommendation-System.git
```

### Step 2: Navigate to the Project Directory

```bash
cd AI-Enabled-Movie-Recommendation-System
```

### Step 3: Create a Virtual Environment (Recommended)

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### Step 4: Install Required Libraries

```bash
pip install numpy pandas scikit-learn matplotlib seaborn jupyter
```

### Step 5: Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the individual notebooks to explore
