
# Efoy — Flutter Mobile Development Guide

## Developer: Eyerus

**Project:** Efoy (እፎይ) — Digital Mental Wellness Platform  
**Module:** Zemede AI Wellness Companion — Mobile Application  
**Technology:** Flutter, Dart, Riverpod, GoRouter, Dio  
**Backend:** NestJS, PostgreSQL, Prisma  
**AI Integration:** Python, FastAPI, LangGraph, Gemini  
**Project Repository:** Efoy  
**Target Duration:** 4 weeks (28 days)

---

# 1. Project Overview

Efoy is a digital mental wellness platform that connects patients with therapists and provides structured wellness support through an AI companion named **Zemede**.

The platform consists of three primary interfaces:

1. **React Web Application:** The main platform for patients, therapists, and administrators.
2. **Flutter Mobile Application:** The mobile interface through which patients interact with Zemede using voice.
3. **AI Agent System:** Zemede, powered by LangGraph, which conducts check-ins, processes conversations, organizes journal records, and generates reports.

Your responsibility is to develop the Flutter mobile application that allows users to interact with Zemede.

## 1.1 Critical Architecture Decision

The Flutter application is NOT a complete patient application.

Patients will use the React web application for their normal Efoy activities, including:

- Patient registration and profile management.
- Accessing their therapist workspace.
- Viewing and managing journal entries.
- Viewing assigned exercises.
- Managing appointments.
- Accessing therapist communication features.

Flutter is exclusively responsible for the mobile Zemede experience.

The mobile application must connect to the existing Efoy backend and use the same user identity and authorization system.

**Do not create a separate patient account system, journal database, exercise management system, or AI memory system inside Flutter.**

---

# 2. Your Responsibilities

You are responsible for the following modules.

| Module | Responsibility |
|---|---|
| Authentication | Connect users to the shared Efoy authentication system |
| Zemede Companion | Build the main mobile companion interface |
| Voice Session | Implement voice-session screens and controls |
| Session History | Display previous Zemede check-in sessions |
| Notifications | Display and handle check-in availability alerts |
| Settings | Implement audio, privacy, and consent preferences |
| API Integration | Connect the Flutter application to backend APIs |
| Testing | Write and maintain Flutter tests |
| Documentation | Document implementation and integration decisions |

## 2.1 What You Must NOT Develop

The following features belong to the React web application or other team members.

| Feature | Responsible Developer |
|---|---|
| Patient onboarding and profile management | Nardos |
| Therapist dashboard | Nardos |
| Workspace creation and management | Nardos |
| Journal editor and journal management | Nardos |
| Exercise creation and management | Nardos |
| Appointment management | Nardos |
| AI reasoning and conversation orchestration | Gelila |
| Journal analysis and AI report generation | Gelila |
| Speech-to-text and text-to-speech integration | Efrata |
| Real-time communication infrastructure | Tsion |
| Backend authentication and APIs | Robel |

You may display relevant patient or exercise context during a voice session when it is returned by the backend or Zemede service. However, you must not implement the underlying management functionality.

---

# 3. Technical Stack

Use the following technologies.

| Technology | Purpose |
|---|---|
| Flutter | Mobile application development |
| Dart | Programming language |
| Riverpod | State management |
| GoRouter | Navigation |
| Dio | HTTP communication |
| Flutter Secure Storage | Secure token storage |
| Shared Preferences | Non-sensitive local preferences |
| JSON Serializable / Freezed | Data models and serialization |
| Firebase Cloud Messaging | Push notifications, subject to team integration |
| LiveKit or agreed real-time transport | Voice-session connectivity, subject to Tsion's decision |
| Flutter Test | Unit and widget testing |

Do not independently introduce another state management or navigation framework.

## 3.1 Dependency Management

The initial project already includes:

- flutter_riverpod
- go_router
- dio
- shared_preferences
- flutter_secure_storage
- intl
- build_runner
- freezed
- json_serializable

Before adding new dependencies, discuss them with Gelila and the relevant developer.

In particular, do not independently choose audio-streaming, WebRTC, LiveKit, or STT/TTS packages before coordinating with Efrata and Tsion.

