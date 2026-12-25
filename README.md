<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
  <img alt="Ahmad Badawi" src="assets/hero-light.svg" width="100%">
</picture>

Information Systems student in Bekasi, Indonesia. Most of my time goes into computer vision pipelines, applied ML tools, and mobile/web apps that have to work outside a notebook.

Right now I am cleaning up the architecture and backend security on **OopsieEats**, tuning hand-tracking stability for webcam effects, and drafting the offline-first spec for an Android study planner.

---

## Selected work

### [OopsieEats](https://github.com/ahmadbadawiTzy/OopsieEats) `active`

A nutrition tracking app split into two clients over one serverless backend: a Flutter mobile app for daily logging and a separate React/Vite CMS for staff managing food catalogs and articles.

The mobile side runs a 29-class YOLO26n TFLite model on-device (`tflite_flutter`) with manual portion confirmation, Mifflin-St Jeor calorie estimates, and Atwater macro checks. The trickier part has been keeping meal photos private without overcomplicating auth—images sit in a private Supabase bucket and are served via signed URLs from Deno Edge Functions, while Firestore rules and RBAC guard staff operations.

<sub>Dart, Flutter, TypeScript, React, TFLite, Firebase, Supabase</sub>

<br>

### [Socratica](https://github.com/ahmadbadawiTzy/Socratica) `hackathon mvp`

Built for the IBM SkillsBuild × Hacktiv8 National Hackathon around a simple frustration: generic chatbots hand students finished homework instead of helping them think through a problem.

Implemented an async FastAPI backend (SQLAlchemy async, Alembic, PostgreSQL, Argon2, strict mypy), a Next.js frontend, and Langflow + Gemini retrieval flows grounded in uploaded course materials. The main design trade-off was restraining the model to ask progressive Socratic follow-ups and escalate out-of-scope questions to instructors rather than guessing.

<sub>Python, FastAPI, TypeScript, Next.js, PostgreSQL, Langflow, Docker</sub>

<br>

### [Banana-Ripeness-AI](https://github.com/ahmadbadawiTzy/Banana-Ripeness-AI) `finished`

An image classification pipeline for four banana ripeness stages (`unripe`, `ripe`, `overripe`, `rotten`) wrapped in a small Flask web app and CLI (~20 ms inference).

My earlier Random Forest baseline (V3, 16 features) hit 93.1% test accuracy on clean photos but only survived 2 of 6 background-swap tests. Moving to multi-mask HSV + GrabCut segmentation, 41 color/texture features (RGB, HSV, GLCM, LBP, edge density, percentiles), and `HistGradientBoosting` (V4.1) brought background robustness to 6/6 with 93.68% test accuracy (0.9313 macro F1).

<sub>Python, scikit-learn, OpenCV, scikit-image, Flask</sub>

<br>

### [Hologram_Glitch_Band](https://github.com/ahmadbadawiTzy/Hologram_Glitch_Band) `experiment`

Real-time webcam hologram effects driven by MediaPipe Tasks API hand landmarks in OpenCV, split between multi-finger panels (*Finger Energy Link*) and an 11-effect ribbon mode controlled by pinch gestures.

Raw landmark streams jitter and drop for a few frames whenever fingers cross or move fast. Making it feel responsive required position smoothing, gesture hysteresis, a 250 ms hold on tracking loss (180 ms for finger-bend drops), and spring-mass damping on the band corners.

<sub>Python, OpenCV, MediaPipe, NumPy</sub>

---

## Smaller notes

- **[loopin](https://github.com/ahmadbadawiTzy/loopin)** — Flutter application backed by Supabase with integration tests and Play Store release assets.
- **[kedaiqyu](https://github.com/ahmadbadawiTzy/kedaiqyu)** — Point-of-sale and sales management app for a grocery store (*toko sembako*), built with Flutter and Supabase.
- **[fire-detection](https://github.com/ahmadbadawiTzy/fire-detection)** — Custom fine-tuned YOLO webcam detector with an anti-spoofing check (`verification.py`) looking at flicker, moire, glare, and saturation to reject fire photos shown on a phone screen.
- **[KerjaiAja](https://github.com/ahmadbadawiTzy/KerjaiAja)** — Still in design and planning (41 ADRs covering an offline-first Room database and optional on-device Gemma via LiteRT-LM). No Android application code in the repository yet.

---

## Tools I actually reach for

- **Vision & ML**: Python, OpenCV, MediaPipe, Ultralytics YOLO, scikit-learn, TFLite
- **Apps & Web**: Flutter, Dart, TypeScript, React, Next.js, FastAPI, Flask
- **Data & Infra**: Firebase, Supabase, PostgreSQL, Docker, Git, Linux

---

Elsewhere: [Portfolio](https://ahmad-badawi-dev-portfolio.vercel.app/), [LinkedIn](https://www.linkedin.com/in/ahmad-badawi-b87274410/), and [Instagram](https://www.instagram.com/1hmdbdw_/).
