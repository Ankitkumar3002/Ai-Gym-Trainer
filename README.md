# AI Gym Trainer

An AI-powered, real-time workout coach that uses MediaPipe pose landmarks and OpenCV to count repetitions, analyze exercise form, and provide corrective voice coaching in the browser.

[**Live Demo**](https://ai-realtime-gym-coach.streamlit.app/) · [**Project Folder**](./ai-gym-coach-main) · [**Landing Page**](./ai-gym-coach-main/LandingPage)

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Streamlit](https://img.shields.io/badge/Streamlit-1.54-red)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Pose-green)
![License](https://img.shields.io/badge/license-Unspecified-lightgrey)

## Overview

AI Gym Trainer turns a standard webcam into a real-time workout assistant. It detects a user's pose, runs exercise-specific angle and alignment checks, updates rep and set counts, and uses Groq and text-to-speech to deliver short coaching cues.

The repository contains two parts:

- **Main App** — the Streamlit workout application
- **Landing Page** — a standalone HTML/CSS product website

## Supported Exercises

| Exercise | Measurements and checks |
|---|---|
| Squats | Knee angle, back angle, squat depth |
| Push-ups | Elbow angle, body alignment, hip position |
| Biceps curls | Elbow angle, shoulder stability, torso swing |
| Shoulder press | Elbow angle, arm extension, back arch |
| Lunges | Front-knee angle, torso angle, balance |

## Features

- Live webcam pose tracking with skeleton overlays
- Exercise-specific rep counting and form analysis
- Configurable sets and repetitions
- Real-time Streamlit metrics for angles and form status
- Short, generated coaching feedback spoken through text-to-speech
- Session history stored locally in SQLite
- Automatic major-session cues for workout start, set completion, and workout completion
- Repositioning alerts when the subject leaves the camera frame
- Separate responsive marketing landing page

## How It Works

1. The app initializes the MediaPipe Pose Landmarker model.
2. A Streamlit WebRTC video processor receives webcam frames.
3. Each frame is mirrored and converted into a MediaPipe image.
4. Pose landmarks and body connections are drawn onto the video stream.
5. The selected exercise detector calculates joint angles and movement state.
6. Rep and set totals are synchronized with the Streamlit interface.
7. The Groq-backed coach detects form issues and returns concise spoken feedback.
8. Completed sets are saved in the local SQLite database.

## Tech Stack

- **Frontend:** Streamlit
- **Vision:** MediaPipe Pose Landmarker, OpenCV
- **Video streaming:** streamlit-webrtc
- **AI coaching:** Groq API with `llama-3.3-70b-versatile`
- **Speech:** Google Text-to-Speech through `gTTS`
- **Data:** Pandas and SQLite
- **Landing page:** HTML and CSS

## Project Structure

```text
Ai-Gym-Trainer/
├── ai-gym-coach-main/
│   ├── LandingPage/
│   │   ├── index.html
│   │   ├── style.css
│   │   └── fonts/
│   └── Main App/
│       ├── core/
│       │   └── base_exercise.py
│       ├── detectors/
│       │   ├── squat.py
│       │   ├── pushup.py
│       │   ├── biceps_curl.py
│       │   ├── shoulder_press.py
│       │   └── lunges.py
│       ├── ml_models/
│       │   └── pose_landmarker_full.task
│       ├── services/
│       │   ├── auth/
│       │   ├── coaching/
│       │   ├── config/
│       │   ├── persistence/
│       │   ├── state/
│       │   ├── tracking/
│       │   ├── ui/
│       │   └── vision/
│       ├── static/
│       ├── tutorial-info/
│       ├── main.py
│       ├── packages.txt
│       └── requirements.txt
└── README.md
```

## Requirements

- Python 3.10 or newer
- A webcam
- A modern browser
- `pip` and a virtual environment
- A Groq API key for AI voice coaching

Webcam access works on `localhost` or requires HTTPS in deployed environments.

## Local Installation

### 1. Clone the repository

```bash
git clone https://github.com/Ankitkumar3002/Ai-Gym-Trainer.git
cd Ai-Gym-Trainer
```

### 2. Enter the Streamlit app directory

```bash
cd "ai-gym-coach-main/Main App"
```

### 3. Create and activate a virtual environment

Linux/macOS:

```bash
python -m venv .venv
source .venv/bin/activate
```

Windows:

```powershell
python -m venv .venv
.venv\Scripts\activate
```

### 4. Install Python dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

On Linux, the system packages used by OpenCV are listed in `packages.txt`.

### 5. Configure Groq

Set the API key as an environment variable:

Linux/macOS:

```bash
export GROQ_API_KEY="your_groq_api_key"
```

Windows PowerShell:

```powershell
$env:GROQ_API_KEY="your_groq_api_key"
```

For Streamlit deployment, add this value under **App settings → Secrets**:

```toml
GROQ_API_KEY = "your_groq_api_key"
```

The application catches coach initialization failures, so it can still start without the API key, but voice and AI coaching feedback will be unavailable.

### 6. Run the app

```bash
streamlit run main.py
```

Open the local URL printed by Streamlit and allow browser webcam permissions.

## Using the App

1. Enter a unique username. This creates or retrieves a local SQLite user record.
2. Choose an exercise from the sidebar.
3. Set the target number of sets and repetitions.
4. Select **Start Workout**.
5. Position the full body in frame and begin the exercise.
6. Watch live skeleton and form status overlays.
7. Listen for corrective AI voice cues.
8. Select **End Workout** or complete the configured plan.
9. Review aggregated workout history below the live camera view.

## Landing Page

Preview the static landing page locally:

```bash
cd ai-gym-coach-main/LandingPage
python -m http.server 8000
```

Visit `http://localhost:8000`.

## Data Storage

Workout data is stored in `data.db`, which is created automatically under `ai-gym-coach-main/` by the exercise repository service.

The database contains:

- `users` — unique usernames and creation timestamps
- `exercises` — exercise name, completed reps and sets, duration, and timestamp

## Configuration

Exercise choices, pose connections, metric fields, and the coaching prompt are centralized in:

```text
ai-gym-coach-main/Main App/services/config/workout_config.py
```

The MediaPipe model used for pose detection is stored at:

```text
ai-gym-coach-main/Main App/ml_models/pose_landmarker_full.task
```

## Deployment Notes

For Streamlit Community Cloud or another hosted deployment:

- Provide `GROQ_API_KEY` through the platform's secret-management settings.
- Ensure the host provides OpenGL/system libraries where required.
- Use HTTPS so the browser can request webcam access.
- Preserve or mount `data.db` only when persistent storage is available.

## Limitations

- Analysis quality depends on lighting, camera placement, and full-body visibility.
- Form detection uses 2D image landmarks and should not replace a qualified coach or medical professional.
- Voice coaching requires network access to Groq and gTTS.
- The default SQLite store is intended for local or single-instance use, not concurrent production workloads.
- Rep and form thresholds are heuristic and may need tuning for different camera angles and users.

## Troubleshooting

### Webcam is unavailable

- Allow camera permissions in the browser.
- Check that no other application is using the webcam.
- Open the app using `localhost` or an HTTPS URL.

### Pose is not detected

- Improve lighting.
- Move the full body into the camera frame.
- Keep the camera level and sufficiently far away.

### Coaching or audio does not appear

- Verify `GROQ_API_KEY`.
- Confirm network access to Groq and Google TTS services.
- Check the Streamlit terminal for initialization errors.

### Import or MediaPipe errors

- Confirm the virtual environment is active.
- Reinstall dependencies with `pip install -r requirements.txt`.
- Run the app from `ai-gym-coach-main/Main App`, because the code resolves model and asset paths relative to the current working directory.

## Contributing

Contributions are welcome. Useful areas include detector accuracy, additional exercises, accessibility, deployment support, and automated tests.

1. Fork the repository.
2. Create a feature branch.
3. Make a focused change.
4. Test the Streamlit app locally.
5. Open a pull request.

## Safety

This project is for educational and personal fitness assistance. Stop exercising if you feel pain, dizziness, or unusual discomfort, and consult a qualified fitness or medical professional for personalized guidance.

## License

No license has been declared for this repository. All rights are retained by the repository owner unless a license is added.