---

# 4. Project Folder Structure

Your implementation must follow this structure:

```text
apps/mobile/
│
├── android/
├── ios/
│
├── assets/
│   ├── images/
│   ├── icons/
│   ├── fonts/
│   ├── animations/
│   └── audio/
│
├── lib/
│   │
│   ├── main.dart
│   │
│   ├── app/
│   │   ├── app.dart
│   │   ├── router/
│   │   │   ├── app_router.dart
│   │   │   └── route_names.dart
│   │   └── theme/
│   │       ├── app_theme.dart
│   │       ├── app_colors.dart
│   │       └── app_text_styles.dart
│   │
│   ├── core/
│   │   ├── config/
│   │   ├── constants/
│   │   ├── errors/
│   │   ├── network/
│   │   │   ├── api_client.dart
│   │   │   ├── api_endpoints.dart
│   │   │   └── auth_interceptor.dart
│   │   ├── permissions/
│   │   ├── services/
│   │   │   ├── audio/
│   │   │   ├── notification/
│   │   │   └── secure_storage/
│   │   ├── storage/
│   │   ├── utils/
│   │   └── widgets/
│   │
│   ├── features/
│   │   │
│   │   ├── authentication/
│   │   │   ├── data/
│   │   │   │   ├── models/
│   │   │   │   ├── repositories/
│   │   │   │   └── sources/
│   │   │   ├── domain/
│   │   │   │   ├── entities/
│   │   │   │   └── repositories/
│   │   │   └── presentation/
│   │   │       ├── providers/
│   │   │       ├── screens/
│   │   │       └── widgets/
│   │   │
│   │   ├── companion/
│   │   │   ├── data/
│   │   │   │   ├── models/
│   │   │   │   └── repositories/
│   │   │   ├── domain/
│   │   │   │   ├── entities/
│   │   │   │   └── repositories/
│   │   │   └── presentation/
│   │   │       ├── providers/
│   │   │       ├── screens/
│   │   │       └── widgets/
│   │   │
│   │   ├── voice_session/
│   │   │   ├── data/
│   │   │   │   ├── models/
│   │   │   │   ├── repositories/
│   │   │   │   └── sources/
│   │   │   ├── domain/
│   │   │   │   ├── entities/
│   │   │   │   └── repositories/
│   │   │   └── presentation/
│   │   │       ├── providers/
│   │   │       ├── screens/
│   │   │       └── widgets/
│   │   │
│   │   ├── session_history/
│   │   │   ├── data/
│   │   │   │   ├── models/
│   │   │   │   └── repositories/
│   │   │   └── presentation/
│   │   │       ├── screens/
│   │   │       └── widgets/
│   │   │
│   │   ├── notifications/
│   │   │   ├── data/
│   │   │   └── presentation/
│   │   │       ├── providers/
│   │   │       └── screens/
│   │   │
│   │   └── settings/
│   │       └── presentation/
│   │           ├── screens/
│   │           └── widgets/
│   │
│   └── shared/
│       ├── models/
│       ├── providers/
│       └── widgets/
│
└── test/
    ├── unit/
    ├── widget/
    └── integration/
```

## 4.1 Folder Responsibilities

### `app/`

Contains application initialization, navigation configuration, and visual theme.

### `core/`

Contains reusable application infrastructure, including:

- API configuration.
- HTTP client.
- Authentication interceptors.
- Permission handling.
- Audio services.
- Notification services.
- Secure storage.
- Common error handling.

### `features/authentication/`

Contains authentication screens, authentication state, and integration with Efoy's backend.

### `features/companion/`

Contains Zemede's main mobile interface.

### `features/voice_session/`

Contains voice-session screens, session controls, session state, and integration with the agreed real-time communication service.

### `features/session_history/`

Contains the screens and data access needed to display previous Zemede sessions.

### `features/notifications/`

Contains notification handling and check-in availability alerts.

### `features/settings/`

Contains user preferences, microphone permissions, privacy, and consent settings.

---

# 5. Functional Requirements and Screen Implementation

You must implement the following screens.

## 5.1 Authentication

**Location:** `features/authentication/`

