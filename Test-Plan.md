
# Test plan  

## Group #4 Project Title: RehabEdge – Remote Physical Therapy System  

**Team members:** Jhansi Akshara, Vaishnavi, Praneetha, Chaithanya  
2026.3  

**The test plan GitHub Link:**  
https://github.com/Sidduri2025/RehabEdge/wiki/Test-Plan  

---

## Introduction  

RehabEdge is a remote physical therapy application designed to help patients perform exercises from home. The system uses camera-based posture detection to guide patients and ensure correct movements during therapy sessions. It also provides a dashboard for doctors to monitor patient progress and performance. The application aims to improve accessibility and effectiveness of physical therapy services. This test plan outlines how the system will be tested to ensure all functionalities work correctly and reliably.  

---

## Purpose of the Document  

This document defines the testing strategy for the RehabEdge application. It describes how the system’s functional requirements will be validated to ensure that all features work correctly and meet user expectations. The purpose of this test plan is to provide a clear understanding of the testing scope, methods, tools, and deliverables.  

It also helps in identifying defects early, improving system reliability, and ensuring smooth interaction between different components such as the user interface, backend services, and camera-based posture detection. Additionally, this document serves as a reference for the development and testing team to follow a structured and consistent approach throughout the testing process.  

---

## Summary of the Goals of the Test Plan  

- Validate patient account creation, login, and profile management  
- Ensure therapy sessions and exercise tracking work correctly  
- Verify camera-based posture detection functionality  
- Ensure doctor dashboard displays correct patient data  
- Validate system behavior for valid and invalid inputs  

---

## Constraints  

- Limited time for testing due to academic deadlines  
- AI posture detection accuracy cannot be fully validated  
- Testing depends on device camera availability  
- No real patient data is available (only test data used)  
- Requires internet connection for some features  

---

## References  

- Functional Requirements Document (RehabEdge)  
- Wiki Link: https://github.com/Sidduri2025/RehabEdge/wiki/Functional-Requirements-List-%E2%80%90-Final-%E2%80%90-Group-4  

---

## Features to be Tested  

| Feature | Description | Requirements |
|--------|-------------|-------------|
| User Authentication | Patient and doctor signup, login, and authentication | FR1, FR5, FR6 |
| User Account Management | Update profile details, change password, and delete account | FR2, FR3, FR4 |
| Notification System | Sending reminders, alerts, and appointment notifications | FR7, FR12, FR18 |
| Therapy Session Management | Doctors assign therapy exercises to patients and manage therapy sessions | FR8 |
| Exercise Data Management | Storing exercise history and session details | FR9 |
| Doctor Dashboard | Viewing patient progress and historical data | FR10, FR16 |
| Reporting System | Generating visual reports and weekly summaries | FR14, FR15 |
| Exercise Plan Management | Doctors set personalized exercise plans for patients | FR17 |
| Security Management | Ensuring password protection and secure storage | FR13 |

---

## Features NOT to be Tested  

| Feature | Description | Reason |
|--------|-------------|--------|
| AI Posture Detection Accuracy (FR11) | Accuracy of body posture detection using camera | Depends on AI and real-world conditions; only manual visual check will be done |
| Camera-Based Exercise Monitoring (FR8) | Capturing exercise sessions using device camera | Camera behavior and posture capture are tested manually and cannot be fully validated |
| Real-Time Accuracy of Exercise Feedback | Precision of feedback during exercises | Depends on camera quality, lighting, and user movement |
| System Compatibility (FR19, FR20) | Application support on different Android devices and browsers | Tested only through manual testing on limited devices and browsers; full compatibility cannot be ensured |
| Performance Testing | System behavior under heavy load | Limited time and resources; no load testing tools available |

---

## Approach  

### Tools  

**API Testing (Postman)**  
Used to test backend APIs by sending HTTP requests (GET, POST, PUT, DELETE)  
Helps in validating request/response data and checking API functionality  

**Web Testing (Chrome / Edge Browser)**  
Used to test application UI, navigation, and user interactions  
Helps in verifying overall system behavior  

**Mobile Testing (Device Camera)**  
Used to test camera-based features such as posture detection  
Helps in manually verifying camera functionality during therapy sessions  

**Manual Testing**  
Used to test application features like login, signup, and therapy flow  
Helps in validating real-time user interactions and system behavior  

---

### Methods  

**API Testing**  
Backend APIs are tested using Postman to verify functionality and data handling  

**Manual Testing**  
System features are tested manually to ensure correct behavior, especially for UI and camera-based features  

---

## Test Deliverables  

### Test Cases  

**General cases:**  
Normal user actions to verify that the main functionality works correctly, such as signup, login, updating profile, assigning therapy plans, viewing progress, and generating reports.  

