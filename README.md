# computer-vision-project
Real-time animal detection system using YOLOv8 and OpenCV to identify animals from webcam video with bounding boxes and confidence scores.
# Animal Detection using YOLOv8 and OpenCV

## Overview

This project is a real-time **Animal Detection System** developed using **Python**, **OpenCV**, and **YOLOv8**.  
The application captures live video from a webcam, detects animals in the video stream, and displays:

- The detected animal name
- Detection confidence score
- Bounding box around the object

The system is designed as a simple computer vision project that demonstrates how deep learning can be used for wildlife and domestic animal monitoring.

---

## Project Objective

The main objective of this project is to build an intelligent vision-based system capable of identifying animals automatically through a camera feed.

Possible applications include:

- Wildlife monitoring
- Farm animal observation
- Forest safety systems
- Smart surveillance
- Educational AI demonstrations

---

## Features

- Real-time webcam detection
- Multiple animal recognition
- Confidence score display
- Bounding box visualization
- Lightweight YOLOv8 model
- Easy to extend for custom animals

---

## Animals Currently Detected

The current version can identify:

- Dog
- Cat
- Cow
- Horse
- Sheep
- Mouse

Additional animals can be included by training a custom dataset.

---

## Technologies Used

- Python 3.11
- OpenCV
- YOLOv8
- Ultralytics
- NumPy

---

## Project Structure

AnimalDetection/
├── animal_detect.py
├── README.md
├── requirements.txt
└── animal_env/


---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/animal-detection.git
cd animal-detection
