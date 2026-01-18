# Image Classification using OpenCV and SVM

## 📌 Project Description
This project implements a simple image classification system using traditional machine learning techniques. OpenCV is used for image preprocessing, and a Support Vector Machine (SVM) classifier is trained to classify images into different categories.

## 📊 Dataset Used
- Dataset: CIFAR-10
- Total Classes: 10
- Image Size: 32x32 RGB images
- Classes: Airplane, Automobile, Bird, Cat, Deer, Dog, Frog, Horse, Ship, Truck

The dataset was downloaded in Python format and loaded manually using pickle files.

## 🛠️ Tools & Technologies
- Python
- OpenCV
- NumPy
- Scikit-learn
- Matplotlib

## 🔄 Steps Followed
1. Loaded CIFAR-10 dataset from local directory
2. Preprocessed images using OpenCV (resizing and normalization)
3. Split data into training and testing sets (80% / 20%)
4. Flattened image data and trained an SVM classifier
5. Evaluated the model using accuracy and confusion matrix
6. Visualized predictions and evaluation results

## 🤖 Model Used
- Support Vector Machine (SVM) with linear kernel
- Traditional machine learning approach using raw pixel values

## 📈 Results
- Test Accuracy: ~22%
- The confusion matrix shows that the model performs better on visually distinct classes such as ships and automobiles.
- Lower accuracy is expected due to the use of raw pixel features without advanced feature extraction.


