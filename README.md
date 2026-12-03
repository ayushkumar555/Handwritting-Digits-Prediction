# Handwritten Digit Prediction Using CNN

## Project Overview
This project focuses on recognizing and classifying handwritten digits (0–9) using Deep Learning and Convolutional Neural Networks (CNN).

The model is trained on the MNIST handwritten digits dataset using TensorFlow and Keras. It learns different patterns and features from handwritten images to accurately predict the corresponding digits.

## Project Details
- **Project Name:** Handwritten Digit Prediction
- **Project ID:** PRCP-1002-HandwrittenDigits
- **Team ID:** PTID-CDS-JUL-26-11186
- **Domain:** Deep Learning / Computer Vision
- **Algorithm:** Convolutional Neural Network (CNN)
- **Dataset:** MNIST

## Dataset Description
The MNIST dataset contains handwritten digit images from 0 to 9.

- Total Training Images: 60,000
- Total Testing Images: 10,000
- Image Size: 28 × 28 pixels
- Image Type: Grayscale
- Number of Classes: 10 (Digits 0–9)

The dataset is loaded directly using TensorFlow Keras.

```python
from tensorflow.keras.datasets import mnist

(x_train, y_train), (x_test, y_test) = mnist.load_data()
```

## Technologies & Libraries Used
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- TensorFlow
- Keras
- Keras Tuner
- Scikit-learn

## Project Workflow

1. **Data Loading:** Loaded the MNIST handwritten digits dataset.
2. **Data Exploration:** Visualized handwritten digit images.
3. **Data Splitting:** Divided the training data into training and validation sets.
4. **Image Preprocessing:**
   - Data normalization (pixel values scaled between 0 and 1).
   - Image reshaping for CNN input.
   - One-hot encoding of target labels.
5. **Data Augmentation:** Applied rotation, zoom, width shift, and height shift.
6. **Model Building:** Developed a CNN architecture using convolutional and pooling layers.
7. **Hyperparameter Tuning:** Used Keras Tuner Random Search to optimize model parameters.
8. **Model Training:** Trained the CNN using Adam optimizer and categorical crossentropy loss.
9. **Model Evaluation:** Evaluated performance using test accuracy and classification metrics.
10. **Prediction Visualization:** Compared actual and predicted digits and analyzed misclassified images.

## CNN Architecture
The CNN model consists of:

- Convolutional Layers (Conv2D)
- Max Pooling Layers (MaxPooling2D)
- Dropout Layers
- Flatten Layer
- Dense Layer
- Softmax Output Layer

## Model Performance

| Evaluation Metric | Result |
|---|---:|
| Test Accuracy | 99.27% |
| Test Loss | 0.0185 |
| Macro F1-Score | 99.26% |
| Weighted F1-Score | 99.27% |

The model achieved 99.27% accuracy on the test dataset containing 10,000 images.

## Model Evaluation Techniques
- Training and Validation Accuracy
- Training and Validation Loss
- Classification Report
- Precision
- Recall
- F1-Score
- Misclassified Image Analysis
- Actual vs Predicted Visualization

## Repository Structure

```text
Handwritten-Digit-Prediction/
│
├── PRCP-1002-HandwrittenDigits_pred_ - Copy.ipynb
│
├── Handwritten Digits Image Processing Dataset.docx
│
└── README.md
```

## How to Run This Project

1. Clone this repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Navigate to the project folder.

3. Install the required libraries:

```bash
pip install numpy pandas matplotlib seaborn tensorflow keras-tuner scikit-learn
```

4. Open Jupyter Notebook:

```bash
jupyter notebook
```

5. Open the project notebook and run all cells.

**Note:** The MNIST dataset is automatically downloaded through TensorFlow Keras when it is loaded for the first time.

## Conclusion

This project demonstrates how Deep Learning and Convolutional Neural Networks can be used for handwritten digit recognition.

The CNN model successfully learned important image features and achieved 99.27% test accuracy. Hyperparameter tuning, image preprocessing, data augmentation, and model evaluation helped improve the overall performance.

This project provided practical experience in Computer Vision, Image Processing, and Deep Learning.

---
