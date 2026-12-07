# ♻️ AI-Based Smart Waste Segregation

An AI-powered waste classification system built using **Convolutional Neural Networks (CNN) and MobileNetV2 Transfer Learning**. The application identifies different types of waste from images and provides suitable disposal recommendations.

## 📌 Project Overview

Improper waste disposal and waste mixing create environmental challenges. This project aims to make waste identification easier through image classification and provide guidance for proper waste disposal.

The system uses a pre-trained MobileNetV2 model to classify waste images into six categories.

## 🎯 Objectives

- Automate waste classification using deep learning.
- Identify different categories of waste from images.
- Provide appropriate disposal-bin recommendations.
- Promote awareness of proper waste segregation.

## ✨ Key Features

- Image-based waste classification.
- MobileNetV2 transfer learning model.
- Six waste categories.
- Prediction confidence score.
- Category-specific disposal recommendations.
- Flask-based web application.
- Separate webcam demonstration script.

## 🧠 Waste Categories

| Category | Disposal Recommendation |
|---|---|
| Cardboard | Blue Recycling Bin |
| Glass | Glass Recycling Bin |
| Metal | Metal Recycling Bin |
| Paper | Paper Recycling Bin |
| Plastic | Plastic Recycling Bin |
| Trash | General Waste Bin |

## ⚙️ Technologies Used

- **Programming:** Python
- **Deep Learning:** CNN, MobileNetV2
- **Framework:** TensorFlow / Keras
- **Backend:** Flask
- **Frontend:** HTML, CSS, JavaScript
- **Image Processing:** NumPy, Pillow
- **Development Tools:** VS Code, Jupyter Notebook, Git, GitHub

## 🏗️ Project Structure

```text
smart-waste-segregation/
│
├── data/
│   └── raw/
│       └── dataset-resized/
│
├── hardware/
│   └── rpi_inference.py
│
├── model/
│   └── mobilenetv2.keras
│
├── notebooks/
│
├── report/
│
├── results/
│   ├── class_distribution.png
│   └── sample_images.png
│
├── src/
│   ├── config.py
│   ├── data_loader.py
│   ├── model.py
│   ├── train.py
│   ├── evaluate.py
│   ├── predict.py
│   └── compare_models.py
│
├── static/
│   ├── script.js
│   └── style.css
│
├── templates/
│   └── index.html
│
├── app.py
├── test_model.py
├── webcam_demo.py
└── requirements.txt
```

## 🔄 Methodology

1. **Dataset Collection:** Collect waste images belonging to six categories.
2. **Data Preprocessing:** Resize images to 224 × 224 pixels and prepare them for model input.
3. **Model Development:** Use CNN-based learning and MobileNetV2 transfer learning.
4. **Model Training:** Train and evaluate the classification model.
5. **Prediction:** Load the trained model and classify the uploaded waste image.
6. **Recommendation:** Display the predicted category, confidence score and disposal guidance.

## 🚀 Installation and Execution

### 1. Clone the repository

```bash
git clone https://github.com/roushani191/smart-waste-segregation.git
```

### 2. Navigate to the project directory

```bash
cd smart-waste-segregation
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the environment

**Windows:**

```bash
venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
pip install Flask
```

### 6. Run the application

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000/
```

## 📊 Results

The trained model predicts one of the six waste categories and provides a corresponding disposal recommendation.

Dataset visualization:

![Sample Waste Images](results/sample_images.png)

![Class Distribution](results/class_distribution.png)

## 🔮 Future Enhancements

- Improve classification accuracy with additional training data.
- Extend the system to identify multiple waste objects in one image.
- Integrate IoT-enabled smart waste bins.
- Enhance real-time waste detection.
- Explore deployment on edge devices such as Raspberry Pi.

## 👩‍💻 Project Information

**Project Type:** Academic Minor Project

**Domain:** Artificial Intelligence and Machine Learning

**GitHub Repository:** [Smart Waste Segregation](https://github.com/roushani191/smart-waste-segregation)

---

⭐ If you find this project interesting, feel free to explore the repository!
