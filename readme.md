Women’s Safety App — Hackathon Project

🚀 Overview

Our Women’s Safety App is a cross‑platform React Native (Expo) + Flask (Python) solution designed to keep women safe through instant SOS features, AI‑powered emotional analysis, and community/NGO reporting.
Built for a hackathon, it focuses on clarity, quick setup, and a smooth demo flow while still being ready for future scaling.

Frontend: React Native (Expo)
Backend: Flask (Python REST API)

Key Features:

SOS trigger (power button/shake)

Real‑time audio/video recording during SOS

Fake call generator & panic alarm

Chat with emotional AI chatbot

Community incident reporting & NGO portal

Safe route & live location sharing

🗂 Project Structure

women-safety-app/
│
├── frontend/ # Mobile app code (React Native/Expo)
│ ├── components/ # Reusable UI elements
│ ├── features/ # Each feature’s screens, hooks, services
│ ├── assets/ # Images, icons, sounds
│ ├── constants/ # Colors, config, strings
│ ├── hooks/ # Global reusable hooks
│ ├── services/ # API clients, notifications, location
│ └── utils/ # Helper functions
│
├── backend/ # Flask API backend
│ ├── routes/ # API endpoint definitions
│ ├── controllers/ # Request handling logic
│ ├── services/ # Business logic, integrations, AI calls
│ ├── models/ # Data models
│ ├── utils/ # Helpers (encryption, validation, geo)
│ └── data/ # Sample datasets (unsafe areas, AI test data)
│
└── README.md # This file

⚡ How to Run
Clone the repo

bash
git clone <your-repo-url>
Run the frontend

bash
cd frontend
yarn install # or npm install
expo start
Run the backend

bash
cd backend
pip install -r requirements.txt
python app.py

Thank you for reviewing our project! 💙
