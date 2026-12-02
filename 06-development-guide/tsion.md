
# EFOY – Detailed Development and Setup Guide
## Tsion: Real-Time Communication, Scheduling, and Notifications

**Developer:** Tsion  
**Project:** Efoy – AI-Powered Mental Wellness Platform  
**Component:** Communication and Scheduling Infrastructure  
**Development Period:** 4 Weeks (28 Days)  
**Primary Working Directory:** `services/api`

---

# 1. Your Responsibility in Efoy

Efoy is a mental wellness platform that connects patients with therapists and provides an AI Wellness Companion called **Zemede**.

Your responsibility is to implement the communication infrastructure that allows patients and therapists to communicate, schedule appointments, receive notifications, and participate in audio/video sessions.

You are responsible for five major areas:

1. **Real-time messaging:** Allow patients and therapists to communicate through chat.
2. **Audio and video communication:** Enable private audio/video sessions using LiveKit.
3. **Appointment scheduling:** Implement appointment-related scheduling and event handling.
4. **Background job processing:** Use Redis and BullMQ to execute scheduled tasks.
5. **Notifications:** Send reminders and notifications for appointments and Zemede check-ins.

You will work primarily within the existing NestJS backend.

## 1.1 What You Are NOT Responsible For

You are not responsible for:

- Developing Zemede's AI reasoning or LangGraph workflows.
- Implementing speech-to-text or text-to-speech.
- Building the Flutter interface.
- Developing the React therapist dashboard.
- Managing the main authentication system independently.
- Creating a separate patient database.
- Building a separate notification or communication backend.

Your work must integrate with Robel's existing backend architecture.

---

# 2. Understand the Efoy Architecture

Before implementing anything, understand how your components connect to the other services.

```text
                       EFOY PLATFORM
                             |
              +--------------+--------------+
              |                             |
              v                             v
       REACT WEB APP                  FLUTTER APP
         NARDOS                          EYERUS
              |                             |
              +--------------+--------------+
                             |
                             v
                       NESTJS API
                          ROBEL
                             |
       +---------------------+----------------------+
       |                     |                      |
       v                     v                      v
  SOCKET.IO               LIVEKIT              REDIS/BULLMQ
   CHAT                 AUDIO/VIDEO           BACKGROUND JOBS
       |                     |                      |
       +---------------------+----------------------+
                             |
                             v
                      NOTIFICATION SERVICE
                             |
                             v
                         FIREBASE
                            FCM
```

## 2.1 Component Responsibilities

| Component | Developer | Responsibility |
|---|---|---|
| Main backend | Robel | NestJS, authentication, database and shared APIs |
| Real-time communication | Tsion | Socket.IO, LiveKit and communication infrastructure |
| Mobile interface | Eyerus | Flutter Zemede companion |
| Web application | Nardos | React patient and therapist interfaces |
| Voice processing | Efrata | STT, TTS and audio processing |
| AI agent | Gelila | FastAPI, LangGraph and Zemede |
| UI/UX and QA | Marta | Design, testing and verification |

## 2.2 Important Architecture Rule

The existing NestJS backend remains the central backend.

You must not create a separate database or independent authentication system.

Your services should use:

- Robel's existing authentication and authorization.
- Robel's existing database models and relationships.
- The shared Redis instance.
- The agreed API contracts.
- The existing patient and therapist identities.

You are extending the backend, not replacing it.

---

# 3. Tools and Software You Need to Install

Complete the following installation steps before implementation.

## 3.1 Install Git

Git is required to manage your changes.

Download:

https://git-scm.com/downloads

After installation, open PowerShell:

```powershell
git --version
```

Configure your Git identity if necessary:

