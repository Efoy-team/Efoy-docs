# 01. Project Overview

# Efoy (እፎይ)

**A Digital Mental Wellness and Therapy Platform**

## 1. Introduction

Efoy is a digital mental wellness platform designed to make psychological support more accessible, private, and convenient. It provides an integrated environment that connects individuals seeking mental health support with qualified therapists while supporting continuous communication, guided therapeutic activities, and personal wellness monitoring.

The platform combines professional therapy services with digital tools that help patients maintain engagement throughout their wellness journey.

A central component of Efoy is **Zemede**, an AI-powered wellness companion designed to support patients through structured, consent-based voice conversations, guided follow-up questions, and intelligent journaling.

Efoy aims to create a connected environment where patients can access professional support, communicate with therapists, complete assigned exercises, and reflect on their well-being.

## 2. Background and Motivation

Mental wellness is an important part of overall health. However, accessing psychological support and maintaining consistent engagement with mental health professionals can be challenging.

Traditional therapy often depends on scheduled appointments, direct communication, and patients independently tracking their experiences between sessions.

Digital technologies create opportunities to improve this experience by connecting patients and therapists through accessible communication tools and structured wellness activities.

Efoy was conceived to address these challenges by combining professional therapy services with digital wellness support in one platform.

The motivation behind Efoy is not simply to move traditional therapy online. It is to provide a more connected experience that supports patients before, during, and between therapy sessions.

## 3. Problem Statement

Individuals seeking psychological support may encounter several challenges:

### 3.1 Accessibility Challenges

Finding qualified mental health professionals can be difficult, particularly when information about therapists, their specializations, and available services is limited.

### 3.2 Social Stigma and Privacy Concerns

Fear of judgment and concerns about personal privacy may discourage individuals from seeking psychological support.

### 3.3 Limited Continuity Between Therapy Sessions

Communication between patients and therapists is often limited to scheduled appointments, making it difficult to maintain consistent engagement throughout the therapeutic process.

### 3.4 Lack of Structured Wellness Monitoring

Patients may find it difficult to consistently record their feelings, experiences, and progress. Therapists may also lack structured information about patients' experiences between appointments.

### 3.5 Limited Access to Guided Support Between Sessions

Patients may need structured reflection and wellness check-ins outside scheduled therapy sessions. Without appropriate tools, maintaining these activities can become difficult.

## 4. Proposed Solution

Efoy proposes an integrated digital platform that connects patients, therapists, and AI-assisted wellness support.

The platform provides a shared environment where patients can discover therapists, establish private workspaces, communicate with professionals, participate in assigned exercises, and maintain personal wellness journals.

Through Zemede, patients can also participate in structured AI-guided voice conversations and wellness check-ins.

The platform is organized around the following capabilities:

- Therapist discovery and connection.
- Private patient-therapist workspaces.
- Real-time communication.
- Appointment scheduling and management.
- Therapist-assigned exercises and journaling.
- AI-assisted wellness conversations and journal generation.
- Administrative management and therapist verification.

The proposed solution focuses on improving accessibility, supporting continuity of care, and making wellness activities easier to maintain.

## 5. Vision

To create an accessible and connected digital mental wellness environment where individuals can seek professional psychological support, maintain their well-being, and receive continuous guidance while retaining control over their personal information.

## 6. Mission

To connect individuals with qualified mental health professionals and provide secure digital tools that support communication, therapeutic activities, and continuous wellness monitoring.

## 7. Project Objectives

The main objectives of Efoy are:

1. **Improve accessibility:** Make it easier for individuals to discover and connect with qualified therapists.
2. **Support privacy:** Provide secure environments for patient-therapist interactions and personal wellness information.
3. **Improve communication:** Enable patients and therapists to communicate through messaging, audio, and video.
4. **Encourage continuous engagement:** Support patients in maintaining therapeutic activities between appointments.
5. **Introduce AI-assisted wellness support:** Use Zemede to conduct structured, consent-based voice conversations and assist with journaling.
6. **Support therapists:** Provide tools for managing patients, assigning exercises, configuring journal questions, and reviewing authorized patient journals.
7. **Simplify administration:** Provide administrative capabilities for therapist verification and platform management.

## 8. Target Users

Efoy is designed primarily for three categories of users.

### 8.1 Patients

Patients are individuals seeking psychological support or interested in maintaining their mental wellness.

They will be able to:

- Create and manage personal accounts.
- Discover therapists based on specialization and relevant preferences.
- View therapist profiles and contact therapists.
- Join private therapy workspaces through invitations.
- Participate in chat, audio, and video sessions.
- View and complete therapist-assigned exercises.
- Respond to therapist-configured journal questions.
- Maintain personal wellness journals.
- Participate in AI-guided voice conversations with Zemede.
- Manage their preferences and consent for wellness check-ins.

### 8.2 Therapists

Therapists are qualified mental health professionals who use Efoy to connect with patients and support their therapeutic activities.

They will be able to:

- Create and manage professional profiles.
- Manage patient connections.
- Create private workspaces for patients.
- Invite patients to their workspaces.
- Assign therapeutic exercises.
- Configure journal questions for individual patients.
- Review authorized patient journal entries.
- Communicate with patients through available communication channels.
- Manage appointments and patient follow-ups.
- Review AI-generated wellness summaries where authorized.

### 8.3 Administrators

Administrators are responsible for managing and overseeing the platform.

They will be able to:

- Review therapist registration information.
- Verify therapist credentials and professional profiles.
- Manage platform users.
- Monitor administrative activities.
- Support platform-level management and oversight.

## 9. Core Platform Components

Efoy consists of several interconnected components.

### 9.1 Patient Mobile Application

The patient application is the primary interface through which patients interact with Efoy.

Its responsibilities include:

- Patient registration and authentication.
- Therapist discovery.
- Therapist contact and workspace access.
- Exercise and journal management.
- Communication with therapists.
- Appointment management.
- Zemede voice interaction.
- Wellness preferences and consent management.

### 9.2 Therapist Dashboard

The therapist dashboard provides a workspace for managing patients and therapeutic activities.

Its responsibilities include:

- Therapist authentication and profile management.
- Patient management.
- Private workspace creation.
- Exercise assignment.
- Journal question configuration.
- Journal review.
- Appointment and communication management.
- Review of authorized AI-generated wellness summaries.

### 9.3 Backend Services

The backend provides the core application logic and coordinates communication between the patient application, therapist dashboard, database, and AI services.

Its responsibilities include:

- Authentication and authorization.
- Patient and therapist management.
- Therapist discovery and matching.
- Workspace management.
- Exercise and journal management.
- Appointment management.
- Secure data access.
- Integration with AI and real-time communication services.

### 9.4 Zemede — AI Wellness Companion

Zemede is the AI-powered wellness companion integrated into Efoy.

It is designed to support patients through structured and consent-based voice interactions.

Its responsibilities include:

- Conducting guided wellness conversations.
- Asking therapist-configured follow-up questions.
- Collecting structured patient reflections.
- Supporting personal journaling.
- Generating structured journal entries.
- Producing wellness summaries for authorized therapist review.

Zemede is intended to complement professional mental health support, not replace qualified therapists, diagnose medical conditions, or independently make clinical decisions.

### 9.5 Voice Interaction Component

The voice interaction component enables patients to communicate with Zemede through speech.

It supports:

- Speech-to-text processing.
- Text-to-speech responses.
- Turn-based voice conversations.
- Starting and ending voice sessions.
- Integration with the AI wellness companion.

Scheduled check-ins may notify patients that a voice conversation is available. The patient must explicitly accept before microphone access and voice interaction begin.

### 9.6 Real-Time Communication Component

This component supports communication between patients and therapists.

It provides:

- Real-time messaging.
- Audio communication.
- Video communication.
- Appointment-related communication.

### 9.7 Administration Component

The administration component provides the tools required to manage platform users and verify therapist accounts.

It supports the overall reliability and accountability of the platform.

## 10. How Efoy Works

The general patient journey through Efoy follows these stages:

### Stage 1: Patient Registration

A patient creates an account and completes the required profile information.

### Stage 2: Therapist Discovery

The patient explores available therapists based on specialization and relevant preferences.

### Stage 3: Therapist Connection

The patient views therapist information and contacts a suitable therapist.

### Stage 4: Private Workspace Creation

The therapist creates a private workspace for the patient and shares an invitation link.

The patient uses the invitation to access the assigned workspace.

### Stage 5: Therapeutic Activities

Inside the workspace, the patient can:

- View assigned exercises.
- Complete therapeutic activities.
- Respond to configured journal questions.
- Maintain personal journal entries.

### Stage 6: Communication and Appointments

