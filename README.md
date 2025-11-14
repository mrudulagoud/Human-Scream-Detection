🎧 Human Scream Detection System

A machine learning–based system designed to detect human screams from audio inputs for safety, surveillance, and emergency alert applications.

📌 Overview

This project analyzes audio signals to identify whether a scream is present. Using Python, audio processing techniques, and machine learning algorithms, the system extracts meaningful features from sound and classifies it as a scream or non-scream. It is useful for security systems, crowd monitoring, and emergency response automation.

🛠 Tech Stack

Python

Librosa for audio processing

NumPy, Pandas for data handling

Scikit-learn / TensorFlow for ML modeling

Matplotlib for visualizations

🚀 Features

🎙 Audio Feature Extraction (MFCCs, Spectral features)

🤖 ML Classification (SVM, KNN, or Neural Networks)

🔊 Real-time or Recorded Audio Detection

⚠️ High accuracy scream identification

📈 Training, testing, and evaluation support

📂 Project Structure

/audio_samples – Dataset of screams and non-screams

/models – Saved ML/DL models

extract_features.py – Feature extraction script

train_model.py – Model training script

detect.py – Script to detect screams in audio

utils.py – Helper functions

⚡ How to Run

Install dependencies:

pip install -r requirements.txt


Run the detection script:

python detect.py


Provide an audio file or use real-time microphone input.


📖 Description

This system aims to enhance safety by automatically detecting human screams and triggering alerts in critical situations.
