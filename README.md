# Penguin Species Classification and Clustering

A practice project comparing supervised and unsupervised machine learning on the Palmer Penguins dataset.

## Objective

- Predict the penguin species (Adelie, Chinstrap, Gentoo)
- Check whether K-Means can find the species without labels

## Dataset

Loaded with `seaborn.load_dataset('penguins')`: 344 rows, 333 after removing missing values.

## Steps

1. Explored the data and removed rows with missing values
2. One-hot encoded text columns (island, sex)
3. Visualized bill dimensions and flipper length
4. Split data into 80% train and 20% test
5. Scaled features for KNN and K-Means
6. Trained KNN, Decision Tree and Random Forest
7. Applied K-Means with 3 clusters

## Results

| Model | Result |
|---|---|
| KNN (k=5) | 98.5% accuracy |
| Decision Tree | 98.5% accuracy |
| Decision Tree (max_depth=2) | 98.5% accuracy |
| Random Forest | 100% accuracy |
| K-Means (4 measurements) | About 92% matched species |

## Key Learnings

- KNN and K-Means are distance based, so features need scaling.
- More features are not always better: K-Means improved from about 70% to 92% using only the 4 body measurements.
- A small test set (67 rows) is not enough to say one model is clearly the best.

## Tools

Python, Pandas, Seaborn, Matplotlib, scikit-learn, Jupyter Notebook

## How to Run

```bash
pip install pandas seaborn matplotlib scikit-learn notebook
jupyter notebook penguins_classification_clustering.ipynb
```
# Develop By Meet Tailor[@MeetTailor-data](https://github.com/MeetTailor-Data)
## Author

Meet Tailor