Required screens:

1. Login screen.
2. Authentication loading state.
3. Authentication error state.
4. Session-expired handling.

Requirements:

- Authenticate through the shared Efoy backend.
- Use the existing Efoy account.
- Store authentication tokens securely.
- Attach access tokens to authorized API requests.
- Handle expired tokens and logout.
- Retrieve the authenticated user's identity.
- Prevent unauthenticated access to protected screens.

Do not implement a separate registration system unless the team explicitly agrees that mobile registration is required.

**Expected result:** An existing Efoy user can securely log in and access the Zemede companion.

## 5.2 Zemede Companion Home

**Location:** `features/companion/presentation/screens/`

Suggested file:

`companion_home_screen.dart`

This is the main screen users see after authentication.

It should contain:

- Zemede branding and welcome message.
- A visual representation of Zemede.
- Check-in availability.
- Next scheduled check-in information when provided by the backend.
- Current connection status.
- A clear action to begin an available voice session.
- Recent session information.
- Navigation to session history and settings.

Possible check-in states:

| State | Display |
|---|---|
| Available | Start check-in |
| Scheduled | Next check-in information |
| In progress | Return to active session |
| Completed | Check-in completed |
| Unavailable | No check-in currently available |
| Connection error | Retry connection |

The screen must obtain availability information from the backend or Zemede service. Do not hardcode check-in schedules.

## 5.3 Voice Session

**Location:** `features/voice_session/`

Suggested files:

```text
presentation/screens/
├── voice_session_screen.dart
├── session_preparation_screen.dart
└── session_summary_screen.dart

presentation/widgets/
├── microphone_control.dart
├── audio_visualizer.dart
├── connection_indicator.dart
├── session_timer.dart
└── transcript_view.dart
```

The voice session is the most important feature of the mobile application.

### Expected user journey

1. User opens the Zemede companion.
2. The application indicates that a check-in is available.
3. User selects Start Check-in.
4. The application explains microphone access and requests explicit consent where required.
5. The user grants microphone permission.
6. The application establishes the agreed real-time connection.
7. Zemede begins the voice interaction.
8. User speaks and receives spoken responses.
9. User can mute, resume, or end the session.
10. The session is finalized.
11. The application displays a completion screen.
12. The session record becomes available through the backend.

### Voice session interface requirements

The interface must support:

- Session connection status.
- Microphone permission status.
- Mute and unmute.
- End session.
- Audio activity visualization.
- Connection failure handling.
- Reconnection handling where supported.
- Session duration.
- Session completion state.

A transcript may be displayed if the backend and AI services provide one and the product's privacy policy permits it.

### Important privacy requirement

**Never activate the microphone silently.**

The application must:

- Request permission before recording or streaming audio.
- Clearly indicate when a voice session is active.
- Allow users to end the session.
- Stop audio capture when the session ends.
- Handle denied or revoked microphone permissions.
- Avoid recording or storing raw audio locally unless explicitly approved by the product and privacy design.

Flutter is responsible for capturing and transmitting audio through the agreed integration. It is not responsible for deciding what Zemede says.

## 5.4 Session History

**Location:** `features/session_history/`

Suggested file:

`session_history_screen.dart`

Users should be able to view their previous check-in sessions.

Display information returned by the backend, such as:

- Session date.
- Session duration.
- Session status.
- Available summary.
- Relevant session metadata.

Do not create a second journal system.

The AI-generated journal entries and therapist reports belong to the backend and React application. Flutter may display a permitted session summary when the API provides one.

## 5.5 Notifications

**Location:** `features/notifications/`

Notifications are optional alerts that inform users when a voice check-in is available.

Examples:

- Zemede has a check-in available.
- Your scheduled wellness check-in is approaching.
- A check-in could not be completed.

Requirements:

- Handle notification permission.
- Register the device token through the agreed backend API.
- Handle notification taps.
- Navigate to the appropriate companion screen.
- Respect user notification preferences.

**Critical:** Notifications must not automatically activate the microphone or start a voice conversation.

The user must explicitly open and accept the voice session.

## 5.6 Settings and Privacy

**Location:** `features/settings/`