```powershell
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

Use your GitHub-associated email.

## 3.2 Install Node.js

The Efoy backend uses NestJS and TypeScript.

The team's current environment uses:

- Node.js 24.18.0
- npm 11.16.0

Download Node.js:

https://nodejs.org/

Install the compatible Node.js version used by the project.

Verify:

```powershell
node --version
npm --version
```

If the backend repository specifies a different supported version, follow the repository configuration.

## 3.3 Install Visual Studio Code

Download:

https://code.visualstudio.com/

Recommended extensions:

- ESLint
- Prettier
- Docker
- GitLens
- REST Client
- NestJS Files (optional)

## 3.4 Install Docker Desktop

Docker is required for local infrastructure and service testing.

Download:

https://www.docker.com/products/docker-desktop/

Verify:

```powershell
docker --version
docker compose version
```

## 3.5 Install Redis

Redis is used for background jobs and scheduling.

The Efoy project already has Redis configured through Docker Compose.

**Do not install a separate Redis server unless the existing project setup requires it.**

From the Efoy root:

```powershell
docker compose ps
```

Confirm that the Redis container is running.

Test Redis:

```powershell
docker exec -it efoy-redis redis-cli ping
```

The expected response is:

```text
PONG
```

If the container name differs, check it with:

```powershell
docker ps
```

## 3.6 Install Postman (Optional)

Download:

https://www.postman.com/downloads/

Use Postman to test REST APIs.

Socket.IO testing can be performed using a compatible Socket.IO client or a small test application.

## 3.7 Create a LiveKit Account and Project

LiveKit will provide audio/video room infrastructure.

Start with:

https://livekit.io/

Create an account and a development project.

You will need:

- LiveKit server URL.
- LiveKit API key.
- LiveKit API secret.

Keep these credentials private.

Do not commit them to GitHub.

For local development, use LiveKit's development environment or an appropriately configured local server.

## 3.8 Configure Firebase Cloud Messaging

Firebase Cloud Messaging (FCM) will be used to send push notifications.

Open:

https://console.firebase.google.com/

Follow these steps:

1. Create or access the Efoy Firebase project.
2. Open Project Settings.
3. Configure the appropriate Android application.
4. Obtain the Firebase service-account configuration through the approved project process.
5. Store server credentials securely.
6. Coordinate with Eyerus regarding the Flutter Firebase configuration.

Do not commit service-account JSON files or private credentials.

For server-side notification delivery, use Firebase Admin SDK.

---

# 4. Prepare Your Efoy Development Environment

All your development must happen inside the existing Efoy repository.

**Do not create a separate NestJS repository.**

Open PowerShell.

## Step 1: Navigate to the project root

```powershell
cd C:\Users\hp\Downloads\Efoy
```

## Step 2: Verify the repository

```powershell
Get-ChildItem
```

You should see folders such as:

```text
apps
docs
services
```

## Step 3: Update your local branch

```powershell
git checkout develop
git pull origin develop
```

If you have uncommitted work, preserve or commit it before pulling.

## Step 4: Create your feature branch

```powershell
git checkout -b feature/realtime-communication
```

If the branch already exists, check it out rather than creating it again.

## Step 5: Navigate to the existing backend

```powershell
cd services\api
```

Verify:

```powershell
Get-ChildItem
```

You should see the NestJS application files and `package.json`.

---

# 5. Understand the Existing Backend Before Modifying It

Robel owns the main backend.

Before implementing your modules, inspect the existing code.

Run:

```powershell
npm install
```

Then inspect:

```powershell
Get-Content package.json
```

Check the existing modules:

```powershell
Get-ChildItem .\src
```

Inspect:

- Authentication module.
- Database module.
- Prisma service.
- Configuration module.
- Existing environment variables.
- Existing API structure.

**Do not recreate existing modules or duplicate Prisma configuration.**

Coordinate with Robel before adding dependencies, changing database models, or modifying the main application module.

---

# 6. Required Technology Stack

| Technology | Purpose |
|---|---|
| NestJS | Main backend framework |
| TypeScript | Backend implementation |
| Socket.IO | Real-time messaging |
| LiveKit | Audio/video infrastructure |
| Redis | Job storage and background processing |
| BullMQ | Scheduled and queued jobs |
| Firebase Admin SDK | Push notification delivery |
| PostgreSQL | Shared application database |
| Prisma | Database access |
| Jest | Testing |
| Docker | Local and production deployment |

---

# 7. Your Required Backend Folder Structure

Your work belongs inside the existing NestJS project.

Target structure:

```text
services/api/src/
│
├── communication/
│   ├── communication.module.ts
│   ├── communication.gateway.ts
│   ├── communication.service.ts
│   ├── communication.controller.ts
│   ├── dto/
│   │   ├── send-message.dto.ts
│   │   └── join-room.dto.ts
│   └── guards/
│       └── websocket-auth.guard.ts
│
├── chat/
│   ├── chat.module.ts
│   ├── chat.controller.ts
│   ├── chat.service.ts
│   ├── chat.gateway.ts
│   ├── dto/
│   └── entities/
│
├── appointments/
│   ├── appointments.module.ts
│   ├── appointments.controller.ts
│   ├── appointments.service.ts
│   ├── appointments.gateway.ts
│   ├── dto/
│   └── services/
│
├── notifications/
│   ├── notifications.module.ts
│   ├── notifications.controller.ts
│   ├── notifications.service.ts
│   ├── notifications.gateway.ts
│   ├── providers/
│   │   └── firebase.provider.ts
│   └── dto/
│
├── scheduler/
│   ├── scheduler.module.ts
│   ├── scheduler.service.ts
│   ├── scheduler.processor.ts
│   ├── jobs/
│   └── dto/
│
└── integrations/
    ├── livekit/
    │   ├── livekit.module.ts
    │   ├── livekit.service.ts
    │   └── livekit.controller.ts
    │
    └── firebase/
        ├── firebase.module.ts
        └── firebase.service.ts
