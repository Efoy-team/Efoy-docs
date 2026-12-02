# 02 — Functional Requirements

## 1. Introduction

This document defines the functional requirements of **Efoy (እፎይ)**, a digital mental wellness and therapy platform.

It describes the system functionalities, expected behaviors, and interactions between patients, therapists, administrators, and the AI Wellness Companion, Zemede.

Each requirement is assigned a unique identifier to support implementation, testing, and requirement tracking throughout the development process.

## 2. User Roles

Efoy supports three primary user roles and one AI component.

| User Role / Component | Description |
|---|---|
| Patient | A user seeking mental wellness support and professional therapy services |
| Therapist | A verified professional who manages patients, creates workspaces, assigns exercises, and reviews authorized patient progress |
| Administrator | A user responsible for platform management, therapist verification, and account administration |
| Zemede | The AI Wellness Companion responsible for structured voice check-ins, guided journaling, and wellness summaries |

## 3. Authentication and Account Management

### FR-AUTH-01: Patient Registration
The system shall allow patients to create accounts by providing the required registration information.

### FR-AUTH-02: Therapist Registration
The system shall allow therapists to register and submit their professional information and credentials for verification.

### FR-AUTH-03: User Login
The system shall allow registered users to log in securely using their credentials.

### FR-AUTH-04: Role-Based Access
The system shall provide access to functionalities according to the authenticated user's role.

### FR-AUTH-05: Profile Management
The system shall allow users to view and update permitted profile information.

### FR-AUTH-06: Account Logout
The system shall allow authenticated users to securely log out of their accounts.

## 4. Patient Functional Requirements

### FR-PAT-01: Therapist Discovery
The system shall allow patients to browse available therapists.

### FR-PAT-02: Therapist Filtering
The system shall allow patients to filter therapists based on relevant criteria, including specialization and other available profile information.

### FR-PAT-03: Therapist Profile
The system shall display therapist information, including professional background, specialization, and relevant profile details.

### FR-PAT-04: Therapist Contact
The system shall allow patients to initiate contact with a therapist through the available communication options.

### FR-PAT-05: Workspace Access
The system shall allow patients to access a private therapy workspace through an invitation link shared by their therapist.

### FR-PAT-06: Assigned Exercises
The system shall allow patients to view and complete exercises assigned by their therapist.

### FR-PAT-07: Journal Access
The system shall allow patients to access their personal journaling interface.

### FR-PAT-08: Journal Submission
The system shall allow patients to submit journal responses to questions configured by their therapist.

### FR-PAT-09: Journal History
The system shall allow patients to view their previous journal entries.

### FR-PAT-10: Appointment Management
The system shall allow patients to view their scheduled therapy appointments.

### FR-PAT-11: Appointment Notifications
The system shall notify patients about relevant appointment updates and reminders.

### FR-PAT-12: Communication
The system shall allow patients to communicate with their therapist through supported chat, audio, and video features.

### FR-PAT-13: AI Wellness Check-In
The system shall allow patients to participate in structured voice-based wellness check-ins with Zemede.

### FR-PAT-14: AI Check-In Consent
The system shall require the patient's explicit acceptance before starting a scheduled voice check-in or accessing the microphone.

### FR-PAT-15: AI Wellness History
The system shall allow patients to review their previous AI-generated wellness summaries and check-in history, subject to the platform's access and privacy rules.

## 5. Therapist Functional Requirements

### FR-THR-01: Therapist Dashboard
The system shall provide therapists with a dashboard for managing their patients and therapy activities.

### FR-THR-02: Patient Management
The system shall allow therapists to view and manage their connected patients.

### FR-THR-03: Workspace Creation
The system shall allow therapists to create a private workspace for an individual patient.

### FR-THR-04: Workspace Invitation
The system shall generate a secure invitation link that therapists can share with the intended patient to grant workspace access.

### FR-THR-05: Workspace Management
The system shall allow therapists to manage the activities and resources within each patient's workspace.

### FR-THR-06: Exercise Creation
The system shall allow therapists to create exercises and assign them to individual patients.

### FR-THR-07: Exercise Management
The system shall allow therapists to update, remove, and monitor assigned exercises.

### FR-THR-08: Journal Question Configuration
The system shall allow therapists to create and configure journal questions for individual patients.

### FR-THR-09: Journal Question Management
The system shall allow therapists to update, activate, deactivate, and manage configured journal questions.

### FR-THR-10: Patient Journal Review
The system shall allow therapists to review patient journal entries only when the patient has granted the required access or consent.

### FR-THR-11: Patient Progress Monitoring
The system shall allow therapists to monitor relevant patient activities, including completed exercises and submitted journal entries, subject to access permissions.

### FR-THR-12: AI Wellness Reports
The system shall allow therapists to access AI-generated wellness summaries for their authorized patients.

### FR-THR-13: Appointment Management
The system shall allow therapists to schedule, update, and manage patient appointments.

### FR-THR-14: Patient Communication
The system shall allow therapists to communicate with patients through supported chat, audio, and video features.

