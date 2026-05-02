# Malaysian Food Image Classification using CNN

This project implements a custom Convolutional Neural Network (CNN) and compares its performance against a pre-trained ResNet-50 model to classify various Malaysian food items.

## Dataset
**Download Link:** [Download Dataset from Google Drive](https://drive.google.com/drive/folders/1IGjoiEGGptrQW6HqGJsqBib9EXgrsNF8?usp=sharing)
The model is trained on a dataset of 6 classes:
- Fried Noodles
- Hamburger
- Kaya Toast
- Nasi Lemak
- Roti Canai
- Satay

## Installation & Setup
1. Create and activate a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows use: venv\Scripts\activate
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

## Model Architecture
The custom CNN consists of 4 convolutional blocks followed by a fully connected classifier:
- 4 Convolutional layers with Batch Normalization and ReLU activation.
- Max pooling for spatial downsampling.
- Dropout (0.5) for regularization.
- Final output layer for 6 food classes.

## Performance
- Custom CNN Test Accuracy: ~56.67%
- ResNet-50 Test Accuracy: ~93.50%