```

This is the target structure.

Some folders may already exist. Inspect them before creating anything.

Do not create empty modules merely to complete the tree.

---

# 8. Configure Required Dependencies

From:

```text
Efoy/services/api
```

Install the dependencies required for your responsibilities.

## 8.1 Socket.IO

Run:

```powershell
npm install @nestjs/websockets @nestjs/platform-socket.io socket.io
```

These packages support real-time communication through NestJS.

## 8.2 Redis and BullMQ

Run:

```powershell
npm install bullmq ioredis
```

BullMQ will manage background jobs, while Redis stores job information.

## 8.3 LiveKit

Run:

```powershell
npm install livekit-server-sdk
```

This package allows the backend to create rooms and generate access tokens.

The Flutter application will use the appropriate LiveKit client SDK separately.

## 8.4 Firebase Admin

Run:

```powershell
npm install firebase-admin
```

This allows the backend to send push notifications using Firebase Cloud Messaging.

## 8.5 Validation and Configuration

Check whether the project already has these dependencies before installing duplicates.

Potential dependencies include:

```powershell
npm install @nestjs/config class-validator class-transformer
```

Robel may already have installed them.

Do not install a second version or duplicate configuration unnecessarily.

---

# 9. Configure Environment Variables

Coordinate with Robel before editing the root `.env`.

Your communication and scheduling services will require configuration similar to:

```env
# Redis
REDIS_URL=redis://localhost:6379

# LiveKit
LIVEKIT_URL=
LIVEKIT_API_KEY=
LIVEKIT_API_SECRET=

# Firebase
FIREBASE_PROJECT_ID=
FIREBASE_CLIENT_EMAIL=
FIREBASE_PRIVATE_KEY=

# Scheduler
DEFAULT_TIMEZONE=Africa/Addis_Ababa
```

These are examples of configuration keys.

Use the project's existing environment configuration conventions.

Important:

- Never commit `.env`.
- Never expose LiveKit secrets to Flutter or React.
- Never expose Firebase service-account credentials to clients.
- Validate required environment variables during application startup.
- Keep production credentials separate from development credentials.

---

# 10. Feature One: Real-Time Chat Using Socket.IO

## 10.1 Objective

Allow patients and therapists to exchange messages in real time.

The chat functionality should support:

- Sending messages.
- Receiving messages instantly.
- Conversation rooms.
- Message history.
- Typing indicators.
- Message delivery/read status.
- Reconnection handling.

## 10.2 Expected Architecture

```text
PATIENT WEB APP
      |
      v
SOCKET.IO CONNECTION
      |
      v
NESTJS CHAT GATEWAY
      |
      v
AUTHORIZATION CHECK
      |
      v
CHAT SERVICE
      |
      v
POSTGRESQL
      |
      v