**Error cases:**  
Checking how the system behaves when invalid data is entered, such as wrong login credentials, empty required fields, invalid password updates, or incomplete therapy inputs.  

**Edge cases:**  
Testing boundary and special conditions, such as long text inputs, missing camera permissions, no assigned therapy plans, empty dashboard data, and unusual user actions.  

---

### How It Will Be Tested  

- **Manual Testing:** Used to check user interface behavior, therapy session flow, posture feedback display, notifications, and doctor dashboard features.  
- **API Testing:** Used to test backend APIs with Postman by sending requests and validating responses, status codes, and stored data.  
- **Browser Testing:** Used to verify the web dashboard in Chrome and Edge.  
- **Mobile Testing:** Used to verify patient-side features on mobile, including exercise sessions, reminders, and camera-based posture support.  

---

### Pass/Fail Criteria  

- A test case passes if the feature gives the expected output for valid inputs and handles invalid or edge-case inputs correctly.  
- A test case fails if the feature does not give the expected result, shows incorrect behavior, crashes, or does not handle invalid inputs properly.  
- For API testing, a test passes if the correct response, data, and status code are returned.  
- For manual testing, a test passes if the feature works correctly from the user’s point of view without errors.  

---

# 7. Test Cases  

## 7a) Patient Workflow  

### Authentication Tests  

| TC_ID | Description | Steps | Expected Result | Platform | Test Type | Status |
|------|-------------|-------|----------------|----------|-----------|--------|
| TC_01 | Patient Signup | Open signup → Enter valid details → Submit | Account created successfully | Web/Mobile | Functional | Done |
| TC_02 | Valid Login | Enter valid credentials → Click login | Dashboard displayed | Web/Mobile | Functional | Done |
| TC_03 | Invalid Login | Enter wrong password → Click login | Error message shown | Web/Mobile | Functional | Done |
| TC_04 | Logout | Click logout | Redirected to login page | Web/Mobile | Functional | Done |
| TC_25 | Signup – Duplicate Email | Enter existing email → Submit | Error: Email already in use | Web/Mobile | Functional | Not Done |
| TC_26 | Signup – Empty Fields | Leave fields blank → Submit | Validation errors shown | Web/Mobile | Functional | Not Done |
| TC_27 | Login – Empty Fields | Leave both fields blank → Login | Validation errors on both fields | Web/Mobile | Functional | Not Done |
| TC_28 | Login – Unregistered Email | Enter unknown email → Login | Error: Account not found | Web/Mobile | Functional | Not Done |

---

### Profile Management Tests  

| TC_ID | Description | Steps | Expected Result | Platform | Test Type | Status |
|------|-------------|-------|----------------|----------|-----------|--------|
| TC_05 | Update Profile | Edit profile → Save changes | Profile updated successfully | Web/Mobile | UI | Done |
| TC_06 | Change Password | Enter old & new password → Submit | Password updated | Web/Mobile | Functional | Done |
| TC_07 | Delete Account | Click delete → Confirm | Account removed | Web/Mobile | Functional | Done |
| TC_29 | Change Password – Mismatch | Enter mismatched new/confirm passwords → Submit | Error: Passwords do not match | Web/Mobile | Functional | Not Done |
| TC_30 | Change Password – Weak | Enter weak password “123” → Submit | Error: Password too weak | Web/Mobile | Functional | Not Done |
| TC_31 | Cancel Account Deletion | Click Delete → Cancel | Account is NOT deleted | Web/Mobile | Functional | Not Done |
| TC_39 | Update Profile – Invalid Phone | Enter invalid phone “abc-xyz” → Save | Error: Invalid phone number format | Web/Mobile | Functional | Not Done |

---

### Therapy & Exercise Tests  

| TC_ID | Description | Steps | Expected Result | Platform | Test Type | Status |
|------|-------------|-------|----------------|----------|-----------|--------|
| TC_08 | View Assigned Therapy | Login → Open therapy section | Assigned exercises displayed | Web/Mobile | Functional | Done |
| TC_09 | Perform Exercise Session | Start session → Complete exercise | Session recorded successfully | Web/Mobile | Functional | Done |
| TC_10 | Camera Capture | Start session → Enable camera | Camera opens and captures posture | Web/Mobile | Manual | Done |
| TC_11 | Posture Feedback Display | Complete exercise | Posture score displayed | Web/Mobile | Manual | Not Done |
| TC_32 | Incomplete Session | Start session → Exit mid-way → Check history | Session not saved or marked Incomplete | Web/Mobile | Functional | Not Done |
| TC_33 | Empty Exercise History | Log in as new patient → View history | Empty state message displayed | Web/Mobile | Functional | Not Done |

---

### Notification Tests  

