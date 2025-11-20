<h1>Project Description</h1>

This project is a Face Detection and Recognition System developed using Python, OpenCV, and a trained deep-learning model. It automates the process of detecting human faces in real time and recognizing specific individuals based on the dataset stored in the project’s images folder. The system uses both classical computer-vision techniques (Haarcascade) and a trained neural-network model (final_model.h5) to improve accuracy.The project workflow includes collecting raw face images, cleaning and consolidating the data, training a face-recognition model, and finally running a real-time recognition script. Overall, it provides a complete pipeline from image collection to prediction.

<h1>Objective</h1>

The main objectives of this project are:
->To design a reliable system that can automatically detect faces from a live webcam feed.

->To create a dataset of face images and preprocess them for training.

->To train a deep-learning model capable of recognizing individuals with good accuracy.

->To implement a real-time recognition script that identifies a person instantly.

->To demonstrate how face-based authentication systems work in real-world applications.

<h1>Dataset</h1>

->The dataset is stored in the “images” folder.

->It contains multiple subfolders, each representing a different person. Each subfolder includes multiple face images collected using collect_data.py.The images are captured under different angles and lighting conditions to improve model robustness.

->The dataset is later processed and combined using the consolidated_data.py script.

<h1>Python Source Files</h1>

->collect_data.py – Captures face images from webcam and stores them in the images folder.

->consolidated_data.py – Reads all collected images, labels them, cleans them, and prepares them for model training.

->recognize.py – Loads the trained model and uses webcam feed for real-time face detection and recognition.

->haarcascade_frontalface_default.xml – Pretrained OpenCV classifier for initial face detection.

->final_model.h5 / final50.h5 – Saved deep-learning models used for recognition.

<h1>Results</h1>

The system successfully detects faces in real time and recognizes trained individuals with stable accuracy. It draws bounding boxes around faces and displays the identified person’s name on screen.

<h1>Conclusion</h1>

This project demonstrates a complete and practical approach to face detection and recognition. By combining OpenCV and a trained deep-learning model, it achieves reliable performance suitable for security systems, attendance tracking, and identity verification applications.
