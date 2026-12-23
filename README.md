# HematoVision

### Advanced Blood Cell Classification Using Transfer Learning

## Overview

HematoVision is a deep learning-based image classification application that uses transfer learning with MobileNetV2 to classify different types of blood cells from microscopic images. The application provides a Flask-based web interface where users can upload blood cell images and obtain automated classification results.

## Features

- Automated blood cell image classification
- Transfer learning using MobileNetV2
- Image preprocessing and prediction
- Interactive Flask-based web interface
- Image upload and classification results

## Technologies Used

- Python
- TensorFlow
- Keras
- MobileNetV2
- Flask
- NumPy

## Dataset

The model was trained using microscopic blood cell images for automated blood cell classification through transfer learning.

## Model Architecture

HematoVision uses MobileNetV2 as the base model for transfer learning, leveraging pretrained features to classify blood cell images efficiently.

## Project Workflow

1. The user uploads a microscopic blood cell image.
2. The uploaded image undergoes preprocessing.
3. The preprocessed image is passed to the trained model.
4. The model predicts the blood cell category.
5. The classification result is displayed through the web interface.

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/Adhikya7/HematoVision.git
cd HematoVision/HematoVisionApp-main
```

### 2. Install dependencies

```bash
pip install tensorflow flask numpy pillow
```

### 3. Run the application

```bash
python app.py
```

Open the local URL displayed in the terminal to access the application.

## Usage

1. Open the web application.
2. Upload a blood cell image.
3. Submit the image for classification.
4. View the predicted blood cell category.

## Disclaimer

This project is developed for educational and research purposes and is not intended for clinical diagnosis.

## Author

**Payyavala Adhikya**

[GitHub Profile](https://github.com/Adhikya7)


