# 🛒 E-Commerce Product Recommendation (Instacart)

> Completed: **June 2024**  
> This repository represents the final, cleaned-up version of a project I iterated on extensively throughout 2024.  
> I originally built multiple experimental repos while testing different approaches; I later consolidated everything here to reflect the improved, stable version of my work.

---

## 📖 Project Overview
This project explores **repeat-purchase prediction** and **personalized product recommendation** using the [Instacart Online Grocery Shopping Dataset](https://www.instacart.com/datasets/grocery-shopping-2017).  

The work was structured into three notebooks:
1. **Part 1 – Data Exploration & Visualization**  
   - Exploratory data analysis (EDA) on aisles, departments, and order behaviors.  
   - Visualizations of order distributions by weekday, hour of day, and product categories.  
2. **Part 2 – Feature Engineering**  
   - Merged multiple Instacart tables into a unified dataset.  
   - Engineered user-level, product-level, and user–product interaction features.  
   - Produced the final modeling dataset `model_all_data.csv`.  
3. **Part 3 – Modeling & Evaluation**  
   - Built predictive models for repeat purchase classification.  
   - Applied **imbalanced learning techniques** (e.g., SMOTE, class weighting).  
   - Evaluated models with accuracy, precision/recall, and ROC-AUC.  

---

## 🛠️ Tech Stack
- **Languages**: Python (3.10)  
- **Libraries**:  
  - Data wrangling: `pandas`, `numpy`  
  - Visualization: `matplotlib`, `seaborn`  
  - Machine learning: `scikit-learn`, `imbalanced-learn`  
  - Environment: `jupyter`  
- **Dataset**: Instacart public dataset (aisles, departments, products, orders, order_products_prior/train)

---

## 🚀 How to Run Locally
1. Clone the repo:
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   cd <repo-name>
   ```
2. Create and activate a virtual environment:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate   # Windows: .venv\Scripts\activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Launch Jupyter:
   ```bash
   jupyter lab
   ```
5. Open any of the three notebooks (`Part 1–3`) and run sequentially.  
   > Note: In this local version, data files are placed under `/data`. Please update paths in notebooks from  
   `pd.read_csv('orders.csv')` → `pd.read_csv('data/orders.csv')`.

---

## 📊 Results
- **Exploratory Analysis**: Discovered strong weekly/diurnal patterns in order behavior, and product categories with highest reorder rates.  
- **Modeling**: Logistic Regression + Random Forests tested; with re-sampling (SMOTE) significantly improved recall on minority class.  
- **Outcome**: Achieved **balanced performance** on predicting whether a given user will reorder a product.  

---

## 🔄 Iteration & Development Notes
- **Timeline**: Original work started in **Oct 2024**. I created multiple repos while experimenting with different modeling pipelines and visualizations.  
- **Refactoring**: Over time, the repo count became fragmented; I deleted redundant versions and consolidated all the refined notebooks and processed data here.  
- **Why consolidate?** To present a **stable, reproducible, final version** of the project while showing evidence of **real iteration and improvement**.  

---

## 📌 Future Work
- Extend modeling to neural rankers (deep learning recommendation models).  
- Incorporate session-based recommendation with sequence models (e.g., RNN/LSTM).  
- Deploy as a demo API or simple web app for interactive product suggestions.  

---

## ⚡ Key Takeaways
- Hands-on experience with **large-scale relational data wrangling**.  
- **Feature engineering pipeline** combining user/product interactions.  
- **Imbalanced classification handling** in practical recommendation tasks.  
- Demonstrated ability to **iterate, refactor, and maintain clean research codebases**.
