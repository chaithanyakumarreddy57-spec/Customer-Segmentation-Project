# Customer Segmentation Using K-Means Clustering

##  Project Overview

This project focuses on segmenting customers based on their purchasing behavior and demographic characteristics using Machine Learning. The **K-Means Clustering** algorithm is used to identify groups of customers with similar characteristics.

The segmentation can help businesses understand customer behavior and develop targeted marketing strategies.

---

##  Objective

The main objectives of this project are:

* Segment customers based on their behavior and demographics.
* Analyze customer purchasing patterns.
* Identify groups of customers with similar characteristics.
* Visualize customer segments.
* Understand the characteristics of each customer segment.
* Provide targeted marketing insights for different customer groups.

---

##  Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Google Colab

---

##  Dataset

* **Dataset:** Mall Customers Dataset
* **Source:** Kaggle

The dataset contains information about customers such as:

* Customer ID
* Gender
* Age
* Annual Income
* Spending Score

### Features Used for Clustering

* **Annual Income (k$)**
* **Spending Score (1-100)**

Customer ID was not used for clustering because it is only an identifier.

---

##  Machine Learning Algorithm

### K-Means Clustering

K-Means is an unsupervised machine learning algorithm that groups data points into clusters based on their similarity.

The **Elbow Method** was used to determine a suitable number of clusters before applying K-Means.

---

##  Project Workflow

1. Import required libraries.
2. Load the customer dataset.
3. Explore the dataset.
4. Check missing values.
5. Check and remove duplicate records.
6. Analyze customer demographics.
7. Analyze annual income and spending score.
8. Visualize customer behavior.
9. Apply the Elbow Method.
10. Determine the optimal number of clusters.
11. Apply K-Means clustering.
12. Visualize customer segments.
13. Analyze cluster characteristics.
14. Develop targeted marketing insights.

---

##  Visualizations

The project includes:

* Customer Distribution by Gender
* Age Distribution
* Annual Income Distribution
* Spending Score Distribution
* Annual Income vs Spending Score
* Elbow Method
* Customer Segmentation Plot
* Cluster Centers
* Customer Segment Analysis

---

##  Customer Segments

The clusters can be interpreted based on income and spending behavior.

### High Income + High Spending

**Premium Customers**

These customers have high purchasing power and spend significantly.

**Marketing Strategy:** Premium products, exclusive offers, and loyalty programs.

### High Income + Low Spending

**Careful Customers**

These customers have high income but relatively low spending.

**Marketing Strategy:** Personalized recommendations and targeted discounts.

### Low Income + High Spending

**High-Engagement Customers**

These customers have lower income but demonstrate high spending behavior.

**Marketing Strategy:** Loyalty rewards and attractive product offers.

### Low Income + Low Spending

**Budget Customers**

These customers have lower income and lower spending.

**Marketing Strategy:** Affordable products, discounts, and promotional campaigns.

### Average Income + Average Spending

**Standard Customers**

These customers show moderate income and spending behavior.

**Marketing Strategy:** Regular promotions and loyalty programs.

---

##  Results

K-Means clustering successfully divided customers into different groups based on annual income and spending score.

The resulting segments provide useful information about customer purchasing behavior and can help businesses develop more targeted marketing strategies.

---

##  Business Insights

Customer segmentation can help businesses:

* Identify high-value customers.
* Create personalized marketing campaigns.
* Offer targeted discounts.
* Improve customer retention.
* Develop suitable products for different customer groups.
* Allocate marketing resources more effectively.

---

##  Repository Structure

```text
Customer-Segmentation-Project/
│── Customer_Segmentation_Project.ipynb
└── README.md
```

---

##  Future Improvements

* Include additional customer features for clustering.
* Test different clustering algorithms such as DBSCAN and Hierarchical Clustering.
* Perform feature scaling and compare results.
* Build an interactive dashboard using Power BI or Tableau.
* Develop a customer recommendation system.
* Deploy the segmentation model as a web application.

---

**Chaitanya Kumar Reddy C**
