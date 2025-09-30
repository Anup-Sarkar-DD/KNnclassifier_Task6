<div style="text-align: center; margin-bottom: 20px;">
  <h1>Exploratory Data Analysis (EDA) & KNN Classification</h1>
</div>

- Loaded the Iris dataset (`sklearn.datasets.load_iris`) containing 150 records and 4 features with numeric values and categorical target labels.
- Generated summary statistics using `.describe().round(2)` for an overview of mean, median, standard deviation, and spread of variables like `sepal length`, `sepal width`, `petal length`, and `petal width`.
- Visualized distributions of numerical features using:
  - Histograms for each feature to examine data spread, symmetry, and outliers.
  - Boxplots grouped by species to highlight range, quartiles, and outlier points.
- Explored feature relationships by:
  - Creating pairplots to visualize relationships and class separation between feature pairs, aiding in the identification of clusters by species.
  - Drawing a correlation matrix heatmap, revealing strong positive correlation between `petal length` and `petal width` (0.96), and weak/negative relationships for others.
- Identified key insights and data patterns:
  - `Petal length` and `petal width` provide the clearest separation among species.
  - `Setosa` is separable from other species based on smaller petal size.
  - `Versicolor` and `virginica` show some overlap, but can be distinguished on combined features.
  - No missing values or duplicate records in raw data.
- Implemented K-Nearest Neighbors (KNN) classification:
  - Normalized features using StandardScaler to equalize scale across variables.
  - Split data into 80% training and 20% test sets.
  - Trained KNN with varying `n_neighbors` (K) values; found best accuracy around K=3.
  - Evaluated using accuracy score and confusion matrix; observed high accuracy and well-delineated confusion matrix for K=3.
- Visualized KNN decision boundaries on first two features for interpretable class separation.

Main Takeaways:
- Iris dataset is well-suited for EDA and KNN visual classification.
- Most class separation is driven by petal-based features; normalization boosts KNN effectiveness.
- Pairplots and heatmaps provide deep feature insights for beginner ML projects.
