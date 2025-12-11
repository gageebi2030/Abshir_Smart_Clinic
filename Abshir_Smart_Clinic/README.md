# Abshir Smart Clinic – Vision & Hearing Flow

This repository contains a **front-end only** prototype of an Abshir-integrated smart clinic
for **driving license issue / renewal**.

## Tech Stack

- HTML5, CSS3, JavaScript (Vanilla)
- TensorFlow.js (for AI-based eye segmentation / vision quality)
- Web Audio API (for basic hearing test tones)
- Browser `localStorage` used as a temporary session store (`clinic_session`).

## Flow Overview

1. **index.html**
   - Choose service type:
     - Issue new license
     - Renew existing license
   - Stores `service_type` in `localStorage.clinic_session` and goes to `privacy.html`.

2. **privacy.html**
   - Shows privacy & consent text.
   - On accept: sets `privacy_accepted = true` then goes to `blood.html`.

3. **blood.html**
   - Blood type entry (manual or from Sehhaty in future).
   - Stores `blood_type` then goes to `vision.html`.

4. **vision.html**
   - Hybrid smart eye clinic:
     - TFJS AI-based model (`tfjs_model/model.json`) with multiple frames & quality check (mean + std).
     - Classic Snellen-like letter chart with highlighted letter per line.
   - Supports three modes:
     - `combined` (AI + chart, both must pass)
     - `ai` only
     - `chart` only
   - Saves:
     - `vision_ai_pass`, `vision_chart_pass`, `vision_pass`, `vision_mean`, `vision_std`, etc.
   - On success: goes to `hearing.html`.

5. **hearing.html**
   - Simple multi-frequency hearing test using Web Audio API (e.g. 500 / 1000 / 2000 / 4000 Hz).
   - User confirms which tones he can hear.
   - Stores `hearing_passed`.
   - Next:
     - If `service_type === "issue"` → `training.html`.
     - Otherwise (`renew`) → `payment.html`.

6. **training.html**
   - Integration placeholder for **Driving Training Center**.
   - Shows previous clinic summary and has a single button:
     - Marks `training_done = true`, `training_passed = true` (simulation)
     - Goes to `payment.html`.

7. **payment.html**
   - Final decision & summary:
     - Shows service type, blood type, vision result, hearing result, training result (if new issue).
     - If all required checks passed → "✅ Eligible to issue / renew license".
     - Else → "❌ Needs medical review / on-site testing".

8. **tfjs_model/**
   - Put your converted TFJS model here:
     - `model.json`
     - weight shard files `group1-shard\*.bin`
   - The code expects the model at: `tfjs_model/model.json`.

## How to Run Locally

1. Put your TFJS model files under `tfjs_model/`.
2. Use a static server, for example:
   - VS Code Live Server extension, or
   - `python -m http.server 8000`
3. Open in browser:
   - `http://localhost:8000/index.html`

## License

This is a prototype for hackathon / research / demo purposes only.
