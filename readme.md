# Next-Best Financial Products: Personalized Top-K Recommendations

A high-performance recommendation engine built to predict the next-best banking products for customers using **Stacked Multilabel Classification**.

---

## 🏛️ Business Requirement
Banks face challenges with generic product offerings that lead to low conversion rates. This project aims to improve customer engagement by delivering personalized product recommendations based on individual demographic profiles and recent behavioral trends.

## 🚀 Key Features & Methodology
- **Memory-Efficient Temporal Strategy:** Focuses on latest monthly snapshots, **Lag-1 product transitions**, and **delta changes** in ownership to capture user intent.
- **Top-K Ranking:** Post-processes predicted probabilities into a ranked list of the 7 most relevant products out of 24 options.

---

## 🏗️ Model Architecture (Stacking Logic)
The project uses a two-tier ensemble architecture to combine the strengths of different algorithms:

### **Level 0: Base Learners**
These models are trained on the original features (demographics + lag-1 behavioral data) to generate initial probabilities for each of the 24 products:
- **LightGBM:** Optimized for capturing complex non-linear patterns in tabular data.
- **CatBoost:** Specifically handles categorical features (like customer segments) with high efficiency.

### **Level 1: Meta-Model**
- **Logistic Regression:** Acts as the "judge" (blender). It takes the output probabilities from LightGBM and CatBoost as its input features to make the final prediction, reducing variance and improving generalization.



---

## 📊 Performance Results
The model was evaluated on its ability to rank relevant products at the top of the recommendation list:

| Metric | Score |
| :--- | :--- |
| **MAP@7** | **0.8805** |
| **NDCG@7** | **0.7527** |

## 🛠️ Tech Stack
- **Modeling:** LightGBM, CatBoost, Scikit-Learn
- **Data Engineering:** Python, Pandas, NumPy
- **Evaluation:** Mean Average Precision (MAP), NDCG, Recall@K

## 🧠 Project Outputs
1. **EDA Report:** Analysis of customer demographics and short-term product transitions.
2. **Preprocessed Pipeline:** Automated table generator with lag-1 deltas and behavioral summaries.
3. **Stacked Classifier:** A robust pipeline merging GBDT models with a linear meta-model.
4. **Recommendation Engine:** Outputs the Top-7 most relevant products per customer.

---

## 📂 Project Structure
* `notebooks/`: EDA, Feature Engineering, and Model Stacking experiments.
* `src/`: Core scripts for pipeline automation.
* `results/`: Performance metrics and evaluation dashboards.