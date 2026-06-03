# Emotion Detection using AI 🎭

A real-time emotion detection system that uses your webcam to detect and classify human emotions using Deep Learning.

## 🔍 What it does
- Opens your webcam in real time
- Detects faces automatically
- Classifies emotions: **Happy 😊 | Sad 😢 | Neutral 😐**

## 🛠️ Technologies Used
- Python
- TensorFlow
- Keras
- OpenCV

## 📁 Project Structure
- `train.py` — Train the emotion detection model
- `test.py` — Run real-time emotion detection via webcam
- `Emotion_Detection.h5` — Pre-trained model file
- `haarcascade_frontalface_default.xml` — Face detection classifier

## 🚀 How to Run

### 1. Install dependencies
pip install tensorflow keras opencv-python numpy

### 2. Train the model (optional)
python train.py

### 3. Run emotion detection
python test.py

## 📊 Dataset
- [Kaggle Facial Expression Recognition Dataset](https://www.kaggle.com/c/challenges-in-representation-learning-facial-expression-recognition-challenge/data)

## 👨‍💻 Author
Athisayaisak
