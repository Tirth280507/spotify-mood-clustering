# 🎵 Spotify Song Mood Clustering using K-Means

A Machine Learning project that applies **K-Means Clustering** to group Spotify songs based on their audio features. The project demonstrates how **unsupervised learning** can discover hidden patterns in music data without predefined mood labels.

---

## 📌 Project Overview

The objective of this project is to cluster Spotify songs with similar audio characteristics using the K-Means algorithm. Since the dataset does not contain mood labels, an **unsupervised learning** approach was used.

This project was completed as part of an **Artificial Intelligence** course and also demonstrates how the trained clustering model could be integrated into a simple AI recommendation agent.

---

## 📂 Dataset

- **Source:** Kaggle Spotify Tracks Dataset
- **Total Songs:** 114,000
- **Type:** Public Dataset

### Features Used

- Duration
- Danceability
- Energy
- Loudness
- Speechiness
- Acousticness
- Instrumentalness
- Liveness
- Valence
- Tempo

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 📊 Project Workflow

1. Load the Spotify dataset
2. Select relevant numerical features
3. Scale the data using StandardScaler
4. Find the optimal number of clusters using the Elbow Method
5. Validate the clusters using the Silhouette Score
6. Train the K-Means model
7. Analyze cluster characteristics
8. Visualize clusters using PCA

---

## 📈 Results

- Successfully grouped songs into **5 clusters**
- Optimal number of clusters determined using the **Elbow Method**
- Cluster quality evaluated using the **Silhouette Score**
- PCA used to visualize clusters in two dimensions

---

## 📷 Project Visualizations

### Correlation Heatmap
![alt text](images/Correlation_Between_Audio_Features.png)


---

### Elbow Method

![alt text](images/Elbow_Method.png)

---

### Silhouette Score

![alt text](images/Silhouette.png)

---

### PCA Cluster Visualization

![alt text](images/pca_clusters.png)

---

## 🤖 AI Agent Concept

The trained K-Means model can be integrated into a Spotify Recommendation Agent.

The agent can:

- Group similar songs
- Recommend songs based on audio features
- Support music recommendation decisions

---

## ⚠️ Limitations

- Uses only audio features
- Does not analyze song lyrics
- Does not learn individual user preferences
- New songs must be clustered before recommendation

---

## 🚀 Future Improvements

- Include song lyrics
- Use user listening history
- Compare K-Means with DBSCAN and Hierarchical Clustering
- Build a complete recommendation system

---

## 📁 Project Structure

```
spotify-mood-clustering/
│
├── data/
├── images/
├── notebooks/
├── README.md
├── requirements.txt
└── .gitignore
```

---

## ▶️ How to Run

1. Clone the repository

```bash
git clone https://github.com/Tirth280507/spotify-mood-clustering.git
```

2. Install the required packages

```bash
pip install -r requirements.txt
```

3. Open the notebook

```
notebooks/spotify_clustering.ipynb
```

4. Run all cells.

---

## 👨‍💻 Author

Tirth Kishorbhai Chovatiya

Artificial Intelligence Course Project
