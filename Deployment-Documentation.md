# Deployment Guide

## 1. Requirements for Deploying the Code
- Node.js hosting server
- MySQL database
- Firebase project (FCM)
- Environment variables configured
- Prisma migrations applied

---

## 2. Steps to Deploy Code to Production
1. Set up MySQL database and Firebase project
2. Configure `.env` environment variables
3. Run `npm install`
4. Apply Prisma migrations using:
   ```bash
   npx prisma migrate deploy
 Start backend server
Update Android API base URL and Firebase config
Build release APK/AAB
Sign the app and upload to Play Store