### FR-THR-15: Patient Reminders
The system shall allow therapists to send reminders to patients regarding appointments, assigned exercises, and other relevant activities.

### FR-THR-16: AI Check-In Configuration
The system shall allow therapists to configure the wellness questions and follow-up structure used during a patient's AI check-ins.

## 6. AI Wellness Companion — Zemede

### FR-AI-01: Voice-Based Interaction
Zemede shall support voice-based conversations with patients through the platform's supported speech-to-text and text-to-speech services.

### FR-AI-02: Structured Conversations
Zemede shall conduct structured wellness conversations using configured questions and follow-up prompts.

### FR-AI-03: Scheduled Check-Ins
The system shall support scheduled wellness check-ins based on the configured schedule.

### FR-AI-04: Check-In Availability Notification
The system shall notify patients when a scheduled voice check-in is available.

### FR-AI-05: Patient-Initiated Session
Zemede shall begin a voice conversation only after the patient explicitly accepts the check-in.

### FR-AI-06: Contextual Follow-Up Questions
Zemede shall ask relevant follow-up questions based on the patient's responses while remaining within the configured wellness check-in structure.

### FR-AI-07: Wellness Information Collection
Zemede shall collect structured wellness information through conversations, including areas such as sleep, mood, daily activities, and general feelings.

### FR-AI-08: Journal Generation
Zemede shall organize information collected during a completed check-in into a structured journal entry.

### FR-AI-09: Wellness Summary Generation
Zemede shall generate a summary of relevant patient check-in information for authorized review.

### FR-AI-10: Therapist-Configured Questions
Zemede shall use the questions and check-in parameters configured by the patient's therapist.

### FR-AI-11: Conversation History
The system shall maintain accessible records of completed check-ins according to the platform's data-retention and access policies.

### FR-AI-12: AI Limitations
Zemede shall provide wellness support and structured reflection without presenting itself as a licensed therapist, making clinical diagnoses, or replacing professional treatment.

## 7. Communication and Appointment Management

### FR-COM-01: Text Chat
The system shall support text-based communication between connected patients and therapists.

### FR-COM-02: Audio Sessions
The system shall support audio-based therapy sessions between patients and therapists.

### FR-COM-03: Video Sessions
The system shall support video-based therapy sessions between patients and therapists.

### FR-COM-04: Appointment Scheduling
The system shall allow therapists to create appointments and assign them to patients.

### FR-COM-05: Appointment Updates
The system shall notify relevant users when an appointment is created, updated, or cancelled.

### FR-COM-06: Session Access
The system shall provide authorized patients and therapists with access to their scheduled communication sessions.

## 8. Administrator Functional Requirements

### FR-ADM-01: Administrator Dashboard
The system shall provide administrators with a dashboard for managing platform activities.

### FR-ADM-02: Therapist Verification
The system shall allow administrators to review submitted therapist credentials and approve or reject verification requests.

### FR-ADM-03: Therapist Account Management
The system shall allow administrators to manage therapist accounts and verification status.

### FR-ADM-04: User Account Management
The system shall allow administrators to manage user accounts according to their administrative permissions.

### FR-ADM-05: Platform Monitoring
The system shall provide administrators with relevant information for monitoring platform activity and operational status.

## 9. Notification Functional Requirements

### FR-NOT-01: System Notifications
The system shall deliver notifications for relevant platform events.

### FR-NOT-02: Appointment Reminders
The system shall send reminders for upcoming appointments.

### FR-NOT-03: Exercise Reminders
The system shall support reminders for pending or assigned exercises.

### FR-NOT-04: Journal Reminders
The system shall support reminders for scheduled journaling activities.

### FR-NOT-05: AI Check-In Notifications
The system shall notify patients when a scheduled AI voice check-in is available.

### FR-NOT-06: Notification Preferences
The system shall allow users to manage supported notification preferences.

## 10. Access Control and Data Management

### FR-SEC-01: Role-Based Authorization
The system shall restrict access to protected resources according to user roles and permissions.

### FR-SEC-02: Patient Workspace Isolation
The system shall ensure that each patient's private workspace is accessible only to authorized users.

### FR-SEC-03: Patient Data Access
The system shall restrict access to patient journals, wellness records, and AI-generated summaries according to the patient's permissions and consent.

### FR-SEC-04: Secure Invitation Links
The system shall validate workspace invitation links and ensure that they grant access only to the intended patient or authorized recipient.

### FR-SEC-05: Consent Management
The system shall obtain and maintain appropriate patient consent before enabling consent-dependent data access and AI voice interactions.

## 11. Requirement Scope and Prioritization

The following priorities will guide implementation during the initial development phase.

| Priority | Meaning |
|---|---|
| Must Have | Essential functionality required for the MVP |
| Should Have | Important functionality that improves the platform |
| Could Have | Functionality that can be implemented if time permits |

The final prioritization of individual requirements will be established during sprint planning.

## 12. Conclusion

These functional requirements define the expected behavior of Efoy and provide a foundation for system architecture, database design, API development, implementation, and testing.

Each requirement should be traceable to one or more development tasks and corresponding test cases.