Required settings:

- Microphone permission information.
- Notification preferences.
- Audio preferences.
- Privacy information.
- Consent information.
- Logout.

Do not add patient profile management or therapist management features.

---

# 6. Application Architecture and Data Flow

The Flutter application must follow this architecture:

```text
             FLUTTER MOBILE APPLICATION
                       |
             Eyerus's Responsibility
                       |
          +------------+------------+
          |                         |
    Authentication             Zemede UI
          |                         |
          +------------+------------+
                       |
                 API Client
                       |
                       v
              NESTJS BACKEND
                 Robel
                       |
             Authorized API Layer
                       |
          +------------+------------+
          |                         |
    Patient Data               Session APIs
          |                         |
          +------------+------------+
                       |
                       v
                ZEMEDE AI SERVICE
                   Gelila
                       |
                  LangGraph
                       |
          +------------+------------+
          |                         |
    Journal Processing       Exercise Retrieval
          |                         |
          +------------+------------+
                       |
                Backend Storage
                       |
                       v
               REACT WEB APPLICATION
                    Nardos
                       |
              Therapist Dashboard
```

Voice integration:

```text
Flutter Voice Interface
        |
        v
Agreed Real-Time Transport
        |
        +------------------+
        |                  |
       STT                TTS
     Efrata              Efrata
        |                  |
        +--------+---------+
                 |
           Zemede AI Agent
              Gelila
```

Tsion and Efrata must coordinate the final real-time transport and audio integration.

This diagram describes logical responsibilities, not a finalized wire protocol. The actual connection method must be agreed by the team.

## 6.1 Important Integration Rule

Flutter must not connect directly to PostgreSQL.

All application data must be accessed through authorized backend APIs or the agreed real-time service.

Flutter must not directly access:

- Database credentials.
- Prisma models.
- Internal AI memory.
- Gemini API keys.
- Private LangGraph state.

---

# 7. Backend API Integration

**Backend owner:** Robel  
**AI integration owner:** Gelila  
**Mobile integration owner:** Eyerus

Your application must use the backend API contracts agreed by the team.

The following are the required logical API capabilities. They are not finalized endpoint paths; Robel must confirm the actual routes, request bodies, and response schemas.

| Capability | Purpose |
|---|---|
| Authentication | Log in and retrieve user identity |
| Current user | Retrieve authenticated account information |
| Check-in availability | Retrieve available and scheduled check-ins |
| Session initialization | Request authorization to start a check-in |
| Session completion | Finalize a check-in |
| Session history | Retrieve previous sessions |
| Session summary | Retrieve an authorized summary |
| Device registration | Register push notification token |
| Preferences | Retrieve or update supported settings |

Before implementing API repositories, coordinate with Robel and obtain:

1. API base URL.
2. Authentication method.
3. Token response structure.
4. Error response structure.
5. Session lifecycle.
6. Request and response models.
7. Pagination format.
8. API documentation or Swagger URL.

Do not invent API endpoints or assume that a route exists because it appears in this guide.

## 7.1 API Client

**Location:** `core/network/`

Create:

- `api_client.dart`
- `api_endpoints.dart`
- `auth_interceptor.dart`

Requirements:

- Centralize HTTP configuration.
- Configure request timeouts.
- Attach authentication tokens.
- Handle unauthorized responses.
- Handle server errors.
- Handle network failures.
- Avoid exposing sensitive tokens in logs.

Use environment-specific configuration for development and production API URLs.

Do not commit private credentials or production secrets.

## 7.2 Repository Pattern

Keep network access out of UI screens.

For example:

```text
voice_session/
    data/
        models/
        repositories/
        sources/
    domain/
        entities/
        repositories/
    presentation/
        providers/
        screens/
        widgets/
```

The screen should interact with a Riverpod provider or controller. The provider should use a repository. The repository should communicate with the API or real-time data source.

---

# 8. State Management and Navigation

## 8.1 Riverpod

Use Riverpod for:

- Authentication state.
- Current user state.
- Companion availability.
- Voice session state.
- Session history.
- Notification preferences.
- Settings.

Avoid putting all application state in one global provider.

