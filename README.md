# 🧠 Real-Time Face Recognition System using CNN + OpenCV

This project implements a **real-time face recognition system** using a **custom-trained Convolutional Neural Network (CNN)** and **OpenCV's Haar cascade** for face detection. The system collects data, preprocesses it, trains a model using Keras, and recognizes faces from a live webcam stream (IP-based).

---

## 📂 Project Structure

```
├── collect_data.py           # Collect face images from IP camera
├── consolidated_data.py      # Preprocess, label, and save data using pickle
├── face_detection.py         # Train CNN model on collected data
├── recognize.py              # Real-time face recognition from live stream
├── final_model.h5            # Trained CNN model
├── clean data/               # Contains images.p and labels.p
├── Images/                   # Folder storing collected face images
├── haarcascade_frontalface_default.xml # OpenCV's face detector
```

---

## 🚀 Features

- Real-time face detection from IP webcam.
- Face recognition using custom-trained CNN.
- Uses Keras, OpenCV, NumPy, and scikit-learn.
- Label encoding and one-hot encoding for training.
- Stores data using Pickle format for fast loading.
- Supports easy extension to multiple persons.

---

## 🛠️ Technologies Used

| Tool/Library     | Purpose                             |
|------------------|-------------------------------------|
| Python 3         | Programming Language                |
| OpenCV (cv2)     | Face detection, image handling      |
| Keras + TensorFlow | CNN model training                |
| NumPy            | Image matrix operations             |
| Matplotlib       | Visual debugging (optional)         |
| Pickle           | Data serialization                  |
| scikit-learn     | Label encoding                      |
| IP Webcam App    | Stream phone camera as webcam       |

---

## 📸 Workflow Overview

### Step 1: Data Collection

```bash
python collect_data.py
```
- Connect your phone via IP Webcam App (ensure phone and PC are on same Wi-Fi).
- Collect 100 face images.
- Images are saved in the `Images/` folder.

---

### Step 2: Data Consolidation

```bash
python consolidated_data.py
```
- Converts images to grayscale.
- Resize to 100x100.
- Extracts labels from filenames.
- Saves as `images.p` and `labels.p` in `clean data/`.

---

### Step 3: Train the CNN Model

```bash
python face_detection.py
```
- Loads `.p` files.
- Preprocesses the data.
- Builds and trains a CNN (LeNet-inspired).
- Saves model as `final_model.h5`.

---

### Step 4: Real-Time Face Recognition

```bash
python recognize.py
```
- Captures live video feed via IP webcam.
- Detects faces in each frame.
- Preprocesses face and predicts name using trained model.
- Displays prediction on screen.

---

## 🧠 Model Architecture

> Inspired by LeNet-5

- Conv2D → ReLU → MaxPooling
- Conv2D → ReLU → MaxPooling
- Flatten
- Dense (50) → ReLU
- Dense (softmax output)

---

## 🔑 Important Notes

- Make sure your IP webcam link is correct and accessible.
- Ensure the label order in `get_pred_label()` matches training labels.
- Collected image filenames should follow this format: `name_index.jpg` (e.g., `gyan_0.jpg`).

---

## 📦 Dependencies

You can install all dependencies using:

```bash
pip install opencv-python numpy matplotlib scikit-learn tensorflow keras
```

Or create a `requirements.txt` file with the following content:

```txt
opencv-python
numpy
matplotlib
scikit-learn
tensorflow
keras
```

Then install everything using:

```bash
pip install -r requirements.txt
```


You can install all dependencies using:

```bash
pip install -r requirements.txt
```

**`requirements.txt`** should include:
```txt
opencv-python
numpy
matplotlib
scikit-learn
tensorflow
keras
```

---

## 📱 IP Webcam Setup (Android)

1. Install "IP Webcam" app from Play Store.
2. Start server → note the IP & port (e.g., `http://192.168.29.34:8080/shot.jpg`)
3. Update this URL in `collect_data.py` and `recognize.py`.

---

## 👨‍💻 Author

- **Gyana Prakash**  
- If you like this project, give it a ⭐ and feel free to fork/contribute!

---

## 📃 License

This project is licensed under the MIT License — use it freely for learning, research, and improvement.


---

## 🧪 How to Test This Project (Step-by-Step)

If someone wants to test this real-time face recognition system, follow the steps below:

### ✅ 1. Clone the Repository
```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```

### ✅ 2. Install All Dependencies
```bash
pip install -r requirements.txt
```

### ✅ 3. Set Up IP Webcam on Android
- Install **IP Webcam** app from Google Play Store.
- Connect your phone and PC to the same Wi-Fi.
- Open the app and start the server.
- Note the IP address shown (e.g. `http://192.168.29.34:8080/shot.jpg`).
- Replace this URL in both `collect_data.py` and `recognize.py`.

### ✅ 4. Collect Your Face Images
```bash
python collect_data.py
```
- It will open the webcam.
- Collect 100 face images by showing your face in front of the camera.
- Images will be saved in the `Images/` folder.

### ✅ 5. Preprocess and Save Data
```bash
python consolidated_data.py
```
- This will convert images to arrays and save them as `images.p` and `labels.p`.

### ✅ 6. Train the Face Recognition Model
```bash
python face_detection.py
```
- This script will train a CNN model and save it as `final_model.h5`.

### ✅ 7. Run Real-Time Face Recognition
```bash
python recognize.py
```
- It will start the webcam.
- Your face will be recognized in real-time with your name shown on screen.
- Press `'q'` to exit.

---

✅ That’s it! You have successfully built and tested a real-time face recognition system.
