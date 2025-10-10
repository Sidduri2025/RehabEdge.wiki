# *Summary of Data to be Stored*

## **1. Admin Information**

**Admin ID:** A unique identifier for each admin.

**Name:** The name of the admin.

**Email:** The email address of the admin.

**Role:** The role of the admin within the system (e.g., System Administrator, Manager).

## **2. Doctor Information**

**Doctor ID:** A unique identifier for each doctor.

**Name:** The doctor’s full name.

**Email:** The doctor’s official email address.

**Specialization:** The doctor’s area of expertise (e.g., Orthopedic, Neurological).

**Experience:** Number of years of practice.

**Password:** Encrypted login password.

**Availability:** Doctor’s schedule for patient consultations or remote sessions.

## **3. Patient Information**

**Patient ID:** A unique identifier for each patient.

**Name:** The full name of the patient.

**Email:** The email address of the patient.

**Contact:** Patient’s phone number.

**Date of Birth:** For record and treatment personalization.

**Assigned Doctor ID:** The identifier of the doctor assigned to this patient.

**Reminder Preferences:** The time or frequency for receiving exercise reminders.

**Password:** Encrypted login password.

## **4. Exercise Details**

**Exercise ID:** A unique identifier for each exercise.

**Name:** The name of the exercise.

**Description:** A brief explanation of the exercise.

**Target Body Part:** The body part the exercise focuses on.

**Difficulty Level:** The exercise difficulty (e.g., Easy, Moderate, Hard).

**AI Pose Model Reference:** The AI model reference used for posture analysis.

## **5. Session / Therapy Data**

**Session ID:** A unique identifier for each therapy session.

**Patient ID:** Identifier for the patient performing the session.

**Doctor ID:** Identifier for the supervising doctor.

**Exercise ID:** The identifier of the exercise being performed.

**Date & Time:** When the session took place.

**Duration:** The total duration of the session.

**AI Accuracy Score:** The AI-detected accuracy percentage of posture.

**Feedback Notes:** AI-generated or doctor-entered feedback.

**Video Link:** Optional link to recorded or live session footage.

## **6. Reminder / Notification Details**

**Notification ID:** A unique identifier for each reminder or notification.

**Patient ID:** The identifier for the patient receiving the notification.

**Message:** The content of the reminder or alert.

**Type:** The type of notification (e.g., Mobile App Notification, Email).

**Status:** Whether the reminder was sent or pending.

**Scheduled Time:** The time the notification is to be delivered.

## **7. AI Analysis Data**

**Analysis ID:** A unique identifier for each AI analysis instance.

**Session ID:** The identifier of the related therapy session.

**Pose Data:** Captured key points and movement data.

**Accuracy Score:** The AI-calculated accuracy of posture movements.

**Error Feedback:** Descriptive text about posture corrections needed.

**Improvement Suggestion:** AI’s recommendation for better performance.

# Data Management
<img width="1108" height="654" alt="gdp" src="https://github.com/user-attachments/assets/bf29abde-b70a-4044-8012-484fc33940c6" />