The patient and therapist communicate through available messaging, audio, and video features and manage scheduled appointments.

### Stage 7: AI-Assisted Wellness Check-ins

Zemede supports the patient through structured voice conversations.

Depending on the configured check-in schedule, the patient may receive an alert that a voice check-in is available. The patient chooses whether to begin the conversation.

### Stage 8: Journal Generation and Review

Zemede processes the conversation and produces structured journal information.

The therapist can review relevant journal information and summaries only when authorized under the platform's consent and access rules.

## 11. Project Scope

The initial development focuses on delivering a functional MVP (Minimum Viable Product).

### 11.1 In Scope

The initial version of Efoy includes:

- Patient registration and authentication.
- Therapist registration and verification workflow.
- Therapist discovery and contact.
- Private patient-therapist workspaces.
- Secure workspace invitations.
- Patient and therapist profile management.
- Exercise creation and assignment.
- Configurable journal questions.
- Patient journal entries.
- Therapist journal review.
- Real-time chat.
- Audio and video communication.
- Appointment scheduling.
- Scheduled wellness check-in alerts.
- Zemede AI voice conversations.
- Structured AI-assisted journal generation.
- Administrative management.
- Basic security, testing, and deployment.

### 11.2 Out of Scope for the Initial MVP

The following are not primary objectives of the initial release:

- AI-based clinical diagnosis.
- Autonomous clinical decision-making.
- AI replacing professional therapists.
- Fully automated emergency intervention.
- Advanced predictive mental health analytics.
- Large-scale enterprise deployment and orchestration.

These capabilities may be evaluated separately in future development phases, subject to appropriate clinical, privacy, and technical review.

## 12. Expected Outcomes and Impact

Efoy aims to achieve the following outcomes:

### For Patients

- Easier discovery and access to qualified therapists.
- More convenient communication with therapists.
- Better organization of therapeutic exercises and personal journals.
- More consistent engagement with wellness activities.
- Access to structured AI-assisted wellness conversations.

### For Therapists

- Easier management of patient workspaces.
- Organized therapeutic exercises and journal questions.
- Improved visibility into authorized patient reflections.
- More structured information to support therapy sessions.
- Convenient digital communication with patients.

### For the Platform

- A connected digital mental wellness environment.
- Integration of professional therapy services and AI-assisted wellness tools.
- A foundation for future improvements in digital mental health support.

## 13. Privacy, Security, and Ethical Considerations

Because Efoy handles sensitive personal and wellness information, privacy and security are fundamental design requirements.

The platform should follow these principles:

1. **Patient Consent:** Patients must understand and control participation in AI-assisted voice conversations and relevant data sharing.
2. **Access Control:** Patients, therapists, and administrators must only access information permitted by their roles and authorization.
3. **Data Confidentiality:** Personal information, therapy conversations, and journal entries must be protected against unauthorized access.
4. **Secure Communication:** Communication between platform components must use appropriate security mechanisms.
5. **Responsible AI:** Zemede must operate within clearly defined boundaries and must not present itself as a replacement for professional care.
6. **Data Minimization:** Only information necessary for the platform's intended functions should be collected and processed.
7. **Transparency:** Patients should understand when they are interacting with AI and how their information may be used.

## 14. Project Constraints and Assumptions

The initial development is guided by the following constraints and assumptions:

- The MVP is planned around a four-sprint development schedule.
- The development team consists of seven members.
- The platform will initially focus on its core patient, therapist, and administrator workflows.
- AI functionality will use external AI services and supporting backend infrastructure.
- Voice interactions require explicit patient participation.
- The platform requires reliable internet connectivity for its online communication features.
- Production use requires appropriate privacy, security, and operational review.

## 15. Conclusion

Efoy aims to improve the accessibility and continuity of digital mental wellness support by connecting patients with qualified therapists and providing tools for communication, therapeutic activities, and wellness monitoring.

Through the integration of Zemede, Efoy introduces AI-assisted voice conversations and structured journaling as complementary tools within the therapeutic process.

By combining professional support, secure digital collaboration, and responsible AI assistance, Efoy seeks to establish a more connected and accessible mental wellness experience.

---

**Project Name:** Efoy (እፎይ)  
**Project Type:** Digital Mental Wellness and Therapy Platform  
**Development Stage:** MVP Development  
**Team Size:** 7 Members  
**Development Methodology:** Agile / Scrum  
**Planned Development Duration:** 4 Sprints (28 Days)