# 👗 Apparel Recommendation Engine (Amazon Dataset)

A content-based product recommendation system that suggests similar women’s apparel based on **textual descriptions**, **metadata**, and **product images** using techniques from **Natural Language Processing**, **Computer Vision**, and **Machine Learning**.

---

## 📌 Project Highlights

- **Dataset**: [Women’s Fashion on Amazon (Kaggle)](https://www.kaggle.com/datasets/ajaysh/women-apparel-recommendation-engine-amazoncom)
- **Tech Stack**: Python, Scikit-learn, NLTK, TensorFlow, Keras, VGG16, Matplotlib
- **Recommendation Techniques**:
  - Bag-of-Words (BoW)
  - TF-IDF
  - Word2Vec (Semantic)
  - Weighted Similarity (Color, Brand)
  - CNN-based Visual Similarity using VGG16

---

## 📂 Dataset Overview

- **Original Size**: 183,138 products
- **Selected Features**:
  - `asin`, `brand`, `color`, `product_type_name`, `medium_image_url`, `title`, `formatted_price`
- **Filtered**:
  - Removed entries with missing price/color info → 28K
  - Deduplicated near-identical titles → 16K
  - Saved as `16k_apparel_data.pkl`

---

## 🧹 Data Preprocessing

- **Handled missing values** in brand, color, and price fields.
- **Removed duplicates** based on fuzzy matching in product titles (e.g., Levenshtein distance logic).
- **Tokenized**, **cleaned**, and **stemmed** product titles for modeling.

---

## 🧠 Recommendation Models

### 1. 🔤 Text-Based Similarity

- **BoW**: Sparse binary vector of token presence
- **TF-IDF**: Weighted importance of tokens
- **Word2Vec**: Semantic similarity using pretrained word vectors
- **Weighted Similarity**: Brand & color-based distance tuning

### 2. 🖼 Visual Similarity

- Used **VGG16 pretrained on ImageNet** via Keras to extract CNN features
- Visual similarity measured using **Euclidean distance** in feature space

---

## 📊 Sample Results

| Method                   | Avg. Euclidean Distance |
|--------------------------|--------------------------|
| BoW                     | 3.36                     |
| TF-IDF                  | 0.97                     |
| IDF + Brand + Color     | 1.42                     |
| CNN (VGG16 Features)    | 37.78                    |

---

## 🚀 How to Run (Google Colab)
This project is designed to run seamlessly on Google Colab with data stored in your Google Drive.

✅ Steps:

1. Open Google Colab and mount your Google Drive :
``` bash
from google.colab import drive
drive.mount('/content/drive')
``` 
2. Navigate to the project folder (assumes you have a folder named Apparel Recommendation System in your Drive):
``` bash
%cd /content/drive/MyDrive/Apparel\ Recommendation\ System/
```
3. Ensure the following files are present in the folder:
- ApparelRecommendationEngine.ipynb
- Dataset: tops_fashion.json

5. Run all cells in Apparel_Recommendation.ipynb to:
- Load and clean the data
- Extract text and image features
- Compute similarities and generate apparel recommendations


### 📁 Example Folder Structure (on Google Drive)
```
  My Drive/
└── Apparel Recommendation System/
    ├── Apparel_Recommendation.ipynb
    ├── tops_fashion.json
    ├── 16k_apparel_data.pkl
    └── images/
```
## ✅ Features
- ✅ Visual + Textual content-based hybrid filtering

- ✅ Efficient deduplication using NLP heuristics

- ✅ Pretrained deep learning models for CNN feature extraction

- ✅ Cleaned, filtered, and production-quality data pipeline

## 📈 Business Impact
Recommendation engines like this power 35%+ of Amazon's revenue by improving product discoverability and boosting engagement via personalization.


## 📎 License
MIT License

## 🤝 Contributing
Pull requests welcome! For major changes, please open an issue first.

