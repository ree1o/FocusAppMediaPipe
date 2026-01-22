# FocusAppMediaPipe — AR Focus App (Privacy-First, Browser-Only)

AR Focus App is a privacy-first, computer-vision–based web application that helps you stay focused during study/work sessions. It runs **entirely in the browser** and uses real-time face tracking (and optional phone detection) to detect distraction and provide immediate feedback (visual + sound). Focus is gamified with **Health Points (HP)**, session history, and stats.

---

## Key Features

- **Real-time focus detection (on-device):**
  - Detects when you look away / lose attention using MediaPipe Face Landmarker.
  - Optional phone detection via object detection.
- **Gamification:**
  - Health Points (HP) decrease on distraction and increase while focused.
  - Session stats: focused time vs distracted time, recent history, simple analytics.
- **Pomodoro-style timer:**
  - Configurable work/break intervals.
  - Start / pause / reset / save session.
- **Privacy dashboard (built-in):**
  - No video upload, no raw frames stored (only local stats).
  - Export/delete your session stats.
- **Mini companion window (multi-tab support):**
  - A small companion window shows focus state + timer and can control the main app.
  - Helps avoid penalties when working in other tabs (optional).
- **Leaderboard (optional cloud sync):**
  - Uses Supabase for a global leaderboard + session sync (if configured).

---

## Tech Stack

- **Frontend:** React + TypeScript
- **Build tool:** Vite
- **Computer Vision:** MediaPipe Tasks Vision (`@mediapipe/tasks-vision`)
- **Charts:** Recharts
- **Icons:** lucide-react
- **Cloud (optional):** Supabase (`@supabase/supabase-js`)
- **Storage:** LocalStorage for sessions/settings (works offline)

---

## Project Structure (high level)

```txt
.
├─ components/          # UI widgets (settings, paywall, tips, etc.)
├─ pages/               # Pages (leaderboard, challenges, etc.)
├─ lib/                 # feature flags, api helpers, tips, notifications, supabase client
├─ store/               # settings store
├─ public/              # static assets (sounds, etc.)
├─ src/                 # app entry + main app logic
├─ index.html
├─ miniWindow.html      # companion mini window (BroadcastChannel)
├─ package.json
└─ vite.config.ts

```

## Getting Started (Local Development)

**1.Clone & install**

```bash

git clone https://github.com/ree1o/FocusAppMediaPipe.git
cd FocusAppMediaPipe
npm install

```

**2.Run dev server**

```bash

npm run dev

```

## Environment Variables (Supabase / optional)

**If you want leaderboard + cloud sync, create a .env file in the project root:**

```env

VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key

```

## Mini Companion Window

**This project includes miniWindow.html — a tiny “companion” UI that:**

* shows Focused / Distracted and the current timer

* sends a heartbeat to the main app

* can control the main app:

 * Start / Pause / Reset / Save

**How it works:**

Uses BroadcastChannel('arfocus-productive') to communicate with the main app.

## Privacy

**This app is designed to be privacy-first:**

* All processing runs locally in your browser.

* No video is uploaded.

* No raw frames are stored.

* Only session statistics (focused/distracted seconds, HP, timestamps) are stored locally.

* You can export or delete your session data from the UI.

## Troubleshooting

**Camera permission issues**

* Make sure your browser allows camera access for the site.

* Close other apps using the camera (Zoom/Teams/Discord).

**Black screen / camera not starting**

* Try switching browser (Chrome/Edge recommended).

* Reload the page after granting permissions.

**Supabase errors**

* Check .env variables are correct and start with VITE_.

* Restart dev server after changing .env.

## Acknowledgements

* MediaPipe Tasks Vision (Face Landmarker, Object Detector)

* React + Vite ecosystem

* Supabase (optional backend services)