| TC_ID | Description | Steps | Expected Result | Platform | Test Type | Status |
|------|-------------|-------|----------------|----------|-----------|--------|
| TC_12 | Daily Reminder | Wait for scheduled time | Reminder notification received | Mobile | Functional | Not Done |
| TC_13 | Missed Session Alert | Skip sessions | Doctor receives alert | Web/Mobile | Functional | Not Done |
| TC_14 | Appointment Notification | Schedule appointment | Notification received | Web/Mobile | Functional | Done |
| TC_42 | Reminder – Notifications Disabled | Disable device notifications → Wait for reminder | No notification delivered; no crash | Mobile | Functional | Not Done |

---

## 7b) Doctor Workflow  

### Authentication Tests  

| TC_ID | Description | Steps | Expected Result | Platform | Test Type | Status |
|------|-------------|-------|----------------|----------|-----------|--------|
| TC_15 | Doctor Signup | Enter details → Submit | Account created | Web | Functional | Done |
| TC_16 | Doctor Login | Enter credentials → Login | Dashboard displayed | Web | Functional | Done |
| TC_40 | Doctor Signup – Duplicate Email | Enter existing doctor email → Submit | Error: Email already in use | Web | Functional | Not Done |
| TC_41 | Doctor Signup – Empty Fields | Leave fields blank → Submit | Validation errors shown | Web | Functional | Not Done |

---

### Dashboard & Data Tests  

| TC_ID | Description | Steps | Expected Result | Platform | Test Type | Status |
|------|-------------|-------|----------------|----------|-----------|--------|
| TC_17 | View Patient Progress | Open dashboard | Patient progress shown | Web | Functional | Not Done |
| TC_18 | View Exercise History | Select patient | History displayed | Web | Functional | Done |

---

### Exercise Plan Management  

| TC_ID | Description | Steps | Expected Result | Platform | Test Type | Status |
|------|-------------|-------|----------------|----------|-----------|--------|
| TC_19 | Assign Exercise Plan | Select patient → Assign plan | Plan saved successfully | Web | Functional | Done |
| TC_20 | Update Exercise Plan | Modify plan → Save | Updated plan applied | Web | Functional | Done |
| TC_34 | Empty Exercise Plan | Select patient → Save plan with no exercises | Error: Plan must have at least one exercise | Web | Functional | Not Done |

---

### Reports Tests  

| TC_ID | Description | Steps | Expected Result | Platform | Test Type | Status |
|------|-------------|-------|----------------|----------|-----------|--------|
| TC_21 | Generate Report | Open reports → Generate | Report displayed | Web | Functional | Not Done |
| TC_22 | Weekly Summary | View summary | Weekly progress shown | Web | Functional | Not Done |
| TC_43 | Report – No Patient Data | Select patient with no sessions → Generate | Graceful message: No data available | Web/Mobile | Functional | Not Done |

---

### System Compatibility Tests  

| TC_ID | Description | Steps | Expected Result | Platform | Test Type | Status |
|------|-------------|-------|----------------|----------|-----------|--------|
| TC_23 | Android Compatibility | Run app on Android device | App works correctly | Mobile | Manual | Done |
| TC_24 | Browser Compatibility | Open in Chrome/Edge | App loads correctly | Web | Manual | Done |
| TC_35 | Password Hashing | Authenticate via API → Inspect profile response | Password not returned in plaintext | Web/Mobile | API | Not Done |
| TC_36 | Unauthorized Access Blocked | Send request to /api/patients without token | HTTP 401 returned; no data exposed | Web/Mobile | API | Not Done |
| TC_37 | Patient Data Isolation | Log in as Patient A → Request Patient B data | HTTP 403 returned; data not accessible | Web/Mobile | API | Not Done |
| TC_38 | Dashboard Empty State | Doctor selects new patient with no sessions | Empty state message shown; no broken UI | Web/Mobile | Functional | Not Done |

---

# 8. Pass/Fail Criteria  

### i) Functional Testing  
**Pass:** The system performs the expected action and returns correct results  
**Fail:** The system produces incorrect results or functionality does not work  

### ii) API Testing  
**Pass:** API returns correct response with valid data and status codes  
**Fail:** API returns incorrect data, errors, or fails to respond  

### iii) Manual Testing (Camera & UI)  
**Pass:** Features such as camera, posture display, and UI interactions work as expected  
**Fail:** Features do not work correctly or produce unexpected behavior  

### iv) Notification Testing  
**Pass:** Notifications are triggered and received correctly  
**Fail:** Notifications are missing, delayed, or incorrect  

### v) Compatibility Testing  
**Pass:** Application works correctly on tested devices and browsers  
**Fail:** Application does not function properly on tested devices or browsers  