THERAPIST RECEIVES MESSAGE
```

## 10.3 Required implementation

Create:

```text
src/chat/chat.gateway.ts
src/chat/chat.service.ts
src/chat/chat.module.ts
```

The gateway should:

1. Authenticate the connecting user.
2. Verify access to the requested conversation.
3. Join the authorized conversation room.
4. Receive messages.
5. Validate message payloads.
6. Call the chat service.
7. Broadcast authorized messages.
8. Handle disconnections.

The service should:

- Persist messages through Robel's existing Prisma service.
- Retrieve conversation history.
- Validate sender and recipient permissions.
- Update delivery/read status.
- Prevent unauthorized access to another patient's conversation.

## 10.4 Suggested Socket.IO events

| Event | Purpose |
|---|---|
| `conversation:join` | Join an authorized conversation |
| `message:send` | Send a message |
| `message:new` | Receive a new message |
| `message:delivered` | Delivery confirmation |
| `message:read` | Read confirmation |
| `typing:start` | User starts typing |
| `typing:stop` | User stops typing |
| `conversation:error` | Communication error |

The event names are proposed conventions. Coordinate with Nardos and Robel before finalizing them.

## 10.5 Security requirements

- Authenticate every socket connection.
- Authorize every room join.
- Verify conversation membership.
- Never trust a client-supplied sender ID.
- Validate message payloads.
- Apply rate limits.
- Avoid exposing private messages in logs.

---

# 11. Feature Two: Audio and Video Calls Using LiveKit

## 11.1 Objective

Enable private audio and video sessions between patients and therapists.

LiveKit will manage the real-time media infrastructure.

Your responsibility is to integrate LiveKit with the NestJS backend.

## 11.2 Expected architecture

```text
PATIENT WEB APP
       |
       v
NESTJS BACKEND
       |
       v
LIVEKIT SERVICE
       |
       v
PRIVATE LIVEKIT ROOM
       |
       +---------------------+
       |                     |
       v                     v
PATIENT CLIENT         THERAPIST CLIENT
       |                     |
       +----------+----------+
                  |
                  v
          AUDIO / VIDEO CALL
```

## 11.3 Required implementation

Create:

```text
src/integrations/livekit/livekit.service.ts
src/integrations/livekit/livekit.module.ts
src/integrations/livekit/livekit.controller.ts
```

Implement:

1. Room creation.
2. Unique room names.
3. Participant access tokens.
4. Token expiration.
5. Room access authorization.
6. Room lifecycle management.
7. Session-related error handling.

## 11.4 Required API

Proposed endpoint:

```http
POST /api/v1/communication/rooms/token
```

Example request:

```json
{
  "appointmentId": "appointment-id",
  "participantRole": "patient"
}
```

Example response:

```json
{
  "roomName": "efoy-session-example",
  "serverUrl": "LIVEKIT_SERVER_URL",
  "token": "TEMPORARY_ACCESS_TOKEN"
}
```

The backend must determine the authenticated user's identity and verify their appointment access.

Never allow the client to request arbitrary rooms or generate its own access token.

## 11.5 Important responsibilities

- Create private rooms for authorized sessions.
- Prevent unrelated users from joining.
- Generate participant-specific tokens.
- Use short-lived access tokens.
- Avoid exposing the LiveKit API secret.
- Coordinate room lifecycle with appointment status.

---

# 12. Feature Three: Appointment Scheduling

## 12.1 Objective

Enable patients and therapists to schedule and manage appointments.

The React application will provide the interface, while your backend services will manage scheduling-related operations.

## 12.2 Required functionality

- Create appointment.
- View appointment.
- Confirm appointment.
- Reschedule appointment.
- Cancel appointment.
- Prevent conflicting appointments.
- Trigger appointment reminders.
- Notify relevant participants about appointment changes.

## 12.3 Scheduling rules

The backend should verify:

1. The therapist is available.
2. The patient is authorized to book.
3. The requested time is valid.
4. The appointment does not conflict with an existing booking.
5. The appointment duration is valid.
6. The time zone is handled consistently.

Use the project's agreed timezone policy.

For the initial Ethiopia-focused deployment, `Africa/Addis_Ababa` is a useful default, but timestamps should be stored consistently, preferably in UTC, with timezone-aware conversion at the application boundaries.

## 12.4 Important collaboration

Robel owns the appointment database models and migrations.

You own the scheduling logic, job scheduling and communication events.

Do not independently create duplicate appointment tables.

Coordinate with Robel on the Prisma schema before implementing appointment operations.

## 12.5 Appointment API examples

These are proposed routes and must be aligned with Robel's backend API conventions.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/v1/appointments` | Create appointment |
| GET | `/api/v1/appointments/:id` | Retrieve appointment |
| PATCH | `/api/v1/appointments/:id` | Update appointment |
| POST | `/api/v1/appointments/:id/cancel` | Cancel appointment |
| POST | `/api/v1/appointments/:id/confirm` | Confirm appointment |

