# Face Detection and Face Mesh using OpenCV and MediaPipe

## Project Description

This project implements real-time face detection and facial landmark tracking using Python, OpenCV, and MediaPipe.

The system uses a webcam to capture live video frames, detect facial features, and visualize facial landmarks in real time.

MediaPipe Face Mesh is used to identify facial landmarks and track facial movements.

## Technologies Used

- Python
- OpenCV
- MediaPipe

## Libraries

- `cv2`: Used for webcam access, image processing, color conversion, and drawing operations.
- `mediapipe`: Used for face detection and facial landmark tracking.

## Code Explanation

### 1. Import Libraries

Import OpenCV and MediaPipe for video processing and facial landmark detection.

### 2. Initialize Face Mesh

Initialize the MediaPipe Face Mesh model and drawing utilities.

The following parameters are used:

- `max_num_faces=1`: Detects one face at a time.
- `refine_landmarks=True`: Improves landmark detection around the eyes and iris.
- `min_detection_confidence=0.5`: Sets the minimum face detection confidence.
- `min_tracking_confidence=0.5`: Sets the minimum tracking confidence.

### 3. Webcam Activation

`cv2.VideoCapture(0)` accesses the default webcam and captures live video frames.

### 4. Frame Processing

Each captured frame is processed through the following operations:

- Flip the frame horizontally.
- Extract frame dimensions.
- Convert the frame from BGR to RGB.
- Send the RGB frame to the MediaPipe Face Mesh model.

### 5. Facial Landmark Detection

The Face Mesh model detects facial landmarks and tracks their positions across video frames.

With refined landmarks enabled, the model can detect up to 478 landmarks per face.

### 6. Face Tessellation

`FACEMESH_TESSELATION` connects facial landmarks to create a triangular mesh across the face.

### 7. Face Contours

`FACEMESH_CONTOURS` draws the boundaries of important facial regions, including:

- Face outline
- Eyes
- Eyebrows
- Lips

### 8. Iris Detection

`FACEMESH_IRISES` identifies and visualizes the iris regions of the eyes.

### 9. Drawing Facial Landmarks

The coordinates of each landmark are normalized between 0 and 1.

They are converted into pixel coordinates using the frame width and height.

`cv2.circle()` draws a small yellow circle at each landmark position.

### 10. Landmark Counting

`len(face_landmarks.landmark)` calculates the number of detected facial landmarks.

`cv2.putText()` displays the landmark count on the video frame.

### 11. Displaying the Output

`cv2.imshow()` displays the processed video stream in a window.

Press the `Q` key to stop the program.

### 12. Releasing Resources

- `cap.release()`: Releases the webcam.
- `cv2.destroyAllWindows()`: Closes all OpenCV windows.

## Requirements

Install the required libraries:

```bash
pip install opencv-python mediapipe
```

## Features

- Real-time webcam access
- Facial landmark detection
- Face mesh visualization
- Eye and eyebrow contour detection
- Lip contour detection
- Iris visualization
- Facial landmark counting
- Real-time facial movement tracking

## How to Run

1. Install the required libraries.
2. Open `main.ipynb` in Jupyter Notebook.
3. Run the code cells.
4. Allow webcam access if requested.
5. Press `Q` to close the camera window.

## Project Goal

The goal of this project is to explore real-time video processing, computer vision, and facial landmark detection using OpenCV and MediaPipe.
