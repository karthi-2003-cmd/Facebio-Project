# Intelligent Attendance Fraud Detection System

This is a web-based intelligent attendance system that uses Face Biometric Recognition to automatically detect and verify student identity during attendance marking.

## Features

- Student face registration
- Real-time face scan for attendance
- Fraud detection (face mismatch, multiple faces, no face)
- Admin dashboard with real-time updates
- Dark theme UI

## Tech Stack

- Frontend: Next.js, React, Tailwind CSS, face-api.js
- Backend: Next.js API Routes, Node.js
- Database: MongoDB
- Face Recognition: face-api.js

## Setup

1. Install dependencies: `npm install`
2. Ensure MongoDB is running on localhost:27017
3. Download face-api.js models to `public/models/`
4. Run development server: `npm run dev`
5. Open http://localhost:3000

## Usage

- Go to /admin to register students and view dashboard
- Go to /student to mark attendance
