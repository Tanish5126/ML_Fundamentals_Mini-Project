# Mall Customer Segmentation

## Project Description

This project applies unsupervised machine learning techniques to segment mall customers into distinct groups based on their age, annual income, and spending score. The segmentation helps mall management and retailers understand customer behavior and design targeted marketing strategies.

## Project Objectives

- Analyze customer data to understand spending patterns and demographics.
- Apply K-Means Clustering to identify optimal customer segments.
- Apply Agglomerative Hierarchical Clustering and compare results.
- Evaluate clustering performance using Silhouette Score, Davies-Bouldin Index, and Calinski-Harabasz Index.
- Interpret each customer segment and recommend marketing strategies.

## Technologies Used

- **Python 3**
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical computations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical data visualization
- **Scikit-learn** – Machine learning (K-Means, Agglomerative Clustering, evaluation metrics, feature scaling)
- **SciPy** – Hierarchical clustering dendrograms
- **Jupyter Notebook** – Interactive development environment

## Dataset

- **Source:** Mall Customer Segmentation Dataset (Kaggle)
- **Records:** 200
- **Features:** CustomerID, Gender, Age, Annual Income (k$), Spending Score (1-100)

## Instructions to Run

1. Make sure Python 3 is installed on your system.
2. Install the required libraries:
   ```
   pip install -r requirements.txt
   ```
3. Launch Jupyter Notebook:
   ```
   jupyter notebook
   ```
4. Open `Mall_Customer_Segmentation.ipynb` and run the cells sequentially.
