# Smart Attendance System Using Facial Recognition

## Problem Statement

Traditional attendance marking is time-consuming and prone to proxy attendance.
This project verifies student identity via facial recognition, blocks photo/video
spoofing through liveness detection, restricts marking to within 30 meters of the
classroom, and requires a daily-rotating PIN — before logging attendance automatically
to Google Sheets.

## Tech Stack

- Frontend: React + Vite (PWA)
- Face detection, landmarks, recognition: face-api.js (TensorFlow.js)
- Liveness detection: custom Eye Aspect Ratio (EAR) blink detection
- Database: Firebase Firestore
- Geofencing: Haversine formula via browser Geolocation API
- Attendance log: Google Sheets via Apps Script
- Hosting: Vercel

## How It Works

1. **Teacher Dashboard** — enroll students (name, email, live face capture),
   regenerate the daily PIN.
2. **Student Attendance** — checks location (within 30m), then email + PIN,
   then live face verification with blink-based liveness, then writes to
   Google Sheets only if every check passes.

## Setup

1. Clone the repo, run `npm install`
2. Add your Firebase config to `src/firebase/config.js`
3. Add your Apps Script deployment URL to `src/utils/sheets.js`
4. Place face-api.js model files in `public/models`
5. `npm run dev`

## Known Limitations

- No authentication distinguishing teacher vs. student access — anyone with
  the app URL can reach the teacher dashboard. Firestore rules validate data
  shape but not requester identity.
- Liveness detection (blink check) can be defeated by a video replay of a
  real blink, since it's a known limitation of single-camera RGB-only
  liveness systems without depth sensing or randomized challenges.
- Indoor GPS accuracy (commonly 10-50m) can occasionally cause false
  rejections near the radius boundary.

## 👥 Team

| Member                | Contribution                                                           |
| --------------------- | ---------------------------------------------------------------------- |
| **Suhail Akthar S M** | Computer Vision Engine — Face Detection, Face Matching & Liveness      |
| **Hariharan R**       | Frontend, Camera UI & PWA                                              |
| **Devendiran K**      | Backend, Firebase, Geolocation, PIN System & Google Sheets Integration |

---

## 📸 Project Screenshots

### 1. Home / Landing Page

<p align="center">
   <img width="1195" height="704" alt="image" src="https://github.com/user-attachments/assets/dce565a5-523f-44f1-9ad6-eb1894fd6996" />
</p>

### 2. Teacher Dashboard

<p align="center">
   <img width="1202" height="705" alt="image" src="https://github.com/user-attachments/assets/aa8e3466-14e1-418a-908b-2fd9f090bd2f" />
</p>

### 3. Face Capturing

<p align="center">
  <img width="1200" height="706" alt="image" src="https://github.com/user-attachments/assets/095ee42e-1ceb-46c8-b72c-2efbff01b738" />
</p>

### 4. Student Dashboard

<p align="center">
  <img width="1196" height="356" alt="image" src="https://github.com/user-attachments/assets/460d8b27-b464-47e2-8e45-4bea99d968e0" />
  <img width="1202" height="390" alt="image" src="https://github.com/user-attachments/assets/baab0e34-1b12-4abe-bf9d-74eaec886a14" />
</p>
