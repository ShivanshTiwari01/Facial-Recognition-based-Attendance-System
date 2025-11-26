# Facial Recognition Based Attendance System

A comprehensive facial recognition-based attendance management system built with Flask, OpenCV, and machine learning. The system automatically captures faces through a webcam, identifies registered users using a K-Nearest Neighbors (KNN) model, and maintains attendance records with timestamps.

![Python](https://img.shields.io/badge/Python-3.6+-blue.svg)
![Flask](https://img.shields.io/badge/Flask-2.0+-green.svg)
![OpenCV](https://img.shields.io/badge/OpenCV-4.0+-red.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

## 📋 Table of Contents

- [Features](#features)
- [System Architecture](#system-architecture)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Project Structure](#project-structure)
- [Usage](#usage)
- [API Endpoints](#api-endpoints)
- [How It Works](#how-it-works)
- [Screenshots](#screenshots)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## ✨ Features

### Core Functionality

- **Real-time Face Detection**: Uses Haar Cascade classifier for accurate face detection
- **Face Recognition**: Implements KNN machine learning algorithm for face identification
- **Automated Attendance**: Automatically logs attendance with timestamps when a face is recognized
- **User Management**: Complete CRUD operations for user management
- **Model Training**: Automatic model retraining when new users are added

### User Interface

- **Responsive Design**: Built with Bootstrap 5 for mobile and desktop compatibility
- **Clean Dashboard**: Real-time display of today's attendance records
- **User-Friendly Forms**: Simple interfaces for adding and managing users
- **Visual Feedback**: Live video feed during face capture and attendance marking

### Data Management

- **CSV-Based Storage**: Daily attendance records stored in CSV format
- **Organized File Structure**: Systematic storage of user face images
- **Date-Based Records**: Automatic creation of date-wise attendance files

## 🏗️ System Architecture

```
┌─────────────┐         ┌─────────────┐         ┌─────────────┐
│   Webcam    │────────▶│   OpenCV    │────────▶│     KNN     │
│   Input     │         │Face Detector│         │   Model     │
└─────────────┘         └─────────────┘         └─────────────┘
                                │                       │
                                ▼                       ▼
                        ┌─────────────┐         ┌─────────────┐
                        │   Flask     │────────▶│   CSV File  │
                        │   Server    │         │  Attendance │
                        └─────────────┘         └─────────────┘
                                │
                                ▼
                        ┌─────────────┐
                        │  Templates  │
                        │   (HTML)    │
                        └─────────────┘
```

## 📦 Prerequisites

### System Requirements

- Python 3.6 or higher
- Webcam (built-in or external)
- Windows/Linux/MacOS

### Python Libraries

- Flask 2.0+
- OpenCV (cv2) 4.0+
- NumPy 1.26+
- Pandas
- scikit-learn
- joblib

## 🚀 Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/ShivanshTiwari01/facial-recognition-attendance-system.git
cd facial-recognition-attendance-system
```

### Step 2: Create Virtual Environment (Recommended)

```bash
# Windows
python -m venv env
env\Scripts\activate

# Linux/MacOS
python3 -m venv env
source env/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Download Haar Cascade File

The `haarcascade_frontalface_default.xml` file should already be in the project. If not, download it from [OpenCV's GitHub repository](https://github.com/opencv/opencv/tree/master/data/haarcascades).

### Step 5: Run the Application

```bash
python server.py
```

### Step 6: Access the Application

Open your browser and navigate to:

```
http://127.0.0.1:5000
```

## 📁 Project Structure

```
Facial Recognition System/
│
├── app.py                              # Core application logic and helper functions
├── server.py                           # Flask routes and server configuration
├── requirements.txt                    # Python dependencies
├── haarcascade_frontalface_default.xml # Face detection classifier
├── README.md                           # Project documentation
├── .gitignore                          # Git ignore file
│
├── static/                             # Static files
│   ├── faces/                          # User face images
│   │   └── username_userid/            # Individual user folders
│   │       └── username_0.jpg          # Captured face images
│   └── face_recognition_model.pkl      # Trained KNN model
│
├── templates/                          # HTML templates
│   ├── home.html                       # Main dashboard
│   └── listusers.html                  # User management page
│
├── Attendance/                         # Attendance records
│   └── Attendance-MM_DD_YY.csv         # Daily attendance files
│
└── env/                                # Virtual environment (not in repo)
```

## 📖 Usage

### 1. Home Dashboard

The home page displays:

- Current date
- Total registered users count
- Today's attendance table with names, IDs, and timestamps
- Quick access buttons for taking attendance and adding users

**Access**: `http://127.0.0.1:5000/`

### 2. Adding a New User

**Steps**:

1. Click on "Add New User" section on the home page
2. Enter the user's name (e.g., "John")
3. Enter a unique user ID (e.g., "101")
4. Click "Add New User" button
5. The webcam will activate and capture 10 images of the user's face
6. Images are automatically saved and the model is retrained
7. Press ESC to cancel the process

**Route**: `/add` (POST)

**Storage**: Images are saved in `static/faces/username_userid/`

### 3. Taking Attendance

**Steps**:

1. Click "Take Attendance" button on the home page
2. The webcam activates and starts recognizing faces
3. When a face is recognized, the name appears on the video feed
4. Attendance is automatically logged with timestamp
5. Press ESC to stop the attendance process

**Route**: `/start` (GET)

**Output**: Attendance is logged in `Attendance/Attendance-{today's date}.csv`

### 4. Viewing All Users

**Access**: `http://127.0.0.1:5000/listusers`

Displays a list of all registered users with their names and IDs.

### 5. Deleting a User

**Steps**:

1. Navigate to the List Users page
2. Click the delete button next to the user you want to remove
3. The user's folder and all images are deleted
4. The model is automatically retrained

**Route**: `/deleteuser?user=username_userid` (GET)

## 🔌 API Endpoints

| Endpoint      | Method | Description                       | Parameters                 |
| ------------- | ------ | --------------------------------- | -------------------------- |
| `/`           | GET    | Home page with today's attendance | None                       |
| `/start`      | GET    | Start attendance taking process   | None                       |
| `/add`        | POST   | Add new user with face capture    | `newusername`, `newuserid` |
| `/listusers`  | GET    | Display all registered users      | None                       |
| `/deleteuser` | GET    | Delete a user                     | `user` (username_userid)   |

## 🔧 How It Works

### 1. Face Detection ([`extract_faces`](app.py))

```python
def extract_faces(img):
    gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
    face_points = face_detector.detectMultiScale(gray, 1.2, 5, minSize=(20, 20))
    return face_points
```

- Converts image to grayscale
- Uses Haar Cascade classifier to detect faces
- Returns coordinates of detected faces

### 2. User Registration ([`/add` route](server.py))

- Captures 10 images of the user's face
- Saves images in `static/faces/username_userid/` folder
- Each image is resized to 50x50 pixels
- Automatically triggers model training

### 3. Model Training ([`train_model`](app.py))

```python
def train_model():
    faces = []
    labels = []
    # Load all user images
    # Train KNN classifier with n_neighbors=5
    # Save model as face_recognition_model.pkl
```

- Loads all face images from `static/faces/`
- Flattens images to 1D arrays
- Trains K-Nearest Neighbors classifier
- Saves trained model using joblib

### 4. Face Recognition ([`identify_face`](app.py))

- Loads the trained KNN model
- Predicts the identity of detected faces
- Returns the username_userid of matched face

### 5. Attendance Logging ([`add_attendance`](app.py))

```python
def add_attendance(name):
    username = name.split('_')[0]
    userid = name.split('_')[1]
    current_time = datetime.now().strftime("%H:%M:%S")
    # Append to CSV if not already present
```

- Checks if user already marked present
- Logs attendance with current timestamp
- Prevents duplicate entries for the same day

## 📸 Screenshots

### Home Dashboard

![Home Page](screenshots/home.png)
_Main dashboard showing today's attendance and user registration_

### Face Capture Process

![Face Capture](screenshots/capture.png)
_Real-time face detection during user registration_

### Attendance Taking

![Attendance](screenshots/attendance.png)
_Automatic face recognition and attendance marking_

## 🐛 Troubleshooting

### Issue: Webcam not detected

**Solution**:

```python
# Try changing the camera index in server.py
cap = cv2.VideoCapture(0)  # Try 1, 2, etc. if 0 doesn't work
```

### Issue: Face not detected

**Solutions**:

- Ensure proper lighting
- Position face directly in front of camera
- Remove glasses or obstructions
- Adjust `minSize` parameter in [`extract_faces`](app.py)

### Issue: Model not found error

**Solution**:

- Add at least one user first
- The model is created after the first user registration
- Check if `face_recognition_model.pkl` exists in `static/` folder

### Issue: Attendance not logging

**Solutions**:

- Verify CSV file exists in `Attendance/` folder
- Check file permissions
- Ensure user is registered and model is trained

### Issue: Poor recognition accuracy

**Solutions**:

- Capture more images per user (increase `nimages` in [app.py](app.py))
- Ensure variety in captured images (different angles)
- Retrain the model after adding sufficient users
- Adjust KNN `n_neighbors` parameter in [`train_model`](app.py)

## 🔐 Security Considerations

- **Data Privacy**: Face images are stored locally; ensure proper access controls
- **GDPR Compliance**: Obtain user consent before capturing face data
- **Secure Storage**: Consider encrypting stored face images
- **Access Control**: Implement authentication for production deployment

## 🚀 Future Enhancements

- [ ] Add user authentication and role-based access
- [ ] Implement database storage (PostgreSQL/MongoDB)
- [ ] Add email notifications for attendance reports
- [ ] Export attendance to Excel/PDF
- [ ] Multi-face detection in single frame
- [ ] Deep learning models (FaceNet, ArcFace)
- [ ] Mobile app integration
- [ ] Cloud deployment support
- [ ] Real-time attendance dashboard with charts
- [ ] Face mask detection

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Code Style

- Follow PEP 8 guidelines for Python code
- Add comments for complex logic
- Update documentation for new features

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Shivansh Tiwari**

- GitHub: [@ShivanshTiwari01](https://github.com/ShivanshTiwari01)
- Project Link: [https://github.com/ShivanshTiwari01/facial-recognition-attendance-system](https://github.com/ShivanshTiwari01/facial-recognition-attendance-system)

## 🙏 Acknowledgments

- OpenCV for computer vision capabilities
- Flask for web framework
- scikit-learn for machine learning algorithms
- Bootstrap for UI components
- Haar Cascade classifiers from OpenCV repository

## 📞 Support

For issues and questions:

- Open an issue on GitHub
- Check [Troubleshooting](#troubleshooting) section
- Review existing issues before creating new ones

---

Made with ❤️ by Shivansh Tiwari
