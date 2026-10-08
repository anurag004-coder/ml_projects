# 🧠 Machine Learning & Deep Learning Project Suite

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.13+-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)](https://www.tensorflow.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.3+-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.8+-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)](https://opencv.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

A curated collection of end-to-end Machine Learning, Computer Vision, and Deep Learning implementations covering supervised classification, regression, unsupervised clustering, and convolutional neural network architectures.

---

## 📚 Notebook Directory & Project Showcase

| Notebook | Domain / Task | Model Architecture | Key Libraries | Description & Highlights |
|---|---|---|---|---|
| [`DL_Project_5_face_Mask_Detection_using_CNN.ipynb`](./DL_Project_5_face_Mask_Detection_using_CNN.ipynb) | **Computer Vision & Medical AI** | Multi-Layer **Convolutional Neural Network (CNN)** | TensorFlow, Keras, OpenCV, Pillow | Classifies images into masked vs. unmasked faces; includes image resizing, normalization, data augmentation, and live OpenCV camera testing. |
| [`MNIST_Digit_Classification.ipynb`](./MNIST_Digit_Classification.ipynb) | **Deep Learning / Vision** | Deep Neural Network / **CNN** | TensorFlow, Keras, Matplotlib | Handwritten digit recognition ($0-9$) on the benchmark 70,000-sample MNIST dataset; features confusion matrices and loss convergence curves. |
| [`Breast_Cancer.ipynb`](./Breast_Cancer.ipynb) | **Clinical Diagnostics** | Supervised **Classification** (Logistic Regression / SVM) | Scikit-Learn, Pandas, NumPy | Diagnostic binary classification predicting benign vs. malignant tumors based on cell nucleus characteristics. |
| [`Customer_Segmentation_Using_KMeans.ipynb`](./Customer_Segmentation_Using_KMeans.ipynb) | **Unsupervised Learning** | **K-Means Clustering** | Scikit-Learn, Seaborn, Matplotlib | Segments retail mall customers using Annual Income vs Spending Score; optimizes $k$ using the Elbow Method (WCSS). |
| [`CaloriesBurntPrediction.ipynb`](./CaloriesBurntPrediction.ipynb) | **Predictive Regression** | **XGBoost / Random Forest Regressor** | XGBoost, Scikit-Learn, Pandas | Forecasts exercise calorie expenditure using physiological telemetry (heart rate, body temperature, duration); feature importance analysis. |
| [`movie_recommendation.ipynb`](./movie_recommendation.ipynb) | **Recommendation Systems & NLP** | **TF-IDF + Cosine Similarity** | Scikit-Learn, Difflib, Pandas | Content-based filtering engine recommending top similar movies based on genres, keywords, cast, and directors. |

---

## 🛠️ Tech Stack

- **Deep Learning & Vision:** TensorFlow, Keras, OpenCV (`cv2`), Pillow (`PIL`)
- **Machine Learning & Modeling:** Scikit-Learn, XGBoost
- **Data Engineering & Analysis:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Environment:** Jupyter Notebook / JupyterLab, Python 3.10+

---

## 🚀 Quickstart: Setup & Execution

### 1. Clone the Repository
```bash
git clone https://github.com/anurag004-coder/ml_projects.git
cd ml_projects
```

### 2. Set Up Virtual Environment & Dependencies
```bash
python -m venv venv
# On Windows:
.\venv\Scripts\activate
# On Linux/macOS:
source venv/bin/activate

pip install -r requirements.txt
```

### 3. Launch Jupyter
```bash
jupyter notebook
```
Navigate to any `.ipynb` notebook and execute cells interactively.

---

## 👨‍💻 Author

**Anurag Ashu**  
- **GitHub:** [@anurag004-coder](https://github.com/anurag004-coder)  
- **LinkedIn:** [anurag-ashu](https://www.linkedin.com/in/anurag-ashu-834837263)  
- **Portfolio:** [portfolio-website-anurag.vercel.app](https://portfolio-website-anurag.vercel.app/)