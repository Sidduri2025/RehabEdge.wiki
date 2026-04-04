

1. Tools and Services Used 

Backend 


Node.js with Express: Used for the API and server. 


MySQL Database: Primary data storage. 


Prisma ORM: Used for database management. 


JWT: Handles authentication. 


bcrypt: Used for password hashing. 


Nodemailer: Handles email services. 


node-cron: Manages scheduled reminders. 

Frontend (Web) 

HTML, CSS, JavaScript 

Mobile Application 


Android (Kotlin): Core development language. 


CameraX: Camera integration. 


MediaPipe: Posture detection. 


Retrofit & OkHttp: API communication. 


Room Database & SharedPreferences: Local storage solutions. 

Notifications 


Firebase Cloud Messaging (FCM): Used for push notifications. 

2. Project Structure 

Plaintext
rehabedge/ [cite: 25]
├── backend/        → Node.js + Express API [cite: 27]
├── android/        → Android application (Kotlin) [cite: 28]
├── prisma/         → Database schema and migrations [cite: 29]
├── assets/         → MediaPipe models and resources [cite: 30]
└── .env.example    → Environment variables template [cite: 31]
3. Development Environment Setup 

Prerequisites 

Install the following software: 

Git 

Node.js (LTS version) 

MySQL Server 

Android Studio 

Google Chrome (for testing APIs if needed) 

Step-by-Step Setup 

Clone the Repository 

Bash
git clone <YOUR_REPO_LINK> [cite: 42]
cd rehabedge [cite: 43]
Install Backend Dependencies 

Bash
cd backend [cite: 45]
npm install [cite: 46]
Configure Environment Variables 

Copy .env.example and rename it to .env. 

Update the following values: 


DATABASE_URL: Your MySQL connection string. 


JWT_SECRET: Any secure random string. 


EMAIL_USER and EMAIL_PASS: For email services. 

Set Up Database 

Create a MySQL database named rehabedge. 

Run Prisma migrations: npx prisma migrate dev. 

[cite_start](https://www.google.com/search?q=Optional) Seed the database: npx prisma db seed. 

Start Backend Server 

Bash
npm run dev [cite: 61]
The backend will run on: http://localhost:5000. 

Android Setup 

Open the android folder in Android Studio. 

Allow Gradle to sync. 

Replace google-services.json with your Firebase configuration file. 

Update the backend API URL in ApiClient.kt. 

Ensure MediaPipe model files are present in the assets folder. 

Run the application on an emulator or physical device. 

4. Running the Code for Testing 

Backend API Testing (Postman) 

Start backend server: npm run dev. 

Open Postman and test the health endpoint: GET http://localhost:5000/api/health. 


Expected response: { "status": "OK" }. 

Test Authentication APIs: 


POST /auth/register 


POST /auth/login 

Test other APIs (Patient dashboard, Reminders). 


Verify: 

Responses are correct. 

Data is stored in the MySQL database. 

Android App Testing 

Launch the app from Android Studio. 

Register and login. 

Start a therapy session. 

Test posture detection using the camera. 


Verify: 

Posture detection works (MediaPipe). 

API calls are successful. 

Notifications work (if Firebase is configured). 

5. Configuring Your Own Services 

Developers should configure their own services as follows: 


Database: Create your own MySQL database and update DATABASE_URL in .env. 


Authentication: Set your own JWT_SECRET. 


Email Services: Provide your own SMTP credentials in .env. 


Firebase: Create a Firebase project, download google-services.json, and replace the file in the Android project. 

6. Deployment Requirements 

Node.js hosting environment (e.g., Render, AWS, etc.). 

MySQL database (cloud or local). 

Firebase project (for notifications). 

Configured environment variables. 

Public domain or API URL. 

7. Production Deployment Steps 

Backend Deployment 

Set up a production MySQL database. 

Update .env with production values. 

Install dependencies: npm install. 

Run migrations: npx prisma migrate deploy. 

Start server: npm start. 

Android Deployment 

Update API base URL to the production server. 

Configure Firebase project. 

Build release version: Build → Generate Signed Bundle / APK. 

Create a signing keystore and generate the APK or AAB file. 

Upload to Google Play Store. 

8. Conclusion 

This documentation provides complete instructions for setting up, testing, and deploying the RehabEdge system. A developer with no prior environment setup can follow these steps to install, configure, and run the project successfully using their own services. 
+1