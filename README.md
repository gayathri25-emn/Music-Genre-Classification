# Music Genre Classification Using CNN

## Overview

This project uses deep learning to classify music audio files
into different music genres.

## Objective

Predict the genre of a music audio file using MFCC features
and a Convolutional Neural Network.

## Dataset

GTZAN Music Genre Dataset.

## Genres

- Blues
- Classical
- Country
- Disco
- Hip-Hop
- Jazz
- Metal
- Pop
- Reggae
- Rock

## Technologies Used

- Python
- Librosa
- TensorFlow
- Keras
- Scikit-learn
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## Methodology

1. Load audio files.
2. Extract MFCC features using Librosa.
3. Convert features into a fixed-size representation.
4. Encode genre labels.
5. Split data into training and testing sets using an 80/20 split.
6. Normalize the features.
7. Build a CNN model.
8. Train the model.
9. Evaluate the model.
10. Predict the genre of a new audio file.

## Model Performance

Test Accuracy: 52%

## Prediction

The system accepts a WAV audio file and predicts its music genre
along with a confidence score.

## Project Files

- `Music_Genre_Classification.ipynb` — Main notebook
- `music_genre_cnn_final.keras` — Trained CNN model
- `label_encoder_final.pkl` — Genre label encoder
- `requirements.txt` — Required Python libraries