Separate feature-specific state.

For example:

```text
features/
    companion/
        presentation/
            providers/
                companion_provider.dart

    voice_session/
        presentation/
            providers/
                voice_session_provider.dart

    authentication/
        presentation/
            providers/
                auth_provider.dart
```

## 8.2 GoRouter

Use GoRouter for navigation.

Required logical routes:

| Route | Screen |
|---|---|
| `/login` | Login |
| `/companion` | Zemede home |
| `/voice-session` | Active voice session |
| `/session-history` | Previous sessions |
| `/session-summary` | Completed session summary |
| `/settings` | Application settings |

Authentication guards must prevent users from accessing protected routes without a valid session.

Actual route names can be adjusted during implementation.

---

# 9. Voice Integration Coordination

This is a shared responsibility.

| Developer | Responsibility |
|---|---|
| Eyerus | Flutter microphone interface, permissions, audio controls, and session UI |
| Efrata | STT, TTS, and speech interaction services |
| Tsion | Real-time transport, connection lifecycle, and infrastructure |
| Gelila | Zemede agent orchestration and AI integration |
| Robel | Backend authorization, session APIs, and data persistence |

Before integrating the voice functionality, arrange a technical discussion with Efrata and Tsion.

Agree on:

- Real-time communication technology.
- Audio encoding and supported formats.
- Audio input/output handling.
- Session initialization.
- Authentication of real-time connections.
- Session termination.
- Error handling.
- Reconnection behavior.
- Transcript delivery, if supported.

Document the agreed interface before implementation.

Do not build a separate voice architecture that conflicts with their work.

---

# 10. Security and Privacy Requirements

Efoy handles sensitive wellness information. Privacy must be considered throughout development.

Mandatory requirements:

1. Use HTTPS for production communication.
2. Store authentication tokens in secure storage.
3. Never commit credentials or API secrets.
4. Never expose Gemini API keys in Flutter.
5. Never connect directly to the database.
6. Request microphone permissions appropriately.
7. Clearly communicate when voice capture is active.
8. Require explicit user acceptance before a voice session begins.
9. Stop microphone capture after the session ends.
10. Do not store raw audio locally without explicit approval.
11. Respect backend authorization for every user-specific request.
12. Do not expose one patient's session information to another user.
13. Do not store sensitive journal or therapy information in ordinary shared preferences.
14. Avoid logging private conversation content or authentication tokens.

Zemede is a wellness companion, not a replacement for a licensed therapist.

The mobile application must not present AI-generated information as a medical diagnosis or treatment prescription.

---

# 11. Development Environment Setup

The Flutter project has already been initialized.

**Project location:**

```text
Efoy/apps/mobile
```

The initial Flutter dependencies and folder structure have already been prepared.

Before starting development, ensure that you have:

- Flutter SDK.
- Dart SDK.
- Android Studio.
- Android SDK.
- Android emulator or physical Android device.
- Git.
- VS Code or Android Studio.

Run:

```powershell
flutter doctor
```

Resolve the required Android development environment issues.

Then:

```powershell
cd apps/mobile
flutter pub get
flutter analyze
```

Test the initial application:

```powershell
flutter run
```

Use a physical device where possible when testing microphone permissions and audio behavior.

---

# 12. Git Workflow

The shared project uses the `develop` branch for integration.

Do not directly commit unfinished implementation work to `develop`.

Create your own feature branch from the latest `develop`:

```powershell
git switch develop
git pull origin develop
git switch -c feature/eyerus-mobile
```

Work within:

```text
apps/mobile/
```

Commit changes regularly.

Example:

```powershell
git add apps/mobile
git commit -m "feat(mobile): implement Zemede companion home"
```

Other suggested commit messages:

```text
feat(mobile): implement authentication
feat(mobile): implement companion availability
feat(mobile): implement voice session interface
feat(mobile): integrate voice session transport
feat(mobile): implement session history
feat(mobile): integrate push notifications
feat(mobile): implement privacy settings
test(mobile): add voice session tests
docs(mobile): document API integration
```

Push your branch:

```powershell
git push -u origin feature/eyerus-mobile
```

