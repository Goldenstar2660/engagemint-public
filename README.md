# Engagemint

Engagemint is a real-time classroom engagement tracker that helps educators see whether a lesson is landing while they are still teaching. It combines a Raspberry Pi camera, on-device ML inference, Firebase-backed session data, and a React dashboard to turn classroom behavior signals into live engagement trends and post-session feedback.

**🥇 1st place at Mac-a-thon 2026 out of 300+ participants**

<!-- TODO: Add demo GIF or screenshot here -->

<!-- Assumption to review: Mac-a-thon date/location/theme details are based on the prompt. Add exact details if you want them named. -->
<!-- Assumption to review: Team names are inferred from git authors plus Devpost context; replace with the official hackathon roster if needed. -->

## Why It Matters

Teachers usually have to choose between teaching the room and tracking how the room is responding. Engagemint gives them a lightweight feedback loop: start a session, watch engagement update in real time, then review trends, notes, and summaries afterward. The interesting engineering constraint was making that loop work across physical hardware, ML inference, cloud data, and a web UI during a hackathon.

## How It Works

```mermaid
flowchart LR
  Camera[Pi Camera] --> Device[Raspberry Pi app]
  Device --> TFLite[TFLite classifier]
  TFLite --> Score[Engagement score]
  Score --> Firestore[(Firestore)]
  Frontend[React dashboard] --> API[Cloud Functions API]
  API --> Firestore
  API --> Commands[(Device commands)]
  Commands --> Device
```

The frontend sends start/end requests through Firebase Cloud Functions. The Raspberry Pi receives those commands, captures frames, runs a TensorFlow Lite classifier locally, converts detections into a 0-100 engagement score, and writes live ticks to Firestore. The dashboard reads that data back for live charts, previous-session views, comments, and AI-assisted summaries.

## Tech Stack

- **Frontend:** React 19, Vite, React Router 7, Tailwind CSS 4, Material UI, MUI X Charts
- **Backend:** Node.js 22, Express, Firebase Cloud Functions, Firebase Admin SDK
- **Data/Auth:** Firestore, Firebase Authentication
- **ML / Edge:** Raspberry Pi, Pi Camera, Python, TensorFlow Lite Runtime, NumPy, Pillow
- **Testing/Tooling:** Pytest, ESLint, Firebase Emulator Suite, Vercel

## Technical Highlights

- **Edge-first inference:** camera frames are processed on the Raspberry Pi, so the cloud receives engagement scores instead of raw video.
- **Hardware-to-web control loop:** the browser can start and stop a physical classroom device through Firebase command documents, avoiding direct network exposure of the Pi.
- **Configurable scoring:** model labels such as note-taking, looking at the board, phone usage, and head-down posture are mapped into weighted engagement scores.
- **Live dashboard smoothing:** the frontend updates every second and uses a short moving average so the trend is readable without hiding real-time changes.

## Run It Locally

### Frontend

```bash
cd EngageMintFrontend
npm install
npm run dev
```

Optional: set `VITE_API_BASE_URL` to point at a local Firebase Functions emulator. Otherwise the frontend uses the deployed API URL.

### Firebase Functions API

```bash
npm --prefix functions install
firebase emulators:start --only functions
```

Environment variables:

- `FIREBASE_WEB_API_KEY` for login support
- `GEMINI_API_KEY` for Gemini-backed summaries; without it, the API uses fallback summaries

### Raspberry Pi Device Pipeline

Requires a Raspberry Pi 5, Raspberry Pi OS Bookworm, Pi Camera Module v2 or v3, internet access for Firestore, a Firebase service account key, and the exported TFLite model files. No GPU is required.

```bash
cd EngageMintBackend
python3 -m venv --system-site-packages .venv
source .venv/bin/activate
pip install -r requirements.txt
sudo apt update
sudo apt install -y python3-picamera2
export GOOGLE_APPLICATION_CREDENTIALS="$PWD/config/service-account-key.json"
python -m engagement_monitor
```

The device app supports local keyboard commands (`s`, `e`, `q`) and remote start/end commands from the web dashboard.

### Tests

```bash
cd EngageMintBackend
pip install -r requirements-dev.txt
pytest tests -v

cd EngageMintFrontend
npm run lint
npm run build
```

## Credits

Built by the Engagemint team at GDG McMaster Mac-a-Thon 2026: Derek Chen, Jun Li, Matthew Wang, and Henry Zhao.
