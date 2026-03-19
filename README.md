# 🚗 Driver Drowsiness Detection System

Real-time system to detect driver fatigue, yawning, and distractions using computer vision. Sends alerts via sound, email, and WhatsApp.

## ✨ Features
- Eye blink & yawn detection (EAR, MAR)
- Fatigue detection (PERCLOS)
- Detects phone use, smoking, drinking
- Real-time camera with GUI
- Alarm + Email + WhatsApp alerts

## 🛠️ Tech
Python, OpenCV, PySide2, Dlib, PyTorch (YOLO), Twilio

## ▶️ Run
git clone https://github.com/your-username/project.git  
cd project  
pip install opencv-python numpy torch dlib imutils PySide2 playsound twilio  
python main.py  

## ⚠️ Notes
- Add model files in `weights/`
- Configure email & Twilio credentials
- Connect webcam

## 👨‍💻 Author
- Pannaga H G
