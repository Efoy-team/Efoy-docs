
# Robel — Backend and Database Development Guide

**Role:** Backend Developer & Database Engineer  
**Primary Responsibility:** Design, implement, secure, test, and document Efoy's backend API and PostgreSQL database.

**Primary Technologies:**
- Node.js and TypeScript
- NestJS
- PostgreSQL
- Prisma ORM
- Docker and Docker Compose
- Redis
- JWT Authentication
- REST API
- Swagger / OpenAPI
- Jest and Supertest
- Postman

---

# 1. Role and Responsibilities

Robel is responsible for implementing the backend infrastructure that connects the Efoy mobile application, therapist dashboard, and AI service.

His responsibilities include:

1. Design and implement the PostgreSQL database.
2. Define database relationships, constraints, indexes, and migrations using Prisma.
3. Implement authentication and authorization.
4. Implement patient and therapist profile management.
5. Implement therapist-patient workspaces and invitation management.
6. Implement journal and exercise APIs.
7. Implement AI check-in and report management endpoints.
8. Implement appointment and notification APIs.
9. Integrate the backend with the Python AI service.
10. Implement API security, validation, and error handling.
11. Write automated tests.
12. Maintain API documentation.
13. Document daily development progress and database changes.

Robel must coordinate with Gelila before changing shared API contracts, database structures, or integration interfaces.

---

# 2. Development Environment

## 2.1 Required Tools

| Tool | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| npm | Package management |
| NestJS CLI | Backend application development |
| PostgreSQL | Relational database |
| Prisma | ORM and database migrations |
| Docker Desktop | Running PostgreSQL and Redis |
| Redis | Background jobs and temporary data |
| Postman | API testing |
| Git and GitHub | Version control |
| VS Code | Development environment |

The shared Efoy development environment has already been initialized.

The following are available:

- NestJS project: `services/api/`
- PostgreSQL Docker container: `efoy-postgres`
- Redis Docker container: `efoy-redis`
- PostgreSQL database: `efoy_dev`
- PostgreSQL user: `efoy_user`
- PostgreSQL host port: `5433`
- Redis host port: `6379`

**Important:** Do not install another PostgreSQL server or create a separate database for the project.

## 2.2 Start the Shared Infrastructure

From the Efoy repository root:

```powershell
docker compose up -d
```

Check the containers:

```powershell
docker compose ps
```

Check PostgreSQL:

```powershell
docker exec efoy-postgres pg_isready -U efoy_user -d efoy_dev
```

Check Redis:

```powershell
docker exec efoy-redis redis-cli ping
```

Expected Redis response:

```text
PONG
```

## 2.3 Start the NestJS Backend

Navigate to:

```powershell
cd services/api
```

Install dependencies when necessary:

```powershell
npm install
```

Start the development server:

```powershell
npm run start:dev
```

The backend should be accessible at:

```text
http://localhost:3000
```

Do not commit `.env` files or expose database credentials.

---

# 3. Backend Folder Ownership

Robel primarily works inside `services/api/`.

## 3.1 Main Folder Structure

```text
services/api/
│
├── prisma/
│   ├── schema.prisma
│   └── migrations/
│
├── src/
│   ├── main.ts
│   ├── app.module.ts
│   │
│   ├── common/
│   │   ├── decorators/
│   │   ├── filters/
│   │   ├── guards/
│   │   ├── interceptors/
│   │   ├── middleware/
│   │   ├── pipes/
│   │   └── utils/
│   │
│   ├── config/
│   │   ├── configuration.ts
│   │   └── validation.ts
│   │
│   ├── database/
│   │   └── prisma/
│   │       ├── prisma.module.ts
│   │       └── prisma.service.ts
│   │
│   ├── modules/
│   │   ├── auth/
│   │   ├── users/
│   │   ├── patients/
│   │   ├── therapists/
│   │   ├── workspaces/
│   │   ├── journals/
│   │   ├── exercises/
│   │   ├── check-ins/
│   │   ├── appointments/
│   │   ├── notifications/
│   │   └── health/
│   │
│   └── integrations/
│       ├── ai/
│       ├── realtime/
│       └── storage/
│
├── test/
├── .env
├── package.json
└── tsconfig.json
```

## 3.2 Files and Folders Robel Owns

