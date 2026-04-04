# RehabEdge – Developer Setup, Testing, and Deployment Guide

## GitHub & Wiki
- **GitHub Repository:** https://github.com/Sidduri2025/RehabEdge/wiki  
- **Wiki URL:** https://github.com/Sidduri2025/RehabEdge/wiki/Developer-Documentation  

---

## 1. Tools and Services Used

### Backend
- Node.js with Express (API and server)  
- MySQL Database  
- Prisma ORM (database management)  
- JWT (authentication)  
- bcrypt (password hashing)  
- Nodemailer (email services)  
- node-cron (scheduled reminders)  

### Frontend (Web)
- HTML, CSS, JavaScript  

### Mobile Application
- Android (Kotlin)  
- CameraX (camera integration)  
- MediaPipe (posture detection)  
- Retrofit & OkHttp (API communication)  
- Room Database & SharedPreferences (local storage)  

### Notifications
- Firebase Cloud Messaging (FCM)  

---

## 2. Project Structure

```plaintext
rehabedge/
│
├── backend/        → Node.js + Express API
├── android/        → Android application (Kotlin)
├── prisma/         → Database schema and migrations
├── assets/         → MediaPipe models and resources
└── .env.example    → Environment variables template