Create a Pull Request targeting `develop`.

Before requesting review, run:

```powershell
flutter pub get
flutter analyze
flutter test
```

Do not commit:

- `.env` files containing secrets.
- Build outputs.
- Local signing credentials.
- Personal access tokens.
- Device-specific configuration.

---

# 13. Four-Week Implementation Plan

## Week 1 — Environment, Architecture and Authentication

**Objective:** Establish the mobile foundation and connect the application to Efoy's backend.

Tasks:

- Review the existing Flutter structure.
- Configure Android development environment.
- Understand the shared authentication API.
- Implement the application theme.
- Configure GoRouter.
- Configure Riverpod.
- Implement the API client.
- Implement secure token storage.
- Build the login screen.
- Implement authentication state.
- Test login, logout, and expired sessions.

**Deliverables:**

- Working Flutter development environment.
- Application initialization.
- Navigation configuration.
- Authentication interface.
- Backend authentication integration.
- Authentication tests.

## Week 2 — Zemede Companion and Voice Session UI

**Objective:** Build the main Zemede interface and voice-session experience.

Tasks:

- Implement companion home.
- Display check-in availability.
- Implement check-in preparation screen.
- Implement microphone permission handling.
- Build voice-session interface.
- Implement microphone controls.
- Implement connection and session states.
- Implement session completion screen.
- Coordinate real-time protocol with Efrata and Tsion.

**Deliverables:**

- Functional Zemede home interface.
- Check-in availability display.
- Voice-session UI.
- Microphone permission handling.
- Session lifecycle interface.
- Agreed voice integration contract.

## Week 3 — Voice Integration and Session History

**Objective:** Connect the Flutter application to the voice and AI infrastructure.

Tasks:

- Integrate the agreed real-time communication technology.
- Integrate speech interaction services with Efrata.
- Connect to Zemede session initialization.
- Implement active session state management.
- Implement session termination.
- Implement connection error handling.
- Implement session history.
- Display authorized session summaries.
- Test real-time communication with the team.

**Deliverables:**

- Working voice-session integration.
- Connection and reconnection handling.
- Session history.
- Session completion handling.
- Integration test results.

## Week 4 — Notifications, Privacy and Final Integration

**Objective:** Stabilize the mobile application and prepare it for demonstration.

Tasks:

- Implement notification handling.
- Integrate device registration with backend.
- Implement settings.
- Implement privacy and consent interfaces.
- Test authentication security.
- Test microphone permission scenarios.
- Test network interruptions.
- Fix UI and integration bugs.
- Document the mobile architecture.
- Prepare demonstration.

**Deliverables:**

- Completed mobile companion application.
- Notification integration.
- Settings and privacy interfaces.
- Test results.
- API integration documentation.
- Demonstration-ready build.

---

# 14. Testing Requirements

Testing must cover both normal and failure scenarios.

## Unit Tests

Test:

- Authentication repositories.
- API response models.
- Session state management.
- Companion availability state.
- Session history repository.
- Error handling.

## Widget Tests

Test:

- Login screen.
- Companion home.
- Check-in availability states.
- Voice-session controls.
- Microphone permission UI.
- Session completion screen.
- Settings screen.

## Integration Tests

Test:

- Login and logout.
- Backend authentication.
- Companion availability retrieval.
- Voice-session initialization.
- Microphone permission acceptance and denial.
- Voice-session termination.
- Session history retrieval.
- Notification navigation.

## Important Failure Scenarios

- No internet connection.
- Expired access token.
- Unauthorized API request.
- Microphone permission denied.
- Microphone permission revoked.
- Voice connection interrupted.
- Zemede service unavailable.
- Session initialization failure.
- Session termination failure.

The application must show understandable error messages and provide appropriate recovery actions.

---

# 15. Daily Development Documentation

Maintain a daily development log.

**File:**

```text
docs/development-log/eyerus.md
```

Use this format:

```markdown
# Eyerus — Mobile Development Log

## Date: YYYY-MM-DD

### Completed Tasks
- 

### Files Created
- 

### Files Modified
- 

### Dependencies Added
- 

### Backend Integration
- 

### Collaboration
- 

### Problems Encountered
- 

### Solutions
- 

### Pending Tasks
- 

### Next Steps
- 
```

