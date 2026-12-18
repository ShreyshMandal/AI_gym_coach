# 🏋️‍♂️ AI Real-time GYM Coach

An AI-powered virtual fitness coach that uses real-time computer vision and generative AI voice feedback to track workouts, count reps and sets, and correct exercise form live through your webcam.

## ✨ Key Features
- **Real-Time Pose Estimation:** Uses MediaPipe Pose Landmarker and OpenCV over WebRTC (`streamlit-webrtc`) to detect body landmarks and draw live skeleton overlays.
- **5 Supported Exercises:** Tracks **Squats**, **Push-ups**, **Bicep Curls (Dumbbell)**, **Shoulder Press**, and **Lunges** with exercise-specific joint angle and posture metrics.
- **Automated Workout Tracking:** Counts reps, tracks current set progress, and logs completed sets against your custom workout plan.
- **Proactive AI Voice Coaching:** Combines **Groq LLM** with **gTTS** (Text-to-Speech) to deliver real-time spoken cues for form corrections, workout milestones, and motivation.
- **User Accounts & Workout History:** Persists user profiles and aggregated workout sessions (reps, sets, duration, and date) in a local SQLite database.

## 🛠️ Tech Stack
- **Frontend & Streaming:** Streamlit, `streamlit-webrtc`, Custom CSS
- **Computer Vision:** MediaPipe Tasks (`PoseLandmarker`), OpenCV, NumPy
- **AI Coaching & Audio:** Groq API (LLM), gTTS (Text-to-Speech)
- **Database & Analytics:** SQLite, Pandas
