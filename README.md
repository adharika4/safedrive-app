
# 🚗 SafeDrive – Real-Time Driver Drowsiness Detection

SafeDrive is an AI-powered driver safety system that detects real-time drowsiness using **CNN + MobileNetV2**, alerts the driver using an audio alarm, and provides a clean web interface built with **Next.js + TypeScript**.

---

## ⭐ Features

### 🎥 1. Real-Time Drowsiness Detection  
Uses your webcam, captures frames live, preprocesses them to 224×224, and sends them to a Flask-based ML backend.

### 🔔 2. Alarm System  
If the driver is detected as *Drowsy*, a continuous alarm plays.  
If the driver becomes *Non-Drowsy*, the alarm stops automatically.

### 🧠 3. Deep Learning Model  
- MobileNetV2 (Transfer Learning)  
- Softmax Output:  
  - `Drowsy`
  - `Non Drowsy`
- Trained on **MRL Eye Dataset** + augmented images  
- Accuracy achieved: **98–99%**

### 🌐 4. Full Frontend in Next.js  
- Live video preview  
- Start/stop detection  
- Emergency contact form  
- Custom UI using **shadcn/ui**  
- Alarm audio autoplay permission handled

### 🖥 5. ML Backend (Flask API)  
- `/predict` endpoint  
- Accepts base64 images  
- Returns final prediction  
- Preprocessing done using `tensorflow.keras.applications.mobilenet_v2.preprocess_input`

---

## 🧩 Tech Stack

### **Frontend**
- Next.js 14
- React
- TypeScript
- shadcn/ui
- lucide-react icons

### **Backend**
- Python 3.10+
- Flask
- TensorFlow / Keras
- Pillow
- NumPy

---



### 1️⃣ Clone the repository
```sh
git clone https://github.com/YOUR-USERNAME/safedrive-app.git
cd safedrive-app

