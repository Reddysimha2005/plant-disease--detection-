# 🌱 Plant Disease Detection Web App (Streamlit)

This project is a **Plant Disease Detection system** built using **Deep Learning** and deployed as a **Streamlit web application**.  
Users can upload a plant leaf image and the model predicts the disease accurately.

---

## 📌 Project Description

Plant diseases reduce crop yield and quality.  
This application uses a **Convolutional Neural Network (CNN)** to classify plant leaf images and detect diseases in real time through a simple web interface.

---

## 🚀 Features

- Upload plant leaf image
- Predict plant disease using trained deep learning model
- Fast and interactive UI using Streamlit
- GPU support (if available)
- Visual output and confidence score

---

## 🛠️ Tech Stack

- Python
- TensorFlow / Keras
- Streamlit
- NumPy
- Pandas
- OpenCV
- Matplotlib

---

## 📂 Project Structure

├── main.py # Streamlit application
├── model/ # Trained model files
├── Plant_Disease_Dataset/ # Dataset (not uploaded)
├── requirements.txt
├── training_hist.json
├── README.md


---

## 📊 Dataset

Dataset used: **New Plant Diseases Dataset (Kaggle)**

🔗 Link:  
https://www.kaggle.com/datasets/vipoooool/new-plant-diseases-dataset

⚠️ **Note:**  
Dataset is not uploaded due to large size.  
Please download it manually and place it in the project folder.

---

## ⚙️ Installation & Setup

1. Clone the repository:
```bash
git clone https://github.com/Tusharbunny06/plant-disease-detection.git
Navigate to project directory:

cd plant-disease-detection
Install dependencies:

pip install -r requirements.txt
▶️ Run the Streamlit App
streamlit run main.py
