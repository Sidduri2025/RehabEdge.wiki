# Use Case 1: The system SHALL allow patients to create
## Use Case : Patient Creates Account
<img width="665" height="440" alt="image" src="https://github.com/user-attachments/assets/7601b3cb-bcd0-43a9-a54b-ea69c0aa10c0" />

Actor : Patient
Scope: Account Management System
Brief: Patient registers a new account by providing required details.
Stakeholders: Patient, System Administrator (ensures system availability).
Preconditions: Patient does not already have an existing account.
Postconditions: A new patient account is successfully created.
Trigger: Patient selects "Create Account."
Basic Flow:
* Patient selects "Create Account."
* System prompts for personal details (name, email, password).
* Patient enters details and submits.
* System validates input.
* System creates a new patient account.
* Confirmation message is displayed.
Extensions:
3a. * Invalid or missing details → system shows error and requests correction.
4a. * Email already exists → system rejects and suggests login.