| Location | Responsibility |
|---|---|
| `prisma/schema.prisma` | Database models and relationships |
| `prisma/migrations/` | Database migration history |
| `src/database/prisma/` | Prisma service and database module |
| `src/modules/auth/` | Authentication and authorization |
| `src/modules/users/` | User account management |
| `src/modules/patients/` | Patient profiles |
| `src/modules/therapists/` | Therapist profiles |
| `src/modules/workspaces/` | Therapist-patient workspace management |
| `src/modules/journals/` | Journal templates, questions, and entries |
| `src/modules/exercises/` | Exercise management and assignments |
| `src/modules/check-ins/` | AI check-in records and responses |
| `src/modules/appointments/` | Appointment management |
| `src/modules/notifications/` | Notification records and preferences |
| `src/modules/health/` | Backend health-check endpoint |
| `src/integrations/ai/` | Backend communication with AI service |
| `src/common/` | Shared backend components |
| `src/config/` | Application configuration |
| `test/` | Backend integration tests |

Robel must not modify the Flutter application or React dashboard as part of his normal implementation work.

---

# 4. Implementation Standards

## 4.1 NestJS Module Structure

Every feature module should follow a consistent structure.

Example: `src/modules/workspaces/`

```text
workspaces/
├── dto/
│   ├── create-workspace.dto.ts
│   ├── update-workspace.dto.ts
│   └── invite-patient.dto.ts
│
├── workspaces.controller.ts
├── workspaces.service.ts
├── workspaces.module.ts
└── workspaces.service.spec.ts
```

Responsibilities:

**Controller**
- Receive HTTP requests.
- Validate request data through DTOs.
- Call the appropriate service.
- Return API responses.

**Service**
- Implement business logic.
- Interact with Prisma.
- Apply business rules and permissions.
- Handle database operations.

**DTO**
- Define and validate incoming data.
- Reject invalid input.

**Module**
- Register controllers and providers.
- Import required dependencies.

**Tests**
- Verify business logic and API behavior.

Use this pattern consistently across feature modules.

## 4.2 Database Implementation Standards

Robel must:

- Use PostgreSQL as the primary database.
- Use Prisma for database access.
- Define relationships using Prisma relations.
- Use appropriate unique constraints and indexes.
- Use UUID identifiers where appropriate.
- Use timestamps such as `createdAt` and `updatedAt`.
- Define explicit deletion and retention behavior.
- Use transactions for operations that must succeed or fail together.
- Avoid exposing internal database records directly through API responses.
- Never store plaintext passwords.
- Never commit secrets or real patient information.

Before implementing models, Robel must prepare and review the Entity Relationship Diagram (ERD).

The initial database design should cover:

1. User accounts and roles.
2. Patient profiles.
3. Therapist profiles and verification.
4. Workspaces and workspace membership.
5. Invitations.
6. Consent records and permissions.
7. Journal templates and questions.
8. Journal entries.
9. Exercises and assignments.
10. AI check-in sessions and responses.
11. AI-generated reports.
12. Appointments.
13. Notifications.

The final model definitions and relationships must be documented before the first production-oriented migration.

## 4.3 Authentication and Security Standards

Implement:

- User registration.
- Secure password hashing.
- Login and logout.
- JWT access tokens.
- Refresh-token management.
- Role-based access control.
- Route protection.
- Input validation.
- Authentication failure handling.
- Account and session management.

Initial roles:

- `PATIENT`
- `THERAPIST`
- `ADMIN`

A patient must only access their own authorized information.

A therapist must only access patients and workspaces they are authorized to manage.

An administrator must have explicitly defined permissions.

Do not assume that knowing a workspace ID or invitation link is sufficient authorization.

## 4.4 API Conventions

Use a versioned API prefix:

```text
/api/v1
```

Example endpoints:

```text
POST   /api/v1/auth/register
POST   /api/v1/auth/login
POST   /api/v1/auth/refresh
POST   /api/v1/auth/logout

GET    /api/v1/users/me

GET    /api/v1/patients/:id
PATCH  /api/v1/patients/:id

GET    /api/v1/therapists
GET    /api/v1/therapists/:id

POST   /api/v1/workspaces
GET    /api/v1/workspaces
GET    /api/v1/workspaces/:id
POST   /api/v1/workspaces/:id/invitations
POST   /api/v1/invitations/:token/accept

POST   /api/v1/journals
GET    /api/v1/journals
GET    /api/v1/journals/:id

POST   /api/v1/exercises
GET    /api/v1/exercises
POST   /api/v1/exercises/:id/assign

POST   /api/v1/check-ins
GET    /api/v1/check-ins/:id
POST   /api/v1/check-ins/:id/responses

GET    /api/v1/appointments
POST   /api/v1/appointments

GET    /api/v1/notifications
PATCH  /api/v1/notifications/:id/read

GET    /api/v1/health
```

