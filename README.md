# **Project Guide: Supervised Learning Challenge 2025** 
## Authors : 
* **Mohamed RHARRASSI**
    * *Engineering Student at IMT Atlantique (Data Science)*
    * [My LinkedIn Profile](https://www.linkedin.com/in/mohamed-rharrassi/)
* **Mohamed Ali BOULLOUZ**
* **Brahim ONASSER**
* **Soufiane LACHGUER**
* **Saad AGOUMI**
* **Ayoub ABALIL**
## Welcome to the Project!
This README is for the **2025 Supervised Learning Challenge**. In this project, we analyze a dataset of music tracks to solve three specific tasks:

1. **Classifying genres** (both precise and broad categories).
2. **Predicting song duration**.

---
## The Foundation: Preprocessing
**File:** `Exploratory_analysis_and_preprocessing.ipynb`


We prepared the data before doing any models. We used the raw files (tracks, echonest, spectral, genres) and did basic data exploration.

**Main result:**
We fixed missing values and other problems. We then made three different versions of the data to test ideas. They are in the data_after_preprocessing folder:

* **merged_echo_original.csv**:
    * This dataset keeps only tracks with full Echonest data. We removed rows with missing values.
* **merged_filled_all.csv**:
    * This dataset keeps all tracks. We filled missing values with imputation methods with PMM.
* **merged_without_echo.csv**:
    * This dataset removes all Echonest features. It uses only spectral data merged with track data.

> Every Task notebook uses these three CSV files.

> **Note:** All the Task notebooks below rely on these three CSV files.

---

## **The Tasks** 

Once the data was ready, we split the challenge into three dedicated notebooks.

### **Task 1: Fine-Grained Genre Classification**
**File:**  `task_1.ipynb`
* **The Goal:** Guess the exact genre_top of a song.
* **The Challenge:** There are about 12-13 different genres.
* **What we did:** We tried strong models (SVM, Random Forest, XGBoost) and checked which dataset gave the best accuracy.

### **Task 2: Coarse-Grained Genre Classification**
**File:** `task_2.ipynb`

* **The Goal:** Simplify the problem. Can we group genres into *3 or 4 macro-categories* and improve performance?
* **The Challenge:** Defining a logical taxonomy.
* **What we did:** We used two approachs using unsuppervised learning to define the new taxonomy and finally we compared the results with Task 1 to check for better generalization.

### **Task 3: Duration Regression**
**File:** `task_3.ipynb`
* **The Goal:** Predict the exact length of a track (in seconds).
* **The Challenge:** This is a regression problem where the target  This is a regression problem where the target variable (duration) shows very high natural variability and strong skewness.
* **What we did:** We preprocessed some of the original features (e.g. : encoded title), and we tried some models (linear regression, Decision Trees, Random Forest, XGBoost) to minimize the prediction error (MAE).

---

## **Folder Structure**

```text
├── data_after_preprocessing/      
│   ├── merged_echo_original.csv
│   ├── merged_filled_all.csv
│   └── merged_without_echo.csv
├── Exploratory_analysis_and_preprocessing.ipynb  
├── task_1.ipynb                                  
├── task_2.ipynb                               
├── task_3.ipynb                                 
└── README.md
```
---
**This project is licensed under the MIT License - see the LICENSE file for details.**