# Real-Time Face Detection Using OpenCV and Python

## Overview
A real-time face detection application developed using Python and OpenCV. The program accesses the laptop's built-in webcam to capture live video and detect human faces using the Haar Cascade Classifier.

Detected faces are highlighted with rectangular bounding boxes on the live video feed.

## Features
- Real-time face detection using a laptop webcam.
- Detection of multiple faces.
- Face highlighting using rectangular bounding boxes.
- Live video processing and display.
- Simple keyboard control to exit the application.

## Technologies Used
- Python
- OpenCV (cv2)
- Haar Cascade Classifier

## Requirements
- Python 3.x
- OpenCV
- Laptop with a working webcam

## Installation

Install the required OpenCV library:

```bash
pip install opencv-python
```

## Usage

1. Clone or download this repository.
2. Navigate to the project directory.
3. Run the Python program:

```bash
python face_detection.py
```

4. The webcam will start, and detected faces will be highlighted with bounding boxes.
5. Press **'q'** to close the application.

## Working Principle

1. Captures live video frames using OpenCV's `VideoCapture()`.
2. Converts each frame into grayscale for efficient processing.
3. Uses the pre-trained Haar Cascade Classifier to detect faces.
4. Draws rectangular bounding boxes around detected faces.
5. Displays the processed video feed in real time.

## Applications
- Computer vision applications.
- Webcam-based monitoring systems.
- Human-computer interaction.
- Basic facial detection systems.

## Future Improvements
- Face recognition and identification.
- Eye detection and facial landmark tracking.
- Integration with attendance management systems.

## Author
George Sunibabu

github- georgesbm