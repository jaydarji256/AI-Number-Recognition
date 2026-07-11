# Handwritten Digit Recognition using CNN

A simple deep learning project that recognizes handwritten digits (0–9) using the MNIST dataset and a Convolutional Neural Network (CNN) built with TensorFlow/Keras.

The project covers the complete workflow from loading and preprocessing the dataset to training the model and predicting handwritten digits.

---

## Features

- Loads the MNIST handwritten digit dataset
- Preprocesses and normalizes image data
- Visualizes sample images
- Builds a CNN model using TensorFlow/Keras
- Trains the model with the training dataset
- Evaluates model performance on test data
- Predicts handwritten digits from custom images

---

## Tech Stack

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Pillow (PIL)

---

## Dataset

This project uses the **MNIST** dataset.

- 60,000 training images
- 10,000 testing images
- Image size: **28 × 28 pixels**
- Classes: **Digits 0–9**

The dataset is automatically downloaded using TensorFlow.

---

## Project Workflow

1. Import required libraries
2. Load the MNIST dataset
3. Normalize image pixel values
4. Display sample images
5. Build the CNN model
6. Train the model
7. Evaluate model accuracy
8. Make predictions on new images

---

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/handwritten-digit-recognition.git
```

Move into the project folder:

```bash
cd handwritten-digit-recognition
```

Install the required packages:

```bash
pip install tensorflow numpy pandas matplotlib pillow scikit-learn
```

---

## Run the Project

Run the Jupyter Notebook or Python script:

```bash
jupyter notebook
```

or

```bash
python main.py
```

---

## Results

The trained CNN model can accurately classify handwritten digits from **0 to 9**.

The notebook also includes:
- Sample image visualization
- Model training
- Model evaluation
- Predictions on custom handwritten images

---

## Project Structure

```
├── Handwritten_Digit_Recognition.ipynb
└── README.md
```

---

## Future Improvements

- Improve model accuracy with data augmentation
- Deploy the model as a web application
- Add real-time digit recognition using a webcam
- Convert the model to TensorFlow Lite for mobile devices

---

## Learning Outcomes

Through this project, I learned:

- Image preprocessing
- Data normalization
- Building CNN models
- Training deep learning models
- Evaluating model performance
- Predicting handwritten digits using TensorFlow

---

## Author

**Jay darji**  
**Manav Patel**                                                                                                                                                                              
**Keval patel**
If you found this project helpful, feel free to ⭐ the repository.
