# Introduction
RehabEdge is a remote physical therapy application designed to help patients perform exercises from home. The system uses camera-based posture detection to guide patients and ensure correct movements during therapy sessions. It also provides a dashboard for doctors to monitor patient progress and performance. The application aims to improve accessibility and effectiveness of physical therapy services. This test plan outlines how the system will be tested to ensure all functionalities work correctly and reliably.

# Purpose of the Document
This document defines the testing strategy for the RehabEdge application. It describes how the system’s functional requirements will be validated to ensure that all features work correctly and meet user expectations. The purpose of this test plan is to provide a clear understanding of the testing scope, methods, tools, and deliverables.  

It also helps in identifying defects early, improving system reliability, and ensuring smooth interaction between different components such as the user interface, backend services, and camera-based posture detection. Additionally, this document serves as a reference for the development and testing team to follow a structured and consistent approach throughout the testing process.

# Summary of the Goals of the Test Plan
- Validate patient account creation, login, and profile management  
- Ensure therapy sessions and exercise tracking work correctly  
- Verify camera-based posture detection functionality  
- Ensure doctor dashboard displays correct patient data  
- Validate system behavior for valid and invalid inputs  

# Constraints
- Limited time for testing due to academic deadlines  
- AI posture detection accuracy cannot be fully validated  
- Testing depends on device camera availability  
- No real patient data is available (only test data used)  
- Requires internet connection for some features  

# References
- Functional Requirements Document (RehabEdge)  
- Wiki Link: https://github.com/Sidduri2025/RehabEdge/wiki/Functional-Requirements-List-%E2%80%90-Final-%E2%80%90-Group-4  

# Features to be Tested

| Feature | Description | Requirements |
|--------|------------|-------------|
| User Authentication | Patient and doctor signup, login, and authentication | FR1, FR5, FR6 |
| User Account Management | Update profile details, change password, and delete account | FR2, FR3, FR4 |
| Notification System | Sending reminders, alerts, and appointment notifications | FR7, FR12, FR18 |
| Therapy Session Management | Doctors assign therapy exercises to patients and manage therapy sessions | FR8 |
| Exercise Data Management | Storing exercise history and session details | FR9 |
| Doctor Dashboard | Viewing patient progress and historical data | FR10, FR16 |
| Reporting System | Generating visual reports and weekly summaries | FR14, FR15 |
| Exercise Plan Management | Doctors set personalized exercise plans for patients | FR17 |
| Security Management | Ensuring password protection and secure storage | FR13 |

# Features NOT to be Tested

| Feature | Description | Reason |
|--------|------------|--------|
| AI Posture Detection Accuracy (FR11) | Accuracy of body posture detection using camera | Depends on AI and real-world conditions; only manual visual check will be done |
| Camera-Based Exercise Monitoring (FR8) | Capturing exercise sessions using device camera | Camera behavior and posture capture are tested manually and cannot be fully validated |
| Real-Time Accuracy of Exercise Feedback | Precision of feedback during exercises | Depends on camera quality, lighting, and user movement |
| System Compatibility (FR19, FR20) | Application support on different Android devices and browsers | Tested only through manual testing on limited devices and browsers; full compatibility cannot be ensured |
| Performance Testing | System behavior under heavy load | Limited time and resources; no load testing tools available |

# Approach

## Tools

### API Testing (Postman)
- Used to test backend APIs by sending HTTP requests (GET, POST, PUT, DELETE)  
- Helps in validating request/response data and checking API functionality  

### Web Testing (Chrome / Edge Browser)
- Used to test application UI, navigation, and user interactions  
- Helps in verifying overall system behavior  

### Mobile Testing (Device Camera)
- Used to test camera-based features such as posture detection  
- Helps in manually verifying camera functionality during therapy sessions  

### Manual Testing
- Used to test application features like login, signup, and therapy flow  
- Helps in validating real-time user interactions and system behavior  

## Methods
- **API Testing**  
  Backend APIs are tested using Postman to verify functionality and data handling  

- **Manual Testing**  
  System features are tested manually to ensure correct behavior, especially for UI and camera-based features  

# Test Deliverables

For each functional requirement, the following will be created:

## Test Cases
- **General cases:** Typical use cases such as signup, login, therapy assignment, and data viewing  
- **Error cases:** Handling invalid inputs such as incorrect credentials, missing fields, or wrong data  
- **Edge cases:** Boundary conditions such as empty inputs, large values, or repeated actions  

## How It Will Be Tested
- API testing using Postman to verify backend functionality and responses  
- Manual testing to validate user interactions, system behavior, and camera-based features  

## Pass/Fail Criteria
- A test passes if the system returns the expected result for valid inputs  
- A test fails if the system produces incorrect results or does not handle errors properly  
