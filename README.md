# 🍓 Autonomous Strawberry Detection and Service Robot

An end-to-end autonomous agricultural service robot integrated with deep learning and a mobile application feedback system. 

## 📌 Project Overview
This graduation project focuses on the seamless integration of a mobile service robot within a strawberry garden environment. The system is capable of navigating through the field autonomously, identifying strawberries, and transmitting real-time maturity data to a user-facing mobile application.

## 🏗️ System Architecture

### 1. Robotics & Simulation (ROS & Gazebo)
- Simulated a strawberry field and integrated the TurtleBot3_WafflePi robot model using **Gazebo** and **RViz**.
- Utilized Lidar for path planning, an RGB camera for environmental observation, and wheel encoders for position and velocity feedback.

### 2. Deep Learning & Computer Vision (YOLOv5)
- Implemented **YOLOv5s** network for real-time object detection and classification.
- The model was trained on a custom labeled dataset (using **LabelImg**) to differentiate between `ripe` and `unripe` strawberries.

### 3. API & Mobile Application Integration
- Built a RESTful API using **Python (Flask)** to act as an interface between the robot and the cloud.
- Integrated **Firebase Realtime Database** and **Firebase Cloud Messaging (FCM)** to store spatial coordinates and maturity levels.
- Developed a native **Android Application** using **Java** in Android Studio to provide end-users with real-time notifications and an interactive data dashboard.

## 🛠️ Tech Stack
**Robotics:** ROS, Gazebo, RViz
**Machine Learning:** Python, YOLOv5, OpenCV, LabelImg, PyTorch
**Backend & Cloud:** Flask API, Firebase Realtime Database, FCM
**Mobile:** Android Studio, Java

## 📄 Documentation
For detailed methodology, system diagrams, and performance metrics (Precision-Recall curves, Confusion Matrices), please refer to the uploaded PDF project report.
