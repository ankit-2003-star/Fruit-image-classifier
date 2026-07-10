# 🍎 Fruit Image Classifier (PyTorch CNN)

A simple Convolutional Neural Network (CNN) built with PyTorch to classify images of three fruits:

- 🍎 Apple
- 🍌 Banana
- 🍊 Orange

The project is provided as a Jupyter Notebook that covers dataset preparation, model training, evaluation, and prediction on custom images.

---

## Features

- CNN implemented using PyTorch
- Data augmentation
- Model evaluation
- Accuracy and loss visualization
- Predict on custom images
- Saves the trained model (`fruit_cnn.pth`)

---

## Project Structure

```
.
├── Fruit_Image_Classifier.ipynb
├── requirements.txt
└── README.md
```

---

## Installation

Clone the repository:

```bash
git clone <repository-url>
cd <repository-name>
```

Create a virtual environment (optional):

```bash
python -m venv venv
```

Activate it:

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Run

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```
Fruit_Image_Classifier.ipynb
```

Run all cells from top to bottom.

---

## Dataset

The notebook automatically downloads a small subset of the Fruit Images Dataset the first time it is executed.

Classes:

- Apple
- Banana
- Orange

---

## Results

The model typically achieves very high accuracy on the provided dataset because the images are clean and consistent.

The trained model is saved as:

```
fruit_cnn.pth
```

---

## Custom Image Prediction

You can test the trained model on your own fruit images by specifying the image path in the final section of the notebook.

---

## Requirements

- Python 3.9+
- PyTorch
- torchvision
- matplotlib
- scikit-learn
- NumPy
- Pillow
- Jupyter Notebook

Install everything with:

```bash
pip install -r requirements.txt
```

---

## License

This project is available for educational purposes.