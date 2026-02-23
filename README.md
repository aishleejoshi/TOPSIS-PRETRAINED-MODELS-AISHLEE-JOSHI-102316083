# TOPSIS-Based Evaluation of Pretrained Sentence Similarity Models

## 📌 Project Overview

This project evaluates and ranks multiple pretrained sentence embedding models using the **TOPSIS (Technique for Order Preference by Similarity to Ideal Solution)** method. The models are compared based on:

* Semantic similarity performance
* Inference time
* Model size

The goal is to identify the most balanced model considering accuracy, efficiency, and resource usage.

---

## 📂 Files in the Repository

* `102316083_AISHLEEJOSHI_TOPSIS_PRETRAINED.ipynb` – Main implementation notebook
* `results.csv` – Generated performance table
* `ranking.png` – TOPSIS ranking graph
* `README.md` – Project documentation

---

## 🛠️ Libraries and Tools Used

| Library               | Purpose                          |
| --------------------- | -------------------------------- |
| sentence-transformers | Load pretrained NLP models       |
| torch                 | Backend for deep learning models |
| pandas                | Data handling and tables         |
| numpy                 | Mathematical operations          |
| matplotlib            | Graph visualization              |
| scikit-learn          | Normalization and similarity     |

---

## 📖 Methodology

The project follows these main steps:

---

### 1️⃣ Installing Required Packages

All necessary libraries are installed using:

```
pip install sentence-transformers torch pandas numpy matplotlib scikit-learn
```

---

### 2️⃣ Importing Libraries

The required Python libraries are imported for data processing, model loading, evaluation, and visualization.

---

### 3️⃣ Loading Pretrained Models

Three pretrained sentence embedding models from Hugging Face are used:

| Model Name | Hugging Face ID                      |
| ---------- | ------------------------------------ |
| MiniLM     | all-MiniLM-L6-v2                     |
| MPNet      | all-mpnet-base-v2                    |
| DistilBERT | distilbert-base-nli-stsb-mean-tokens |

These models are loaded using the `SentenceTransformer` class.

---

### 4️⃣ Preparing Input Sentences

Two sample sentences are selected:

* "Artificial intelligence is changing the world."
* "AI is transforming modern technology."

These sentences are used to test semantic similarity.

---

### 5️⃣ Model Evaluation

Each model is evaluated based on the following criteria:

#### a) Similarity Score

* Sentence embeddings are generated.
* Cosine similarity is calculated between the two embeddings.
* Higher value = better semantic understanding.

#### b) Inference Time

* Time required to generate embeddings is measured.
* Lower time = faster model.

#### c) Model Size

* Total number of parameters is calculated.
* Converted into MB.
* Smaller size = less memory usage.

All results are stored in a list.

---

### 6️⃣ Creating Result Table

The collected results are converted into a Pandas DataFrame:

| Column           | Description              |
| ---------------- | ------------------------ |
| Model            | Name of the model        |
| Similarity_Score | Cosine similarity value  |
| Inference_Time   | Execution time (seconds) |
| Model_Size_MB    | Size of model in MB      |

The table is printed and saved as `results.csv`.

---

### 7️⃣ Applying TOPSIS Method

TOPSIS is used to rank the models objectively.

#### Step 1: Decision Matrix

```
X = [Similarity, Time, Size]
```

#### Step 2: Normalization

Min-Max normalization is applied:

```
X_norm = (X - min) / (max - min)
```

This brings all values into the range [0, 1].

---

#### Step 3: Assigning Weights

Weights represent importance of criteria:

| Criterion  | Weight |
| ---------- | ------ |
| Similarity | 0.50   |
| Time       | 0.25   |
| Size       | 0.25   |

Sum of weights = 1

---

#### Step 4: Weighted Normalized Matrix

Each normalized value is multiplied by its weight:

```
X_weighted = X_norm × weights
```

---

#### Step 5: Ideal Best and Worst

* Ideal Best = Maximum values
* Ideal Worst = Minimum values

These represent the best and worst possible solutions.

---

#### Step 6: Distance Calculation

Euclidean distances are calculated:

```
d_best = distance from ideal best
d_worst = distance from ideal worst
```

---

#### Step 7: TOPSIS Score

Final score is computed as:

```
Score = d_worst / (d_best + d_worst)
```

* Range: 0 to 1
* Higher score = better model

---

### 8️⃣ Ranking Models

Models are ranked in descending order of TOPSIS score:

| Column       | Description            |
| ------------ | ---------------------- |
| TOPSIS_Score | Final evaluation score |
| Rank         | Model rank             |

Rank 1 indicates the best-performing model.

---

### 9️⃣ Visualization (Result Graph)

A bar graph is generated using Matplotlib:

* X-axis: Model Names
* Y-axis: TOPSIS Scores
* Title: "TOPSIS Ranking - Sentence Similarity Models"

The graph is saved as `ranking.png`.

---

## 📊 Result Table (Sample Format)

| Model      | Similarity | Time (s) | Size (MB) | TOPSIS Score | Rank |
| ---------- | ---------- | -------- | --------- | ------------ | ---- |
| MiniLM     | 0.82       | 0.12     | 80        | 0.78         | 1    |
| MPNet      | 0.85       | 0.25     | 420       | 0.62         | 2    |
| DistilBERT | 0.79       | 0.18     | 260       | 0.55         | 3    |

*(Actual values may vary based on system and runtime.)*

---

## 📈 Result Graph Explanation

The bar chart visually compares TOPSIS scores:

* Taller bar = better overall performance
* Helps in quick comparison
* Shows trade-off between accuracy and efficiency

---

## ✅ Final Conclusion

* The project successfully applies TOPSIS for multi-criteria decision making.
* It evaluates pretrained NLP models objectively.
* Models with high similarity and low time/size perform better.
* The highest-ranked model is the most balanced choice.

---

## 🚀 How to Run the Project

1. Open the notebook in Google Colab or Jupyter.
2. Install required libraries.
3. Run all cells sequentially.
4. Check generated files:

   * `results.csv`
   * `ranking.png`

---

## 📌 Future Improvements

* Add more models for comparison
* Use larger datasets
* Apply dynamic weight selection
* Test on multiple sentence pairs
* Include GPU benchmarking

---

## 👩‍💻 Author

**Aishlee Joshi**
Roll No: 102316083
Course: TOPSIS PRETRAINED MODEL Assignment
