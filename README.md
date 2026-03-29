# Face Mask Detection using Computer Vision and Deep Learning

## Project Overview
This project detects whether a person is wearing a face mask or not using computer vision and deep learning. A MobileNetV2-based model is trained on masked and unmasked face images, and the trained model performs real-time prediction using webcam input.

## Problem Statement
During public health emergencies, manually monitoring mask compliance in public spaces can be difficult. This project provides an automated way to classify faces into two categories: **with mask** and **without mask**.

## Objectives
- Build a computer vision system for mask detection.
- Train a deep learning model using labeled face images.
- Perform real-time mask detection using webcam feed.
- Demonstrate a practical use case of computer vision in health and safety.

## Technologies Used
- Python
- OpenCV
- TensorFlow / Keras
- MobileNetV2
- NumPy
- Matplotlib

## Repository Structure
```text
face-mask-detection/
│
├── dataset/
│   ├── with_mask/
│   └── without_mask/
├── screenshots/
├── train_mask_detector.py
├── detect_mask_video.py
├── requirements.txt
├── README.md
└── .gitignore
```

## Dataset Format
Create the dataset folder in this format:

```text
dataset/
├── with_mask/
│   ├── image1.jpg
│   ├── image2.jpg
│   └── ...
└── without_mask/
    ├── image1.jpg
    ├── image2.jpg
    └── ...
```

Use clear face images in both categories. Balanced classes usually give better results.

## Setup Instructions
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/face-mask-detection.git
   cd face-mask-detection
   ```

2. Create a virtual environment (recommended):
   ```bash
   python -m venv venv
   ```

3. Activate the virtual environment:
   - Windows:
     ```bash
     venv\Scripts\activate
     ```
   - macOS/Linux:
     ```bash
     source venv/bin/activate
     ```

4. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## How to Train the Model
Run:
```bash
python train_mask_detector.py
```

This will:
- load images from the dataset folder,
- train the classifier,
- save the trained model as `mask_detector_model.keras`,
- save the training graph as `training_plot.png`.

## How to Run Real-Time Detection
After training, run:
```bash
python detect_mask_video.py
```

- The webcam will open.
- Faces will be detected in real time.
- The system will display **With Mask** or **Without Mask** with confidence.
- Press `q` to close the webcam window.

## Expected Output
- Green box: **With Mask**
- Red box: **Without Mask**

Add your screenshots in the `screenshots/` folder and include them here before final submission.

## Features
- Binary classification: with mask / without mask
- Real-time webcam-based prediction
- Pretrained MobileNetV2 for efficient learning
- Easy folder-based dataset input
- Simple code structure for academic submission

## Challenges Faced
- Collecting a balanced dataset
- Handling different lighting conditions and face angles
- Avoiding incorrect detection for partially visible faces
- Ensuring the project runs smoothly on local machines

## Future Scope
- Use a larger dataset for better accuracy
- Replace Haar Cascade with a stronger face detector
- Add support for image and video file input
- Deploy as a desktop or web application

## Conclusion
This project shows how computer vision and deep learning can be combined to solve a real-world safety problem. It is a practical example of image classification and real-time inference using webcam data.

## Submission Description (under 350 characters)
This project uses computer vision and deep learning to detect whether a person is wearing a face mask or not. The model is trained on masked and unmasked face images and performs real-time detection through a webcam for health and safety monitoring.