These are proposed API contracts. Robel must document the final request bodies, response structures, status codes, authentication requirements, and authorization rules.

Coordinate endpoint contracts with Gelila and the respective frontend and AI developers before changing them.

---

# 5. Sprint-by-Sprint Implementation Plan

## Sprint 1 — Backend Foundation

**Objective:** Establish a functioning backend foundation and complete the database design.

### Tasks

**Task 1: Inspect the generated NestJS project**

- Understand `main.ts` and `app.module.ts`.
- Verify the existing NestJS modules and dependencies.
- Confirm the application starts successfully.
- Avoid replacing generated files unnecessarily.

**Task 2: Configure Prisma**

- Verify Prisma 6 and `@prisma/client` installation.
- Configure the PostgreSQL connection.
- Implement the Prisma Client generator.
- Create the Prisma service.
- Register the database module.
- Test the database connection.

**Task 3: Design the database**

- Prepare the ERD.
- Define user roles.
- Define patient and therapist relationships.
- Define workspace and invitation relationships.
- Define journal and exercise relationships.
- Define AI check-in and report relationships.
- Define appointments and notifications.
- Review the design with Gelila before finalizing it.

**Task 4: Implement shared backend infrastructure**

- Configure environment variables.
- Configure global validation.
- Configure API versioning.
- Configure CORS.
- Configure exception handling.
- Implement a health endpoint.

### Expected Deliverables

- Working NestJS backend.
- PostgreSQL connection through Docker.
- Prisma service and module.
- Database ERD.
- Initial Prisma schema.
- Initial database migration.
- Environment configuration.
- Health-check endpoint.
- Initial backend architecture documentation.

### Acceptance Criteria

- Backend starts without errors.
- PostgreSQL connection succeeds.
- Prisma schema validates.
- Initial migration runs successfully.
- Health endpoint returns a successful response.
- No secrets are committed to Git.

---

## Sprint 2 — Authentication, Profiles and Workspaces

**Objective:** Implement the foundation of the therapist-patient relationship.

### Task 1: Authentication

Implement:

- Patient registration.
- Therapist registration or account provisioning according to the agreed onboarding flow.
- Login.
- Password hashing.
- JWT access tokens.
- Refresh tokens.
- Logout.
- Authentication guards.
- Role-based access control.

### Task 2: User and Profile Management

Implement:

- User account retrieval.
- User profile updates.
- Patient profile creation and updates.
- Therapist profile creation and updates.
- Therapist verification status.
- Role-specific profile access.

### Task 3: Therapist Discovery

Implement:

- Therapist listing.
- Therapist profile retrieval.
- Specialty filtering.
- Search and pagination.
- Therapist verification visibility.

Do not expose private patient information during therapist discovery.

### Task 4: Workspace Management

Implement:

- Therapist creates a patient workspace.
- Therapist generates an invitation.
- Patient accepts an invitation.
- Patient joins the correct workspace.
- Workspace membership is recorded.
- Workspace access is restricted to authorized members.
- Therapist can view assigned patients.

Invitation links must use secure, unguessable tokens with expiration and single-use behavior.

### Expected Deliverables

- Functional authentication APIs.
- JWT authentication and authorization.
- Patient and therapist profile APIs.
- Therapist discovery APIs.
- Workspace creation and management.
- Invitation creation and acceptance.
- Updated Prisma schema and migrations.
- API documentation.
- Authentication and authorization tests.

### Acceptance Criteria

- Users can register and authenticate.
- Protected routes reject unauthenticated requests.
- Roles cannot access unauthorized endpoints.
- Patients cannot access another patient's workspace.
- Therapists cannot access workspaces they do not own or belong to.
- Invitation tokens cannot be reused after acceptance.

---

## Sprint 3 — Journals, Exercises and AI Integration

**Objective:** Implement the core therapy-support workflows and connect the backend to the AI service.

### Task 1: Journal Management

Implement:

- Therapist creates journal templates.
- Therapist configures journal questions.
- Therapist assigns templates to patients.
- Patient submits journal entries.
- Patient can view their authorized journal history.
- Therapist can view assigned patient entries according to consent and permissions.

