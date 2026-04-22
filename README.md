# KNN Classification on Iris Dataset

## Objective

To implement the K-Nearest Neighbors (KNN) algorithm for classification, experiment with different values of K, and evaluate model performance.

---

## Dataset

The Iris dataset is used.
It contains features like sepal length, sepal width, petal length, and petal width to classify iris flowers into three species.

---

## Steps Performed

1. Uploaded dataset using Google Colab
2. Preprocessed data:

   * Removed unnecessary `Id` column
   * Encoded categorical labels
   * Normalized features using StandardScaler
3. Split data into training and testing sets (stratified)
4. Trained KNN model for K = 1 to 10
5. Evaluated using:

   * Accuracy
   * Confusion Matrix
   * Classification Report
6. Applied cross-validation for better performance estimation
7. Visualized decision boundaries using two features

---

## Results

* The model achieved high accuracy due to the simplicity of the dataset
* Optimal K value selected based on highest accuracy
* Cross-validation provided more reliable performance compared to single split

---

## Conclusion

KNN performs well on small and well-separated datasets like Iris. Proper preprocessing and validation techniques are important to avoid misleading results.

---

## Tools Used

* Python
* Google Colab
* scikit-learn
* pandas, numpy, matplotlib
