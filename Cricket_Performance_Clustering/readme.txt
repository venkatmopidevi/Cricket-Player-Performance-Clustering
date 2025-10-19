# 🏏 Cricket Player Performance Clustering – Machine Learning Mini Project

This project applies **unsupervised machine learning** techniques to cluster cricket players based on their performance statistics such as runs, strike rate, and centuries. The goal is to identify distinct player types (e.g., consistent performers, power hitters, emerging talents) using data-driven insights.

---

## 📘 Project Overview
- **Objective:** Group cricket players into meaningful clusters using K-Means clustering.
- **Techniques Used:** Data preprocessing, feature scaling, clustering, and visualization.
- **Libraries:** Pandas, NumPy, Matplotlib, Plotly, Scikit-learn.

---

## ⚙️ Workflow

1. **Data Collection & Exploration**
   - Loaded cricket performance dataset using Pandas.
   - Inspected data shape, types, and basic statistics.

2. **Data Preprocessing**
   - Handled missing values and irrelevant columns.
   - Normalized numeric features for fair clustering.

3. **Model Implementation**
   - Applied **K-Means Clustering** to group players.
   - Used **Elbow Method** to determine optimal number of clusters.

4. **Visualization**
   - 2D and 3D scatter plots created using Matplotlib and Plotly.
   - Clear distinction between clusters visually analyzed.

5. **Insights**
   - Each cluster represents a specific style of player:
     - 🎯 Cluster 0 → Consistent performers
     - ⚡ Cluster 1 → Power hitters
     - 🌱 Cluster 2 → Developing players

---

## 📊 Results
- Successfully grouped players with similar performance traits.
- Visualization highlights relationships between strike rate, runs, and innings.
- Demonstrates strong understanding of data-driven player analysis.

---

## 🚀 Future Enhancements
- Implement **DBSCAN** and **Hierarchical Clustering** for comparison.
- Use **PCA** for dimensionality reduction and better cluster separation.
- Add predictive modeling (e.g., predicting player category based on stats).

---

## 🧩 Tech Stack
| Category | Tools |
|-----------|--------|
| Language | Python |
| Libraries | Pandas, NumPy, Matplotlib, Plotly, Scikit-learn |
| IDE | Jupyter Notebook |
| Version Control | Git, GitHub |

---

## 🧑‍💻 Author
**M Venkata Narasimha Swamy**  
📧 *[venkatmopidevi726@gmail.com]*  
💼 [GitHub Profile Link](https://github.com/venkatmopidevi)

---

## 🪄 How to Run
```bash
# Clone the repository
git clone https://github.com/yourusername/cricket-performance-clustering.git

# Navigate to the folder
cd cricket-performance-clustering

# Install dependencies
pip install -r requirements.txt

# Open Jupyter Notebook
jupyter notebook cricket.ipynb