---

# 13. Feature Four: Background Scheduling with Redis and BullMQ

This is one of your most important responsibilities.

Efoy needs background jobs for:

- Appointment reminders.
- Scheduled Zemede check-ins.
- Notification delivery.
- Reminder retries.
- Appointment event processing.

## 13.1 Why BullMQ?

A normal HTTP request should not remain open while waiting for a future reminder.

BullMQ allows the application to schedule work and execute it later.

Example:

```text
PATIENT BOOKS APPOINTMENT
          |
          v
NESTJS BACKEND
          |
          v
BULLMQ JOB CREATED
          |
          v
REDIS STORES JOB
          |
          v
SCHEDULED TIME ARRIVES
          |
          v
BACKGROUND WORKER
          |
          v
NOTIFICATION SERVICE
          |
          v
PATIENT RECEIVES REMINDER
```

## 13.2 Create scheduler module

Create:

```text
src/scheduler/scheduler.module.ts
src/scheduler/scheduler.service.ts
src/scheduler/scheduler.processor.ts
```

## 13.3 Required job types

| Job | Purpose |
|---|---|
| `appointment-reminder` | Remind users about appointments |
| `zemede-checkin` | Trigger scheduled AI check-ins |
| `notification-delivery` | Deliver queued notifications |
| `appointment-cancelled` | Process cancellation events |

## 13.4 Appointment reminder workflow

When an appointment is confirmed:

1. Receive the appointment event.
2. Calculate reminder times.
3. Create BullMQ jobs.
4. Store jobs in Redis.
5. Execute the jobs at their scheduled times.
6. Send notifications.
7. Record the outcome.
8. Retry eligible failures.

When an appointment is cancelled or rescheduled:

- Remove or replace the previous reminder jobs.
- Create new jobs if required.
- Prevent the old reminder from being delivered.

## 13.5 Reliability requirements

Implement:

- Duplicate-job prevention.
- Job retry policies.
- Exponential backoff where appropriate.
- Failed-job handling.
- Job logging without sensitive message content.
- Job cancellation.
- Idempotent processing.

A reminder must not be delivered multiple times because a job was retried.

Use stable job IDs based on the relevant event and reminder type.

---

# 14. Feature Five: Scheduled Zemede Check-ins

This feature connects your scheduling infrastructure with Gelila's AI agent and Efrata's voice processing.

## 14.1 Objective

Allow Zemede to initiate scheduled voice check-in availability according to patient-configured preferences.

For example:

- Morning check-in.
- Evening check-in.
- Daily emotional check-in.
- Therapist-configured journal follow-up.

The scheduling system determines when a check-in becomes available.

**Important:** The scheduler must not silently activate the patient's microphone or automatically start an audio recording.

The patient must explicitly accept and start the voice conversation through the Flutter interface.

Notifications are optional alerts that a scheduled voice check-in is available.

## 14.2 Expected architecture

```text
THERAPIST / PATIENT CONFIGURATION
                |
                v
          NESTJS BACKEND
                |
                v
          REDIS + BULLMQ
                |
          Scheduled job
                |
                v
       CHECK-IN EVENT CREATED
                |
        +-------+-------+
        |               |
        v               v
   NOTIFICATION     ZEMEDE AGENT
        |               |
        v               v
   FLUTTER ALERT    CHECK-IN CONTEXT
        |               |
        +-------+-------+
                |
                v
       PATIENT ACCEPTS SESSION
                |
                v
       EYERUS + EFRATA VOICE
```

## 14.3 Required implementation

Implement a scheduling workflow that:

1. Receives the configured check-in schedule.
2. Validates the patient's timezone.
3. Validates allowed check-in intervals.
4. Checks quiet hours.
5. Creates the appropriate BullMQ job.
6. Triggers the check-in event at the correct time.
7. Makes the check-in available to Zemede.
8. Optionally sends a notification.
9. Prevents duplicate check-ins.
10. Handles rescheduling and cancellation.

