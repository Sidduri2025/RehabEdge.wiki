# RehabEdge – Developer Setup, Testing, and Deployment Guide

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
rehabedge/
│
├── backend/ → Node.js + Express API
├── android/ → Android application (Kotlin)
├── prisma/ → Database schema and migrations
├── assets/ → MediaPipe models and resources
└── .env.example → Environment variables template
---

## 3. Development Environment Setup

### Prerequisites
Install the following software:
- Git
- Node.js (LTS version)
- MySQL Server
- Android Studio
- Google Chrome (for testing APIs if needed)

---

### Step-by-Step Setup

#### 1. Clone the Repository
```bash
git clone <YOUR_REPO_LINK>
cd rehabedge

2. Install Backend Dependencies

