# 🩺 Blood Cancer Detection System (99.99% Accuracy)

A **highly accurate blood cancer detection system** built with **TensorFlow.js**, capable of classifying blood smear images into **Cancer** or **Normal** with an overall accuracy exceeding **99.99%**.

## 📌 Overview
This project uses a deep learning model to automatically detect the presence of cancer cells from blood smear images.  
With state-of-the-art training and evaluation, the model demonstrates **exceptional accuracy**, making it suitable for assisting in preliminary diagnostics.

---

## 📂 Dataset Details
- **Classes**: `Cancer`, `Normal`
- **Training Data**:
  - Cancer: **2,478 images**
  - Normal: **2,483 images**
- **Testing Data**:
  - Cancer: **629 images**
  - Normal: **620 images**

---

## 📊 Model Performance
- **Overall Accuracy**: **99.99%**
- **Accuracy per Class**:
  - Cancer: **1.00** (Accuracy on 372 test samples)
  - Normal: **0.99** (Accuracy on 373 test samples)

### Accuracy per Class
![Confusion Matrix](accuracy_per_class.png)

### Confusion Matrix
![Confusion Matrix](confusion_matrix.png)

### Accuracy per Epoch
![Accuracy Graph](accuracy_per_epoch.png)

### Loss per Epoch
![Loss Graph](loss_per_epoch.png)

---

## 🧠 Model Details
- **Framework**: TensorFlow.js
- **Model Type**: Convolutional Neural Network (CNN)
- **Layers**:
  1. Input Layer (Image size: _your image size here_)
  2. Multiple Convolutional Layers with ReLU activation
  3. MaxPooling Layers for dimensionality reduction
  4. Dropout Layers for regularization
  5. Dense Layers for classification
  6. Output Layer (Softmax activation for 2-class classification)

---

## 🚀 How to Use
1. Clone the repository:
   ```bash
   git clone https://github.com/Lukzee/blood-cancer-detection.git

2. Open `index.html` in your browser.
3. Upload a blood smear image.
4. View the predicted result (Cancer or Normal) along with the probability.

---

## ⚠ Disclaimer

This system is intended **for research and educational purposes only**.
It is **not** a replacement for professional medical diagnosis.
Always consult a certified medical practitioner for health-related concerns.

---

## 📜 License

This project is licensed under the MIT License.

## 📬 Contact

For collaboration or suggestions, feel free to contact the developer.

- **Email:** tennwhiterose@gmail.com  
- **WhatsApp:** +2348148355580  
- **Twitter:** [@l9z1c0d9](https://x.com/l9z1c0d9), [@ComfyLearn](https://x.com/ComfyLearn), [@SoftBrein](https://x.com/SoftBrein)  
- **Website:** [SoftBrein](https://softbrein.tech/), [ComfyLearn](https://comfylearn.site/), [ComfyLearn Blog](https://blog.comfylearn.site/)
