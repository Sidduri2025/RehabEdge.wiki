

##1. Tools and Services Used
Backend
•	Node.js with Express (API and server)
•	MySQL Database
•	Prisma ORM (database management)
•	JWT (authentication)
•	bcrypt (password hashing)
•	Nodemailer (email services)
•	node-cron (scheduled reminders)
Frontend (Web)
•	HTML, CSS, JavaScript
Mobile Application
•	Android (Kotlin)
•	CameraX (camera integration)
•	MediaPipe (posture detection)
•	Retrofit & OkHttp (API communication)
•	Room Database & SharedPreferences (local storage)
Notifications
•	Firebase Cloud Messaging (FCM)



##2. Project Structure
rehabedge/
│
├── backend/        → Node.js + Express API
├── android/        → Android application (Kotlin)
├── prisma/         → Database schema and migrations
├── assets/         → MediaPipe models and resources
└── .env.example    → Environment variables template

##3. Development Environment Setup
Prerequisites
Install the following software:
•	Git
•	Node.js (LTS version)
•	MySQL Server
•	Android Studio
•	Google Chrome (for testing APIs if needed)
Step-by-Step Setup
1.	Clone the Repository
                    git clone <YOUR_REPO_LINK>
                    cd rehabedge
2.	Install Backend Dependencies
                  cd backend
npm install
3.	Configure Environment Variables
            Copy .env.example and rename it to .env
           
 Update the following values:
o	DATABASE_URL (your MySQL connection string)
o	JWT_SECRET (any secure random string)
o	EMAIL_USER and EMAIL_PASS (for email services)
4.	Set Up Database
•	Create a MySQL database named:
                   rehabedge
•	Run Prisma migrations:
                  npx prisma migrate dev
•	(Optional) Seed the database:
                 npx prisma db seed
5.	Start Backend Server
                  npm run dev
•	Backend will run on:
                  http://localhost:5000

Android Setup
1.	Open the android folder in Android Studio
2.	Allow Gradle to sync
3.	Replace google-services.json with your Firebase configuration file
4.	Update backend API URL in:
ApiClient.kt
5.	Ensure MediaPipe model files are present in the assets folder
6.	Run the application on an emulator or physical device




##4. Running the Code for Testing
Backend API Testing (Postman)
1.	Start backend server:
               npm run dev
2.	Open Postman
3.	Test health endpoint:
GET http://localhost:5000/api/health
Expected response:
{ "status": "OK" }
4.	Test Authentication APIs:
•	POST /auth/register
•	POST /auth/login
5.	Test other APIs:
•	Patient dashboard APIs
•	Reminder APIs
6.	Verify:
•	Responses are correct
•	Data is stored in MySQL database

Android App Testing
1.	Launch app from Android Studio
2.	Register and login
3.	Start therapy session
4.	Test posture detection using camera
5.	Verify:
•	Posture detection works (MediaPipe)
•	API calls are successful
•	Notifications work (if Firebase configured)

##5. Configuring Your Own Services
Developers should configure their own services as follows:
Database
•	Create your own MySQL database
•	Update DATABASE_URL in .env
Authentication
•	Set your own JWT_SECRET
Email Services
•	Provide your own SMTP credentials in .env
Firebase
•	Create a Firebase project
•	Download google-services.json
•	Replace the existing file in Android project

##6. Deployment Requirements
•	Node.js hosting environment (e.g., Render, AWS, etc.)
•	MySQL database (cloud or local)
•	Firebase project (for notifications)
•	Configured environment variables
•	Public domain or API URL

##7. Production Deployment Steps
Backend Deployment
1.	Set up production MySQL database
2.	Update .env with production values
3.	Install dependencies:
                    npm install
4.	Run migrations:
                    npx prisma migrate deploy
5.	Start server:
                   npm start

##Android Deployment
1.	Update API base URL to production server
2.	Configure Firebase project
3.	Build release version:
Build → Generate Signed Bundle / APK
4.	Create signing keystore
5.	Generate APK or AAB file
6.	Upload to Google Play Store

##8. Conclusion
This documentation provides complete instructions for setting up, testing, and deploying the RehabEdge system. A developer with no prior environment setup can follow these steps to install, configure, and run the project successfully using their own services.