Update the document every working day.

For every dependency added, document:

- Package name.
- Version.
- Purpose.
- Why it was needed.

For every API integration, document:

- API capability.
- Backend owner.
- Request and response format.
- Authentication requirements.
- Integration status.

For every voice integration, document the agreed protocol and the responsible collaborators.

---

# 16. Expected Final Deliverables

By the end of the four-week development period, you must provide:

| No. | Deliverable | Acceptance Criteria |
|---|---|---|
| 1 | Flutter application foundation | Project builds and runs |
| 2 | Authentication | Shared Efoy account works |
| 3 | Zemede companion home | Displays real check-in availability |
| 4 | Voice session interface | User can start, control, and end a session |
| 5 | Voice integration | Communicates through the agreed real-time stack |
| 6 | Session history | Displays authorized historical sessions |
| 7 | Notifications | Check-in alerts navigate correctly |
| 8 | Settings and privacy | Permission and consent preferences work |
| 9 | Backend integration | Uses documented and authorized APIs |
| 10 | Automated tests | Relevant unit, widget, and integration tests pass |
| 11 | Documentation | Setup, architecture, and integration documented |
| 12 | Demonstration | Complete end-to-end mobile demonstration |

## Final Acceptance Scenario

The following scenario should work before final delivery:

1. An existing Efoy patient logs into the Flutter application.
2. The patient sees the Zemede companion home.
3. The application retrieves check-in availability.
4. The patient receives an alert when a check-in is available.
5. The patient opens the application and explicitly accepts the voice session.
6. The application requests microphone permission if necessary.
7. The voice connection is established.
8. The patient communicates with Zemede.
9. The patient can end the session.
10. The application displays the completion state.
11. The completed session is available through the authorized backend.
12. The therapist can access the relevant generated report through the React web dashboard.

The final scenario must be tested with the backend and AI services integrated. A UI-only demonstration does not count as complete end-to-end integration.

---

# 17. Collaboration and Communication

You will work closely with the following developers.

| Developer | What You Need From Them |
|---|---|
| Gelila | Overall architecture, AI service integration, and technical decisions |
| Robel | Authentication, backend APIs, and session data contracts |
| Efrata | STT/TTS interfaces and audio integration |
| Tsion | Real-time transport, session connectivity, and notifications |
| Nardos | Understanding of patient workflows and web-side functionality |
| Marta | UI/UX review and usability feedback |

Raise integration blockers early.

Do not wait until Week 4 to discover that the mobile application and voice services use incompatible protocols.

Any change to the architecture, dependency stack, or API contract should be discussed with the responsible developer before implementation.

---

# 18. Definition of Done

A feature is considered complete only when:

- Its UI is implemented.
- Its business logic is implemented.
- It integrates with the correct backend or service.
- Loading states are handled.
- Error states are handled.
- Relevant tests are written.
- `flutter analyze` passes.
- Documentation is updated.
- Changes are committed to your feature branch.
- The feature is reviewed and merged through a Pull Request.

A screen that only displays static or hardcoded data is not considered a completed integration feature.

---

# 19. Final Development Instructions

Keep these principles throughout implementation:

1. Flutter is the Zemede mobile companion, not the full Efoy patient platform.
2. React remains the main patient and therapist web application.
3. NestJS is the secure backend access layer.
4. LangGraph is responsible for Zemede's AI orchestration.
5. Efrata owns speech-processing integration.
6. Tsion coordinates real-time communication infrastructure.
7. Never create a separate patient account or AI memory system in Flutter.
8. Never connect Flutter directly to PostgreSQL.
9. Never activate the microphone without explicit user acceptance.
10. Coordinate API and real-time contracts before integrating.
11. Document progress daily.
12. Test real integration, not only UI demonstrations.

**Your primary objective is to deliver a reliable, secure, and functional mobile voice interface through which Efoy patients can interact with Zemede.**

The success of your module depends on how reliably it connects the patient, Zemede AI services, and the shared Efoy backend.