Journal questions must be configurable rather than hardcoded.

### Task 2: Exercise Management

Implement:

- Therapist creates exercises.
- Therapist assigns exercises to patients.
- Patient views assigned exercises.
- Patient submits exercise completion.
- Therapist views exercise progress.

### Task 3: AI Check-in Records

Implement:

- Create a check-in session.
- Record session status.
- Store patient responses.
- Associate responses with the appropriate workspace and patient.
- Track consent and session metadata.
- Store AI-generated summaries.
- Allow authorized therapist access to reports.

The AI conversation itself is implemented by the AI team. Robel is responsible for the backend persistence and API integration.

### Task 4: AI Service Integration

Coordinate with Gelila on the FastAPI service contract.

Implement:

- Secure backend-to-AI-service communication.
- Request authentication.
- Input validation.
- Error handling.
- Request timeouts.
- Response validation.
- Storage of approved AI results.

The mobile application should not receive private AI-service credentials.

### Expected Deliverables

- Journal template APIs.
- Journal question APIs.
- Journal entry APIs.
- Exercise management APIs.
- Exercise assignment and progress APIs.
- AI check-in persistence APIs.
- AI report storage and retrieval.
- Backend-to-AI-service integration.
- Updated API documentation.
- Unit and integration tests.

### Acceptance Criteria

- Therapists can configure journal questions.
- Patients can submit journal entries.
- Patients can access their assigned exercises.
- Therapists can view authorized progress.
- AI check-in records are associated with the correct patient and workspace.
- Unauthorized users cannot retrieve private journal entries or AI reports.
- AI service failures do not crash the backend.

---

## Sprint 4 — Appointments, Notifications, Testing and Stabilization

**Objective:** Complete backend workflows and prepare the API for integrated testing.

### Task 1: Appointment Management

Implement:

- Appointment creation.
- Appointment listing.
- Appointment updates.
- Cancellation.
- Appointment status management.
- Therapist and patient authorization.

Coordinate scheduling and real-time session requirements with Tsion.

### Task 2: Notifications

Implement:

- Notification records.
- Notification listing.
- Read/unread status.
- Notification preferences where required.
- Integration points for the notification service.

Firebase Cloud Messaging delivery should be coordinated with the mobile developer and Gelila.

### Task 3: Security and Testing

Test:

- Authentication.
- Authorization.
- Invalid requests.
- Database failures.
- Workspace access restrictions.
- Journal privacy.
- Invitation expiration.
- AI-service communication.
- API error handling.

### Task 4: Documentation and Deployment Readiness

- Complete Swagger/OpenAPI documentation.
- Document environment variables.
- Document database migration procedures.
- Document API setup instructions.
- Verify Docker Compose compatibility.
- Resolve backend integration bugs.
- Prepare deployment configuration with Gelila.

### Expected Deliverables

- Appointment APIs.
- Notification APIs.
- Backend integration tests.
- Security test results.
- Updated API documentation.
- Database migration documentation.
- Backend deployment instructions.
- Stable backend release candidate.

### Acceptance Criteria

- Core backend APIs pass integration testing.
- Authorization rules are enforced.
- No critical data exposure vulnerabilities remain.
- API contracts are documented and shared.
- Backend can run using the agreed development environment.
- No unfinished critical backend feature remains without a documented issue.

---

# 6. Git and Collaboration Workflow

Robel must work through feature branches.

Do not push directly to `main`.

## Branch Naming

Examples:

```text
feature/backend-prisma-setup
feature/backend-authentication
feature/backend-user-profiles
feature/backend-workspaces
feature/backend-journals
feature/backend-exercises
feature/backend-ai-integration
feature/backend-appointments
feature/backend-notifications
```

## Development Workflow

1. Pull the latest `develop` branch.
2. Create a feature branch.
3. Implement one feature at a time.
4. Run tests and validation.
5. Review the changes.
6. Commit the work.
7. Push the feature branch.
8. Open a pull request into `develop`.
9. Request review.
10. Resolve feedback and merge after approval.

Example:

```powershell
git checkout develop
git pull origin develop

git checkout -b feature/backend-authentication
```

After implementation:

```powershell
npm run test
npm run build
```

Commit and push:

```powershell
git add .
git commit -m "feat(api): implement authentication"
git push -u origin feature/backend-authentication
```

Open a pull request into `develop`.

Do not commit:

