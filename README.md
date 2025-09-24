# 🎵 GTZAN Music Genre Classification  

## 📌 Dataset Description  
The dataset used is the **GTZAN dataset** (often called the *MNIST of sounds*).  

- **Total Files**: 1000 audio files  
- **Genres**: 10 genres, each with 100 audio files  
- **Duration**: Each audio file is 30 seconds long  

### 🎶 Genres  
1. Blues  
2. Classical  
3. Country  
4. Disco  
5. Hip-hop  
6. Jazz  
7. Metal  
8. Pop  
9. Reggae  
10. Rock  

👉 Dataset link: [GTZAN Dataset - Kaggle](https://www.kaggle.com/datasets/andradaolteanu/gtzan-dataset-music-genre-classification)  

---

## 📂 Data Structure  
- **Genres Original**:  
  A compilation of 10 genres, each with 100 audio recordings of 30 seconds.  

- **Images Original**:  
  Each audio file also has a visual representation. Neural networks can classify these images since they naturally handle image data.  

- **CSV Files**:  
  - Contain extracted audio features (mean & variance computed).  
  - One file: features from full 30-second audio files.  
  - Another file: features from 3-second audio splits of the songs.  

---

## 🤖 Models Trained  
We trained **four classifiers** to predict the music genre from the given features:  

- Multinomial Logistic Regression  
- K-Nearest Neighbors (KNN)  
- Support Vector Machine (SVM)  
- Gaussian Naive Bayes (GNB)  

---

## 📊 Results  
- **KNN** achieved the highest accuracy: **88.02%**  
- **Gaussian Naive Bayes** performed the lowest: **52.56%**  
- **Voting Classifier (Ensemble of all models)** achieved: **85.02%**  

📌 *Observation*: The best individual model (**KNN**) outperformed the ensemble in this case.  

---

## 🚀 Key Takeaways  
- **KNN is highly effective** for music genre classification on this dataset.  
- **Future Work**:  
  - Hyperparameter tuning  
  - Feature engineering  
  - Exploring other ensemble methods (e.g., stacking, boosting)  

---