## 14.4 Quiet-hour rules

The patient should be able to define periods when check-in notifications are not appropriate.

The scheduler must respect those preferences.

For example:

```text
Check-in time: 08:00
Quiet hours: 22:00–07:00
Timezone: Africa/Addis_Ababa
```

The scheduler must correctly handle quiet-hour boundaries, timezone conversions and daylight-saving changes where applicable.

Do not hardcode a single patient's schedule.

## 14.5 Coordination with Gelila

Gelila owns the AI agent and its check-in conversation logic.

You provide:

- Scheduled event creation.
- Event delivery.
- Patient and workspace identifiers.
- Schedule metadata.
- Retry and duplicate prevention.

Gelila determines:

- Which journal questions to ask.
- How the conversation proceeds.
- How the responses are analyzed.
- How reports are generated.

You must not implement a second check-in reasoning engine.

## 14.6 Coordination with Efrata

Efrata owns STT and TTS.

Coordinate the check-in lifecycle so that:

- A scheduled check-in becomes available.
- The patient can accept it.
- The voice interface starts.
- STT processes the patient's speech.
- Zemede generates its response.
- TTS generates the audio.
- The session can finish and be recorded through the agreed backend workflow.

---

# 15. Feature Six: Push Notifications Using Firebase FCM

## 15.1 Objective

Send notifications to patients and therapists when relevant events occur.

Examples:

- Appointment reminders.
- Appointment confirmation.
- Appointment cancellation.
- Therapist messages.
- Scheduled Zemede check-in availability.
- Relevant platform reminders.

## 15.2 Required implementation

Create:

```text
src/notifications/notifications.module.ts
src/notifications/notifications.service.ts
src/integrations/firebase/firebase.service.ts
```

Implement:

1. Firebase Admin initialization.
2. Device-token registration integration.
3. Push notification sending.
4. Notification payload validation.
5. Delivery error handling.
6. Invalid device-token handling.
7. Retry behavior where appropriate.

Robel should own the underlying device-token and notification persistence schema unless the team explicitly assigns those database changes to you.

## 15.3 Example notification payload

```json
{
  "title": "Zemede Check-in Available",
  "body": "Your scheduled voice check-in is ready.",
  "data": {
    "type": "zemede_checkin",
    "sessionId": "session-id"
  }
}
```

Do not include private mental-health journal content in push notification previews.

Keep notification messages discreet and respectful.

## 15.4 Notification rules

- Do not send duplicate reminders.
- Respect notification preferences.
- Respect quiet hours.
- Do not include sensitive patient content.
- Handle expired or invalid device tokens.
- Avoid sending notifications after cancellation.
- Ensure users receive only notifications they are authorized to see.

---

# 16. API and Event Contract Coordination

Your implementation depends on API contracts agreed with the other developers.

Before finalizing endpoints and event names, coordinate with:

| Developer | Required coordination |
|---|---|
| Robel | Authentication, database models, appointment APIs, Redis configuration |
| Eyerus | Flutter chat, call, check-in and notification integration |
| Nardos | Therapist dashboard, patient messaging and appointment interfaces |
| Gelila | Zemede check-in scheduling and agent event integration |
| Efrata | Voice-session lifecycle and STT/TTS integration |
| Marta | UI states, notification behavior and QA |

Document all final contracts.

Do not invent API endpoints that conflict with the existing backend.

---

# 17. Testing Requirements

Testing must cover each communication feature independently and as part of the integrated platform.

## 17.1 Socket.IO Tests

- Authenticated connection.
- Unauthorized connection rejection.
- Authorized conversation joining.
- Sending messages.
- Receiving messages.
- Typing events.
- Read status.
- Reconnection.
- Unauthorized room access rejection.

## 17.2 LiveKit Tests

- Room creation.
- Participant token generation.
- Token expiration.
- Unauthorized room access.
- Patient joining.
- Therapist joining.
- Room lifecycle.
- Audio/video session connectivity.

## 17.3 Appointment Tests

- Appointment creation.
- Appointment confirmation.
- Rescheduling.
- Cancellation.
- Conflicting appointment rejection.
- Reminder updates after rescheduling.

## 17.4 Scheduler Tests