- `.env`
- Passwords.
- JWT secrets.
- API keys.
- Patient information.
- Local database dumps.
- `node_modules/`
- Generated build output.

---

# 7. API Documentation Requirements

Every completed endpoint must be documented.

For each endpoint, provide:

- HTTP method.
- URL.
- Purpose.
- Authentication requirement.
- Required user role.
- Request body.
- Path and query parameters.
- Successful response.
- Error responses.
- Validation rules.
- Authorization restrictions.

Use Swagger/OpenAPI so frontend developers can test and understand the APIs.

The documentation must remain synchronized with actual implementation.

---

# 8. Required Deliverables Checklist

| Deliverable | Expected Location |
|---|---|
| Database ERD | `docs/database/` |
| Prisma schema | `services/api/prisma/schema.prisma` |
| Database migrations | `services/api/prisma/migrations/` |
| Prisma service | `services/api/src/database/prisma/` |
| Authentication module | `services/api/src/modules/auth/` |
| User module | `services/api/src/modules/users/` |
| Patient module | `services/api/src/modules/patients/` |
| Therapist module | `services/api/src/modules/therapists/` |
| Workspace module | `services/api/src/modules/workspaces/` |
| Journal module | `services/api/src/modules/journals/` |
| Exercise module | `services/api/src/modules/exercises/` |
| Check-in module | `services/api/src/modules/check-ins/` |
| Appointment module | `services/api/src/modules/appointments/` |
| Notification module | `services/api/src/modules/notifications/` |
| AI integration | `services/api/src/integrations/ai/` |
| API tests | `services/api/test/` and relevant module test files |
| API documentation | `docs/api/` |
| Development log | `docs/development-log/robel.md` |

---

# 9. Daily Development Documentation

Robel must update his development log every working day.

File:

`docs/development-log/robel.md`

Use this format:

## Date: YYYY-MM-DD

### 1. Tasks Completed
-

### 2. Files and Folders Created or Modified
-

### 3. Technologies and Tools Used
-

### 4. Database Changes
-

### 5. APIs Implemented
-

### 6. Tests Performed
-

### 7. Git Activity
- Branch:
- Commit:
- Pull request:

### 8. Problems Encountered
-

### 9. Dependencies or Blockers
-

### 10. Next Working Day
-

Database changes, API contract changes, and integration decisions must be documented clearly so other developers can follow them.

---

# 10. Coordination and Integration Rules

Robel must coordinate with the following members:

| Team Member | Collaboration |
|---|---|
| Gelila | Architecture, API contracts, AI integration, DevOps and overall backend coordination |
| Eyerus | Flutter authentication, profile, journal and workspace API integration |
| Nardos | Therapist dashboard, patient management, journal and exercise APIs |
| Efrata | AI voice interaction requirements and check-in data requirements |
| Tsion | Real-time sessions, appointment scheduling and notifications |
| Marta | UI/UX requirements, admin workflows and API testing |

### Important Coordination Rules

1. Agree on API request and response structures before frontend integration.
2. Communicate database schema changes that affect another module.
3. Do not rename or remove shared API fields without communicating the change.
4. Keep database migrations in version control.
5. Use synthetic test data, never real patient data.
6. Document integration blockers immediately.
7. Do not merge untested code into `develop`.

---

# 11. Definition of Done

A backend feature is considered complete only when:

- [ ] The implementation follows the agreed architecture.
- [ ] Required database changes are migrated.
- [ ] Request validation is implemented.
- [ ] Authentication and authorization are enforced.
- [ ] Error handling is implemented.
- [ ] Unit tests pass.
- [ ] Relevant integration tests pass.
- [ ] API documentation is updated.
- [ ] Changes are committed to a feature branch.
- [ ] Pull request is reviewed and approved.
- [ ] Daily development log is updated.
- [ ] Relevant team members are informed.

---

# 12. Final Expected Outcome

By the end of the four-week development cycle, Robel must deliver a working, documented, tested, and secure NestJS backend with PostgreSQL persistence.

The backend must support integration with:

- Efoy Flutter mobile application.
- Efoy React therapist dashboard.
- Efoy Python AI service.
- Real-time communication services.
- Notification services.

The backend must enforce strict authentication, authorization, patient privacy, and consent-based access to therapy information.

**Final responsibility:** Robel owns the backend API and database implementation, while coordinating with Gelila and the other developers to ensure that every service integrates through agreed and documented contracts.
