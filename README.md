# Legacy ML & Deep Learning Notebooks (`ml_projects`)

Archive of early Google Colab learning notebooks exploring introductory tabular ML, clustering, CNNs, and cosine recommendation.

> **Status / Archival Notice:** All six notebooks reference Google Colab-specific `/content/` paths without local dataset files bundled. Newer standalone engineering work lives in [`studymind`](https://github.com/anurag004-coder/studymind), [`football-analysis-computer-vision`](https://github.com/anurag004-coder/football-analysis-computer-vision), and [`cardio-pulse-diagnostics`](https://github.com/anurag004-coder/cardio-pulse-diagnostics). Consider archiving this repository after review.

## Contents (one-line per notebook)

| File | Summary | Status / Note |
|---|---|---|
| [`Breast_Cancer.ipynb`](./Breast_Cancer.ipynb) | Binary classification (Logistic Regression) on the Wisconsin breast cancer dataset. | Colab `/content/` tutorial notebook; no local data. |
| [`CaloriesBurntPrediction.ipynb`](./CaloriesBurntPrediction.ipynb) | Exercise calorie regression prototype using XGBoost (`MAE = 1.48 kcal`). | Superseded by standalone [`CaloriesBurntPrediction_App`](https://github.com/anurag004-coder/CaloriesBurntPrediction_App). |
| [`Customer_Segmentation_Using_KMeans.ipynb`](./Customer_Segmentation_Using_KMeans.ipynb) | K-Means clustering on mall customer income/spending data using Elbow method. | Colab tutorial notebook; partial cell outputs, no local CSV. |
| [`DL_Project_5_face_Mask_Detection_using_CNN.ipynb`](./DL_Project_5_face_Mask_Detection_using_CNN.ipynb) | Keras CNN binary classifier for masked vs. unmasked faces (`30/40` cells executed). | Depends on Kaggle zip mount in Colab; unverified locally. |
| [`MNIST_Digit_Classification.ipynb`](./MNIST_Digit_Classification.ipynb) | Neural network classification on MNIST handwritten digits (`22/31` cells executed). | Introductory Keras notebook. |
| [`movie_recommendation.ipynb`](./movie_recommendation.ipynb) | Content-based movie similarity matcher using TF-IDF vectors and `difflib` (`12/25` cells executed). | Colab `/content/movies.csv` path; partial execution. |