- Job creation.
- Job execution.
- Duplicate-job prevention.
- Job cancellation.
- Retry behavior.
- Quiet-hour enforcement.
- Timezone correctness.
- Missed or delayed job handling.

## 17.5 Notification Tests

- Valid device token.
- Invalid device token.
- Successful notification delivery.
- Failed delivery.
- Duplicate notification prevention.
- Quiet-hour behavior.
- Notification after cancellation prevention.

## 17.6 End-to-End Tests

Demonstrate:

1. A patient books an appointment.
2. The therapist receives the appointment information.
3. The patient receives a confirmation.
4. The reminder is scheduled.
5. The reminder arrives at the correct time.
6. Patient and therapist can join a private LiveKit session.
7. They can communicate through audio/video.
8. A patient and therapist can exchange chat messages.
9. A scheduled Zemede check-in becomes available.
10. The patient receives an optional notification and can start the voice check-in.

---

# 18. Four-Week Development Schedule

## Week 1 – Environment Setup and Infrastructure

Tasks:

1. Install Git.
2. Install Node.js.
3. Install VS Code.
4. Install Docker Desktop.
5. Configure access to the Efoy repository.
6. Inspect Robel's existing NestJS backend.
7. Verify Redis is running.
8. Install Socket.IO dependencies.
9. Install BullMQ and Redis dependencies.
10. Set up LiveKit development credentials.
11. Configure Firebase project access.
12. Create your feature branch.
13. Document communication architecture.

Deliverables:

- Working development environment.
- Redis connection verified.
- Socket.IO dependencies installed.
- LiveKit development project configured.
- Firebase configuration prepared.
- Architecture documentation.

## Week 2 – Chat, LiveKit and Appointment Integration

Tasks:

1. Implement authenticated Socket.IO gateway.
2. Implement authorized conversation rooms.
3. Implement real-time messaging.
4. Implement message status events.
5. Integrate LiveKit.
6. Implement private room creation.
7. Implement participant token generation.
8. Coordinate appointment APIs with Robel.
9. Implement appointment-related communication events.
10. Test with Eyerus and Nardos.

Deliverables:

- Working real-time chat.
- LiveKit room creation.
- Secure participant tokens.
- Appointment integration.
- Integration documentation.

## Week 3 – Scheduling, Notifications and Zemede Check-ins

Tasks:

1. Configure BullMQ.
2. Implement background job processing.
3. Implement appointment reminders.
4. Implement reminder cancellation and rescheduling.
5. Integrate Firebase Admin.
6. Implement push notifications.
7. Implement scheduled Zemede check-in jobs.
8. Implement quiet-hour handling.
9. Implement retry and duplicate-job protection.
10. Coordinate with Gelila and Efrata.

Deliverables:

- Working scheduling system.
- Appointment reminders.
- Push notifications.
- Scheduled Zemede check-ins.
- Retry and duplicate prevention.

## Week 4 – Integration, Testing and Deployment

Tasks:

1. Test Socket.IO communication.
2. Test LiveKit calls.
3. Test appointment scheduling.
4. Test background jobs.
5. Test push notifications.
6. Test quiet-hour behavior.
7. Test the complete Zemede check-in workflow.
8. Fix integration bugs.
9. Complete documentation.
10. Prepare the final demonstration.

Deliverables:

- Complete communication infrastructure.
- Tested scheduling system.
- Working notifications.
- Integrated Zemede check-in scheduling.
- Test report.
- Final demonstration.

---

# 19. Git Workflow

From the Efoy root:

```powershell
cd C:\Users\hp\Downloads\Efoy
```

Check your branch:

```powershell
git branch
git status
```

Create your feature branch if you have not already:

```powershell
git checkout develop
git pull origin develop
git checkout -b feature/realtime-communication
```

Commit chat implementation:

```powershell
git add services/api
git commit -m "feat(communication): implement realtime chat"
```

Commit LiveKit integration:

```powershell
git add services/api
git commit -m "feat(communication): integrate LiveKit rooms"
```

Commit scheduling:

```powershell
git add services/api
git commit -m "feat(scheduler): implement background scheduling"
```

Commit notifications:

```powershell
git add services/api
git commit -m "feat(notifications): implement push notifications"
```

Push your branch:

```powershell
git push -u origin feature/realtime-communication
```

