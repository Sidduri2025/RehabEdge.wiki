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


##3. Development Environment Setup
Prerequisites

#Install the following software:

Git
Node.js (LTS version)
MySQL Server
Android Studio
Google Chrome (for testing APIs if needed)
Step-by-Step Setup
#1. Clone the Repository
git clone <YOUR_REPO_LINK>
cd rehabedge
#2. Install Backend Dependencies
cd backend
npm install
#3. Configure Environment Variables

Copy .env.example and rename it to .env

Update the following values:

DATABASE_URL (your MySQL connection string)
JWT_SECRET (any secure random string)
EMAIL_USER and EMAIL_PASS (for email services)
4. Set Up Database
Create a MySQL database named:
rehabedge
Run Prisma migrations:
npx prisma migrate dev
(Optional) Seed the database:
npx prisma db seed
#5. Start Backend Server
npm run dev

Backend will run on:

http://localhost:5000