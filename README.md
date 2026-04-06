# Lane Detection using OpenCV 

## 📌 Description
This project implements a lane detection system using computer vision techniques. It processes a video input, detects lane lines, and outputs a new video with highlighted lanes.

---

## 🛠️ Technologies Used
- Python
- OpenCV
- NumPy
- Matplotlib

---

## ⚙️ Features
- Edge detection using Canny algorithm
- Region of Interest (ROI) masking
- Lane detection using Hough Transform
- Real-time video frame processing
- Output video generation

---

## ▶️ How to Run

1. Install dependencies:
pip install -r requirements.txt

2. Run the script:
python detection_on_vid.py

---

## 📥 Input
- Video file (e.g., `Manhattan_Trim.mp4`)
Demo: [https://drive.google.com/drive/folders/1rx1pAQ6vzRM3QoMEFw4JBCNlgZkKJXs_?usp=drive_link]
---

## 📤 Output
- Processed video with detected lanes (`lane_detection.avi`)

---

## 💡 Notes
- Ensure the input video is in the same directory as the script
- Adjust parameters for better detection depending on the video

---

## 🚀 Future Improvements
- Improve lane accuracy using deep learning
- Add real-time camera input
- Optimize performance