Create a Pull Request targeting `develop`.

Never push directly to `main`.

---

# 20. Required Documentation

Maintain these documents:

```text
services/api/docs/
├── communication-architecture.md
├── socket-events.md
├── livekit-integration.md
├── appointment-scheduling.md
├── background-jobs.md
├── notification-system.md
└── testing-report.md
```

If the backend documentation directory does not exist, coordinate with Robel before creating it.

Document:

- Socket.IO event names and payloads.
- LiveKit room creation and token generation.
- Appointment scheduling rules.
- BullMQ job types.
- Retry and cancellation behavior.
- Notification payloads.
- Quiet-hour rules.
- Integration requirements.

Also maintain a daily development log:

```markdown
# Development Log

## Date

## Tasks Completed

## Files Created or Modified

## Technologies and APIs Used

## Tests Performed

## Issues Encountered

## Solutions

## Pending Tasks

## Integration Dependencies
```

---

# 21. Definition of Done

Your implementation is complete when:

- [ ] Development environment is configured.
- [ ] Existing Redis service works.
- [ ] Socket.IO gateway is implemented.
- [ ] Socket authentication is implemented.
- [ ] Authorized real-time chat works.
- [ ] Message history and status work.
- [ ] LiveKit integration works.
- [ ] Private rooms can be created.
- [ ] Secure participant tokens are generated.
- [ ] Appointment scheduling integration works.
- [ ] Appointment reminders are scheduled.
- [ ] BullMQ background processing works.
- [ ] Duplicate jobs are prevented.
- [ ] Job retries and cancellation work.
- [ ] Scheduled Zemede check-ins work.
- [ ] Quiet hours are respected.
- [ ] Firebase notifications work.
- [ ] Invalid device tokens are handled.
- [ ] Eyerus integration is complete.
- [ ] Nardos integration is complete.
- [ ] Gelila and Efrata integration is complete.
- [ ] Automated tests pass.
- [ ] Documentation is complete.
- [ ] Changes are committed to your feature branch.

---

# 22. Final Demonstration Scenario

At the end of the development period, demonstrate the following.

## Scenario A: Patient and Therapist Chat

1. Patient logs into Efoy.
2. Patient opens a therapist conversation.
3. Patient sends a message.
4. Therapist receives the message instantly.
5. Therapist responds.
6. Patient receives the response.
7. Message delivery and read states update correctly.

## Scenario B: Audio/Video Appointment

1. Patient books an appointment.
2. Therapist confirms it.
3. The system creates the appropriate reminder jobs.
4. Patient and therapist receive the appropriate notifications.
5. At the appointment time, the patient opens the session.
6. The backend issues an authorized LiveKit token.
7. Patient and therapist join the private room.
8. Audio/video communication works.

## Scenario C: Scheduled Zemede Check-in

1. Patient has a configured check-in schedule.
2. BullMQ schedules the check-in job.
3. The scheduled time arrives.
4. The backend makes the check-in available.
5. An optional notification is sent.
6. Patient opens Zemede through Flutter.
7. Patient accepts the voice session.
8. Efrata's STT/TTS and Gelila's agent handle the conversation.

The microphone must never activate automatically as a result of a scheduled job.

---

# 23. Your First-Day Checklist

Start in this order:

- [ ] Install Git.
- [ ] Install Node.js.
- [ ] Install VS Code and recommended extensions.
- [ ] Install Docker Desktop.
- [ ] Open the Efoy repository.
- [ ] Create `feature/realtime-communication`.
- [ ] Navigate to `services/api`.
- [ ] Inspect Robel's existing NestJS structure.
- [ ] Verify Redis is running.
- [ ] Install Socket.IO dependencies.
- [ ] Install BullMQ and Redis dependencies.
- [ ] Set up LiveKit development credentials.
- [ ] Coordinate Firebase project access.
- [ ] Confirm API contracts with Robel.
- [ ] Document the communication architecture.

**Do not implement all five features simultaneously.**

Start by proving that Socket.IO works with authenticated users. Then integrate LiveKit. After those communication features work, implement appointment scheduling, BullMQ background jobs and notifications.

Your final responsibility is to make sure patients and therapists can communicate reliably and that Efoy's scheduled events and notifications work correctly across the platform.
