# 🧪 Test Plan

## Project Details
- **Project Title:** RehabEdge – Remote Physical Therapy System  
- **Group:** #4  
- **Date:** March 2026  
- **Team Members:** Jhansi Akshara, Vaishnavi, Praneetha, Chaithanya  

🔗 **GitHub Wiki Link:**  
https://github.com/Sidduri2025/RehabEdge/wiki/Test-Plan  
:contentReference[oaicite:0]{index=0}  

---

## 📌 Introduction
RehabEdge is a remote physical therapy application designed to help patients perform exercises from home. The system uses camera-based posture detection to guide patients and ensure correct movements during therapy sessions.

It also provides a dashboard for doctors to monitor patient progress and performance. The application aims to improve accessibility and effectiveness of physical therapy services.

---

## 🎯 Purpose of the Document
This document defines the testing strategy for the RehabEdge application.

### Objectives:
- Validate functional requirements  
- Ensure system reliability  
- Identify defects early  
- Maintain structured testing process  

---

## ✅ Goals of the Test Plan
- Validate patient account creation, login, and profile management  
- Ensure therapy sessions and exercise tracking work correctly  
- Verify camera-based posture detection functionality  
- Ensure doctor dashboard displays correct patient data  
- Validate system behavior for valid and invalid inputs  

---

## ⚠️ Constraints
- Limited time due to academic deadlines  
- AI posture detection accuracy cannot be fully validated  
- Depends on device camera availability  
- No real patient data (only test data used)  
- Internet required for some features  

---

## 📚 References
- Functional Requirements Document (RehabEdge)  
- https://github.com/Sidduri2025/RehabEdge/wiki/Functional-Requirements-List  

---

## 🧩 Features to be Tested

| Feature | Description | Requirements |
|--------|------------|-------------|
| User Authentication | Signup, login | FR1, FR5, FR6 |
| Account Management | Profile update, password change | FR2, FR3, FR4 |
| Notification System | Alerts and reminders | FR7, FR12, FR18 |
| Therapy Management | Assign exercises | FR8 |
| Exercise Data | Store history | FR9 |
| Doctor Dashboard | View progress | FR10, FR16 |
| Reports | Generate summaries | FR14, FR15 |
| Exercise Plan | Personalized plans | FR17 |
| Security | Password protection | FR13 |

---

## 🚫 Features NOT to be Tested

| Feature | Reason |
|--------|--------|
| AI Accuracy | Depends on real-world conditions |
| Camera Monitoring | Only manual testing |
| Real-time Feedback | Depends on environment |
| Compatibility | Limited devices tested |
| Performance | No load testing tools |

---

## ⚙️ Testing Approach

### 🛠️ Tools
- Postman → API Testing  
- Chrome / Edge → Web Testing  
- Mobile Camera → Camera Testing  
- Manual Testing → UI & workflow  

---

### 🧪 Methods
- API Testing → Validate backend  
- Manual Testing → Validate UI & features  

---

## 📦 Test Deliverables

### ✔️ Test Cases
- General cases → Normal functionality  
- Error cases → Invalid inputs  
- Edge cases → Boundary conditions  

---

### 🔍 Testing Types
- Manual Testing  
- API Testing  
- Browser Testing  
- Mobile Testing  

---

### 🟢 Pass / 🔴 Fail Criteria
- Pass → Expected output  
- Fail → Incorrect behavior or crash  

---

# 🧑‍⚕️ Patient Workflow

## 🔐 Authentication

| TC_ID | Description | Expected Result | Status |
|------|------------|----------------|--------|
| TC_01 | Signup | Account created | Done |
| TC_02 | Login | Dashboard shown | Done |
| TC_03 | Invalid Login | Error shown | Done |
| TC_04 | Logout | Redirected | Done |

---

## 👤 Profile Management

| TC_ID | Description | Expected Result | Status |
|------|------------|----------------|--------|
| TC_05 | Update Profile | Updated | Done |
| TC_06 | Change Password | Updated | Done |
| TC_07 | Delete Account | Deleted | Done |

---

## 🏃 Therapy

| TC_ID | Description | Expected Result | Status |
|------|------------|----------------|--------|
| TC_08 | View Therapy | Exercises shown | Done |
| TC_09 | Perform Session | Recorded | Done |
| TC_10 | Camera | Works | Done |

---

## 🔔 Notifications

| TC_ID | Description | Expected Result | Status |
|------|------------|----------------|--------|
| TC_12 | Reminder | Received | Not Done |
| TC_13 | Missed Alert | Doctor notified | Not Done |

---

# 👨‍⚕️ Doctor Workflow

## 🔐 Authentication

| TC_ID | Description | Expected Result | Status |
|------|------------|----------------|--------|
| TC_15 | Signup | Created | Done |
| TC_16 | Login | Dashboard | Done |

---

## 📊 Dashboard

| TC_ID | Description | Expected Result | Status |
|------|------------|----------------|--------|
| TC_17 | View Progress | Displayed | Not Done |
| TC_18 | History | Shown | Done |

---

## 📝 Exercise Plan

| TC_ID | Description | Expected Result | Status |
|------|------------|----------------|--------|
| TC_19 | Assign Plan | Saved | Done |
| TC_20 | Update Plan | Updated | Done |

---

## 📈 Reports

| TC_ID | Description | Expected Result | Status |
|------|------------|----------------|--------|
| TC_21 | Generate | Report shown | Not Done |
| TC_22 | Weekly | Summary shown | Not Done |

---

## 💻 Compatibility

| TC_ID | Description | Expected Result | Status |
|------|------------|----------------|--------|
| TC_23 | Android | Works | Done |
| TC_24 | Browser | Loads | Done |

---

# ✅ Pass/Fail Criteria

## Functional Testing
- ✔ Pass → Correct result  
- ❌ Fail → Incorrect result  

## API Testing
- ✔ Pass → Valid response  
- ❌ Fail → Error/invalid  

## Manual Testing
- ✔ Pass → UI & camera work  
- ❌ Fail → Issues  

## Notification Testing
- ✔ Pass → Delivered  
- ❌ Fail → Missing/delayed  

## Compatibility Testing
- ✔ Pass → Works on devices  
- ❌ Fail → Issues on devices  