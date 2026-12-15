
# Agricultural Crop Image Classification

## Overview

This project uses a **Convolutional Neural Network (CNN)** built with TensorFlow/Keras to classify images of agricultural crops. The model is trained to recognize 30 different crop categories using the Agricultural Crops Image Classification dataset from Kaggle.

The project focuses on image preprocessing, data visualization, CNN model development, training, and performance evaluation.

## Dataset

- **Dataset:** [Agricultural Crops Image Classification](https://www.kaggle.com/datasets/mdwaquarazam/agricultural-crops-image-classification)
- **Number of Classes:** 30
- **Training Images:** 674
- **Validation Images:** 155
- **Image Size:** 64 × 64 pixels
- **Color Channels:** 3 (RGB)

The dataset is organized into folders based on crop categories. KaggleHub is used to download the dataset and access the images.

## Technologies & Libraries

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- KaggleHub

## Project Workflow

### 1. Data Preprocessing

- Downloaded the dataset using KaggleHub.
- Inspected the dataset structure and crop categories.
- Resized images to 64 × 64 pixels.
- Normalized pixel values from 0–255 to 0–1.
- Used Keras ImageDataGenerator to prepare training and validation subsets with an 80/20 split.

### 2. Data Visualization

- Displayed sample images from the dataset.
- Visualized training image batches.
- Created a class distribution chart to examine the number of images available for each crop category.

### 3. CNN Model Architecture

Developed a Sequential CNN model using Keras with the following layers:

1. Convolutional Layer (32 filters, ReLU activation)
2. Max Pooling Layer
3. Convolutional Layer (64 filters, ReLU activation)
4. Max Pooling Layer
5. Flatten Layer
6. Dense Layer (128 neurons, ReLU activation)
7. Output Layer (30 neurons, Softmax activation)

The model was compiled using:
- **Optimizer:** Adam
- **Loss Function:** Categorical Crossentropy
- **Evaluation Metric:** Accuracy

### 4. Model Training

- Trained the CNN model for 7 epochs.
- Used a batch size of 32.
- Monitored training and validation performance throughout training.

### 5. Model Evaluation

Evaluated model performance using:

- Training and validation accuracy plots.
- Validation loss.
- Confusion matrix.
- Sample image predictions comparing actual and predicted crop categories.

## Results

The recorded training run produced the following results:

| Metric | Result |
|---|---:|
| Training Accuracy | 60.7% |
| Validation Accuracy | 25.8% |
| Validation Loss | 2.91 |
| Epochs | 7 |

The model achieved approximately 25.8% validation accuracy across 30 crop categories. The difference between training and validation accuracy suggests potential overfitting and limited generalization to unseen images.

## Potential Improvements

Some possible improvements for future development include:

- Increasing the size of the training dataset.
- Experimenting with larger image dimensions.
- Implementing data augmentation.
- Experimenting with deeper CNN architectures.
- Exploring transfer learning with pretrained models.
- Adjusting training parameters to improve validation accuracy.

## How to Run

1. Clone or download this repository.
2. Open the Jupyter Notebook in Google Colab, Jupyter Notebook, or another compatible environment.
3. Install the required dependencies:

```bash
pip install tensorflow pandas numpy matplotlib seaborn scikit-learn kagglehub
```

4. Run the notebook cells in order.
5. Allow KaggleHub to download the dataset when prompted.

## Author

**Angel Flores**

Image Classification - Python Project
