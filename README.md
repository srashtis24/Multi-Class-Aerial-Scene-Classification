# Aerial Scene Classification using CNNs & Vision Transformers

This project was developed as part of the CE784A Course Project (Jan–Apr 2025) at IIT Kanpur, mentored by Dr. Pranamesh Chakraborty.
The goal is to classify aerial images into multiple scene categories (such as rivers, forests, and residential areas) using deep learning methods.

# Project Overview

Built and compared multiple deep learning models for aerial scene classification.
Implemented both CNN-based architectures (MobileNetV3, EfficientNet-B0, RegNetY) and Vision Transformer-based architectures (ViT, Swin-T).
Used the AID (Aerial Image Dataset) for training and evaluation.
Achieved strong accuracy and demonstrated the effectiveness of transformer-based models for remote sensing applications.

# Dataset

Dataset: AID (Aerial Image Dataset) with 30 classes (airport, forest, river, residential, industrial, etc.).
Source: AID Dataset(https://captain-whu.github.io/AID/)
Applied preprocessing including resizing, normalization, and data augmentation.

# Methodology

Data Preprocessing – normalization, resizing, and augmentation.
Models Implemented – MobileNetV3, EfficientNet-B0, RegNetY, ViT, Swin-T.
Training Setup – PyTorch framework, AdamW optimizer, CrossEntropy loss.
Evaluation – performance measured using classification accuracy and confusion matrix.

# Results

CNN models (MobileNetV3, EfficientNet-B0, RegNetY) achieved strong accuracy on aerial images.
Transformer-based models (ViT, Swin-T) further improved performance, with Swin-T achieving the best results.
Training and validation curves show consistent improvements and reduced overfitting.

# How to Run

Clone the repository:
git clone https://github.com/srashtis24/aerial-scene-classification.git
cd aerial-scene-classification

Install dependencies:
pip install -r requirements.txt

Run the Jupyter Notebook:
jupyter notebook groupab_aid-model-training.ipynb

