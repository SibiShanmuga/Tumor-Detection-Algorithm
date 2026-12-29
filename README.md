# Tumor-Detection-Algorithm

A convolutional neural network (CNN) that looks at a brain MRI scan and sorts it into one of four classes: glioma, meningioma, pituitary tumor, or no tumor.

I started this in my Machine Learning class at Virginia Tech and kept working on it afterward to see how accurate I could get a model built from scratch. The current version is 1.3.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/SibiShanmuga/Tumor-Detection-Algorithm/blob/main/model%201.3%20(Newest)/training_notebook_1.2.ipynb)

## Results

Model 1.3 gets **95.65%** of the 1,311 test images right. None of those images were used for training or validation.

| | Accuracy | Loss |
|---|---|---|
| Training (best) | 99.54% | 0.1869 |
| Validation (best) | 93.34% | 0.3596 |
| **Testing** | **95.65%** | **0.3110** |

How it does on each class in the test set:

| Class | Correct | Total | Recall |
|---|---|---|---|
| Glioma | 285 | 300 | 95.0% |
| Meningioma | 270 | 306 | 88.2% |
| No tumor | 401 | 405 | 99.0% |
| Pituitary | 298 | 300 | 99.3% |

Meningioma is the weak spot. The model calls 23 of those scans "no tumor" instead. I plan to try more augmentation to fix that.

![Training and validation curves](model%201.3%20(Newest)/accuracy_loss_metrics.png)

## Model

25 layers and about 512,000 parameters, built in TensorFlow/Keras.

- **Blocks 1 to 3:** two Conv2D layers, each followed by batch normalization, then max pooling and dropout (32, 64, and 128 filters)
- **Block 4:** one Conv2D layer with 192 filters, batch normalization, max pooling, and dropout
- **Head:** global average pooling, dropout, and a softmax layer with four outputs

To keep it from overfitting, I used image augmentation, L2 regularization, dropout, early stopping, and a learning rate that drops when validation loss stalls. Meningioma also gets a higher class weight.

## Try the trained model

You don't need to retrain anything. The trained model is in the repo.

```bash
git clone https://github.com/SibiShanmuga/Tumor-Detection-Algorithm.git
cd Tumor-Detection-Algorithm
pip install -r requirements.txt   # Python 3.10 to 3.12
```

```python
from tensorflow import keras

model = keras.models.load_model("model 1.3 (Newest)/best_brain_tumor_model.keras")
classes = ["glioma", "meningioma", "notumor", "pituitary"]

image = keras.utils.load_img("scan.jpg", target_size=(128, 128))
x = keras.utils.img_to_array(image)[None] / 255.0

prediction = model.predict(x)[0]
print(classes[prediction.argmax()], prediction.max())
```

## Train it yourself

1. Open the notebook in Colab with the badge above.
2. Turn on a GPU under Runtime > Change runtime type.
3. Add your Kaggle API key as a Colab secret named `KAGGLE_JSON`, using the full contents of `kaggle.json`.
4. Run all the cells.

The data is the [Brain Tumor MRI Dataset](https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset) on Kaggle.

## What's in here

- `model 1.3 (Newest)`: the current model, its notebook, and its charts
- `legacy models`: older versions, kept to show how the model improved

This is a student project. It isn't meant for medical use.
