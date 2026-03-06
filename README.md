
# 🎵 Music Genre Classification using Convolutional Neural Network (CNN)

## 📌 Project Description

Music Genre Classification is a **Deep Learning project** that automatically classifies music into different genres using a **Convolutional Neural Network (CNN)**.

In this project, audio files are converted into **Mel Spectrograms**, which represent sound frequencies visually. These spectrograms are used as input for a CNN model to learn patterns in the music and classify it into the correct genre.

This project demonstrates the use of **Deep Learning and Audio Signal Processing** in Music Information Retrieval.

---

## 🎯 Objectives

* Extract useful audio features from music files
* Convert audio signals into spectrogram representations
* Train a CNN model for genre classification
* Evaluate model performance
* Predict the genre of unseen audio files

---

## 📂 Dataset

This project uses the **GTZAN Genre Collection**.

Dataset Details:

* 1000 audio tracks
* 30 seconds each
* WAV format
* 10 music genres

### Genres Included

* Blues
* Classical
* Country
* Disco
* Hip-Hop
* Jazz
* Metal
* Pop
* Reggae
* Rock

---

## 🛠 Technologies Used

* Python
* TensorFlow / Keras
* Librosa
* NumPy
* Matplotlib
* Scikit-learn
* Jupyter Notebook

Tools used include **Jupyter Notebook** for experimentation and **GitHub** for version control and project hosting.

---

## 🧠 Model Architecture

The model uses a **Convolutional Neural Network (CNN)** with the following layers:

1. Convolution Layer (feature extraction)
2. Max Pooling Layer
3. Convolution Layer
4. Max Pooling Layer
5. Flatten Layer
6. Dense Layer
7. Dropout Layer
8. Softmax Output Layer

CNN learns patterns from **spectrogram images of audio signals**.

---

## 🔄 Project Workflow

1. Load audio dataset
2. Preprocess audio files
3. Convert audio into Mel Spectrogram
4. Extract features using Librosa
5. Encode genre labels
6. Split dataset into training and testing sets
7. Train CNN model
8. Evaluate model performance
9. Predict music genre

---

## 📊 Model Performance

Typical accuracy achieved:

**70% – 85%**

Performance depends on:

* Feature extraction technique
* CNN architecture
* Training epochs
* Data preprocessing

---

## 🚀 Future Improvements

* Use deeper CNN architectures
* Implement data augmentation
* Apply transfer learning
* Deploy model using web frameworks
* Real-time music genre prediction

---

## 📚 Learning Outcomes

Through this project, you will learn:

* Audio Signal Processing
* Feature Extraction using Librosa
* Deep Learning using CNN
* Model Training and Evaluation
* End-to-End Machine Learning Pipeline

---




