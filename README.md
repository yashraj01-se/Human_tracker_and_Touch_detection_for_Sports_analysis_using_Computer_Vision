⚽ Touch Detection in Football using Computer Vision
📌 Overview

This project detects the exact moment a player’s foot makes contact with the ball in a football video. Using OpenCV, Mediapipe Pose Estimation, and YOLO object detection, the system tracks both the ball and the player’s movements, then calculates the distance between the foot and the ball to determine a “touch event.”

This project can be extended to sports analytics, such as player performance tracking, event-based video highlights, and biomechanical analysis.

🚀 Features

Detects player’s pose (foot position) using Mediapipe.

Detects and tracks the football using YOLOv8.

Calculates distance between foot and ball frame-by-frame.

Flags a “Touch Detected” event when the distance threshold is reached.

Supports video input for analysis and visualizes detections with bounding boxes and markers.

🛠️ Tech Stack

Programming Language: Python

Computer Vision: OpenCV

Pose Estimation: Mediapipe

Object Detection: YOLO (Ultralytics YOLOv8)

Visualization: Matplotlib
