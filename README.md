# Customer Segmentation using Hierarchical Clustering

This project demonstrates how to perform **Hierarchical Clustering** (Agglomerative Clustering) on a customer dataset to segment them based on their **Annual Income** and **Spending Score**.

## Table of Contents
1. [Project Overview](#project-overview)
2. [Dataset Description](#dataset-description)
3. [Steps Performed](#steps-performed)
   - [1. Data Loading & Exploration](#1-data-loading--exploration)
   - [2. Data Preprocessing](#2-data-preprocessing)
   - [3. Dendrogram Analysis (Linkage Methods)](#3-dendrogram-analysis-linkage-methods)
   - [4. Model Training](#4-model-training)
   - [5. Visualizing Clusters](#5-visualizing-clusters)
4. [Technologies Used](#technologies-used)
5. [Results & Insights](#results-insights)

---

## Project Overview
Customer segmentation is a key strategy for businesses to target specific groups of customers with tailored marketing campaigns. Using unsupervised machine learning—specifically, **Hierarchical Clustering**—we successfully identify 5 distinct groups of customers based on their spending behaviors and earnings.

## Dataset Description
The dataset (`dataset.csv`) contains basic information about 200 mall customers:
- **CustomerID**: Unique ID assigned to the customer.
- **Gender**: Gender of the customer (Categorical: Male/Female).
- **Age**: Age of the customer.
- **Annual Income (k$)**: Annual income of the customer.
- **Spending Score**: Score assigned by the mall based on customer behavior and spending nature (1-100).

## Steps Performed

### 1. Data Loading & Exploration
We loaded the dataset into a Pandas DataFrame and inspected its structure using statistical summaries and shapes to ensure there were no missing values.

### 2. Data Preprocessing
- The categorical feature `Gender` was converted into numerical format using `LabelEncoder` to make it compatible with distance-based algorithms.

### 3. Dendrogram Analysis (Linkage Methods)
To find the optimal clustering structure, we constructed dendrograms using three different linkage criteria:
- **Single Linkage**: Measures the minimum distance between clusters.
- **Complete Linkage**: Measures the maximum distance between clusters.
- **Ward Linkage**: Minimizes the variance of clusters being merged.

Based on the tree structures, **5 clusters** was determined as the ideal number of segments.

### 4. Model Training
An `AgglomerativeClustering` model was instantiated with:
- `n_clusters=5`
- `metric='euclidean'`
- `linkage='average'`

The model categorized each of the 200 customers into one of the 5 clusters.

### 5. Visualizing Clusters
We plotted a 2D scatter plot mapping **Annual Income** against **Spending Score** (Spent), color-coding each customer by their assigned cluster:
- **Cluster 1 (Purple)**: High Income, Low Spending (Careful Customers)
- **Cluster 2 (Orange)**: High Income, High Spending (Target/Spendthrifts)
- **Cluster 3 (Red)**: Medium Income, Medium Spending (Standard/Average)
- **Cluster 4 (Green)**: Low Income, Low Spending (Sensible)
- **Cluster 5 (Blue)**: Low Income, High Spending (Careless)

---

## Technologies Used
- Python 3
- Pandas (Data manipulation)
- Matplotlib (Data visualization)
- Scipy (Hierarchical dendrogram generation)
- Scikit-learn (Preprocessing & Clustering)

## Results & Insights
- **Target Customers (Cluster 2)**: These are individuals with high annual incomes who spend heavily. Marketing campaigns and premium product offerings should heavily target this segment.
- **Conservative Earners (Cluster 1)**: High income but low spending. Businesses can look into why this group does not spend and offer them targeted incentives.
