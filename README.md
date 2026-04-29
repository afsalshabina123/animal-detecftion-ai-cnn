# CNN Image Classification Project

This project implements a Convolutional Neural Network (CNN) to classify images into 10 categories using the CIFAR-10 dataset. It includes a training pipeline and a web-based inference application built with Streamlit.

## 📁 Project Structure
```
project-name/
├── model/
│   └── model.h5            # Saved trained model
├── docs/
│   └── CNN_Documentation.md # Detailed technical documentation
├── screenshots/
│   └── app_screenshot.png  # UI Screenshot (Add after running)
├── cnn_model.py            # Training script
├── app.py                  # Streamlit application
└── README.md               # This file
```

## 🛠️ Setup Instructions

### 1. Prerequisites
Ensure you have Python 3.8+ installed.

### 2. Install Dependencies
Run the following command to install required libraries:
```bash
pip install tensorflow streamlit numpy pillow matplotlib
```

## 🚀 How to Run

### Step 1: Train the Model
Run the training script to generate the `model.h5` file. This may take a few minutes depending on your CPU/GPU.
```bash
python cnn_model.py
```

### Step 2: Launch the Streamlit App
Once the model is saved in the `model/` directory, start the web app:
```bash
streamlit run app.py
```

## 🧠 Model Architecture
The model uses multiple **Conv2D** and **MaxPooling2D** layers for feature extraction, followed by a **Flatten** layer and **Dense** layers for classification. **Dropout** is included to minimize overfitting.

## 🐾 Supported Animals
The model is trained to detect the following animal species:
- Bird, Cat, Deer, Dog, Frog, Horse.
