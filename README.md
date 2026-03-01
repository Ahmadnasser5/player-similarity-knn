# player-similarity-knn
⚽ Football Player Similarity Engine (KNN)

This project implements a data-driven player similarity model using the K-Nearest Neighbors (KNN) algorithm.

The objective is to identify players with similar statistical profiles based purely on performance metrics — removing subjective bias from the comparison process.

🔎 What This Project Does

Cleans and structures Premier League performance data

Engineers per90 performance features

Excludes irrelevant positions (GK & DF)

Normalizes feature space using StandardScaler

Applies KNN (Euclidean distance) to compute similarity

Generates similarity scores for target players

🧠 Why It Matters

Player similarity modeling can support:

Recruitment analysis

Squad planning

Performance benchmarking

Data-driven scouting

⚙️ Tech Stack

Python

Pandas

NumPy

Scikit-learn

KNN (NearestNeighbors)

🚀 Example Use Case

Identify the top 5 most statistically similar players to a selected target (e.g., Antoine Semenyo) within the Premier League dataset.
