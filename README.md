# 🏋️ AI Real-Time Gym Trainer & Fitness Coach

An AI-powered fitness application that uses computer vision and real-time pose estimation to track workout movements, count exercise repetitions, and provide intelligent fitness feedback.

The application helps users perform exercises with better form by analyzing body movements through a webcam and delivering real-time guidance.

## 🚀 Key Features

- **Real-Time Pose Detection:** Tracks body movements using computer vision.
- **Exercise Recognition:** Supports exercises such as squats, push-ups, dumbbell curls, shoulder presses, and lunges.
- **Automatic Rep Counting:** Detects exercise movements and counts repetitions based on body joint angles.
- **Workout Tracking:** Allows users to select exercises, sets, and target repetitions.
- **AI Fitness Coach:** Provides personalized workout guidance and exercise feedback using an LLM.
- **Voice Feedback:** Delivers spoken fitness instructions to improve the workout experience.
- **Workout History:** Stores workout information for tracking progress.
- **Interactive Interface:** Provides a user-friendly workout experience through Streamlit.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Interactive web application |
| MediaPipe | Real-time human pose estimation |
| OpenCV | Image and video processing |
| NumPy | Numerical computations and joint-angle calculations |
| streamlit-webrtc | Real-time webcam streaming |
| Groq API | AI-powered fitness coaching |
| SQLite | Workout and user data storage |
| gTTS | Text-to-speech feedback |

## 🧠 How It Works

1. **User Authentication:** Users log in to access the fitness application.
2. **Workout Selection:** Select an exercise and configure the number of sets and repetitions.
3. **Camera Activation:** The webcam captures real-time video using WebRTC.
4. **Pose Estimation:** MediaPipe detects 33 body landmarks.
5. **Movement Analysis:** Joint angles are calculated using detected body landmarks.
6. **Repetition Counting:** Exercise movement is tracked using angle-based thresholds and movement states.
7. **AI Coaching:** The Groq-powered LLM generates concise workout guidance.
8. **Voice Feedback:** Instructions are converted into speech to provide an interactive coaching experience.
9. **Workout History:** Workout data is stored in SQLite for future reference.

## 🏗️ System Architecture

```text
       User Login
           |
           v
    Select Exercise
           |
           v
    Configure Workout
           |
           v
     Webcam / WebRTC
           |
           v
    Video Frame Capture
           |
           v
   MediaPipe Pose Detection
           |
           v
   Body Landmark Extraction
           |
           v
    Joint Angle Calculation
           |
           v
    Movement Analysis
           |
           v
    Rep Counting & Tracking
           |
           v
      AI Fitness Coach
           |
           v
   Voice Feedback (gTTS)
           |
           v
    Workout History (SQLite)
```

## 💪 Supported Exercises

- Squats
- Push-ups
- Dumbbell Curls
- Shoulder Press
- Lunges

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/payalsharma336/AI-Real-Time-Gym-trainer.git
```

### 2. Navigate to the Project Directory

```bash
cd AI-Real-Time-Gym-trainer
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**macOS / Linux:**
```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure the Groq API Key

Set your Groq API key as an environment variable:

```env
GROQ_API_KEY=your_groq_api_key
```

Keep your API key private and never upload it to GitHub.

### 6. Run the Application

```bash
streamlit run main.py
```

## 📂 Project Structure

```text
AI-Real-Time-Gym-trainer/
│
├── core/
├── detectors/
├── ml_models/
├── services/
├── static/
│
├── main.py
├── requirements.txt
├── packages.txt
├── .python-version
├── .gitignore
├── data.db
└── README.md
```

## 🎯 Key Technical Concepts

- Human Pose Estimation
- Computer Vision
- Real-Time Video Processing
- Landmark Detection
- Joint Angle Calculation
- State-Based Repetition Counting
- Large Language Model Integration
- Text-to-Speech Conversion
- Real-Time WebRTC Streaming

## 🌟 Project Highlights

This project combines computer vision, AI-powered feedback, and real-time video processing to create an interactive virtual fitness coach.

It demonstrates the practical application of pose estimation, movement analysis, LLM integration, and real-time AI application development.

## 👩‍💻 Author

**Payal Sharma**

- GitHub: [@payalsharma336](https://github.com/payalsharma336)

---

⭐ If you find this project interesting, consider giving it a star!
