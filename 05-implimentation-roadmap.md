# 06 — Implementation Roadmap

## 1. Introduction

This document defines the implementation roadmap for **Efoy (እፎይ)**, a digital mental wellness and therapy platform.

The roadmap outlines the development phases, sprint objectives, major deliverables, and expected outcomes required to transform the proposed system architecture and functional requirements into a working application.

The project will follow an Agile development approach using Scrum, with development organized into four one-week sprints.

**Total Development Duration:** 28 Days  
**Number of Sprints:** 4  
**Sprint Duration:** 7 Days

## 2. Development Methodology

The team will follow the Scrum framework to organize development activities and track progress.

Each sprint will include:

1. Sprint Planning
2. Task Assignment
3. Development and Implementation
4. Daily Progress Updates
5. Testing and Integration
6. Sprint Review
7. Sprint Retrospective

### 2.1 Development Approach

The development process will follow an incremental approach.

Instead of building the entire platform at once, the team will implement individual modules, integrate them progressively, and validate their functionality throughout the development cycle.

The major development priorities are:

- Establishing the development environment and project infrastructure.
- Implementing the core backend and database.
- Developing the patient mobile application.
- Developing the therapist and administrator dashboards.
- Integrating the AI Wellness Companion, Zemede.
- Implementing real-time communication and notifications.
- Testing, integrating, and preparing the platform for deployment.

## 3. Project Timeline

| Sprint | Duration | Focus Area | Expected Outcome |
|---|---|---|---|
| Sprint 1 | Days 1–7 | Foundation and Project Setup | Development environment, architecture, repository, and initial UI designs |
| Sprint 2 | Days 8–14 | Core Platform Development | Authentication, database, workspaces, patient app, and therapist dashboard foundations |
| Sprint 3 | Days 15–21 | AI Development and System Integration | Zemede integration, journaling, exercises, notifications, and communication |
| Sprint 4 | Days 22–28 | Testing, Optimization, and Deployment | Integrated MVP, bug fixes, testing, and deployment |

## 4. Sprint 1 — Foundation and Project Setup

**Duration:** Days 1–7

### Objective

Establish the technical foundation, define the development environment, organize the team, and prepare the initial application structure.

### Key Activities

#### 4.1 Project Management and Documentation

- Finalize project requirements.
- Define system architecture.
- Organize the GitHub repository.
- Prepare project documentation.
- Configure Jira and create the initial sprint backlog.
- Assign responsibilities to team members.

#### 4.2 Backend Foundation

- Initialize the NestJS backend project.
- Configure TypeScript and project dependencies.
- Set up Prisma ORM.
- Configure PostgreSQL.
- Establish the initial backend module structure.

#### 4.3 Frontend Foundation

- Initialize the Flutter patient application.
- Configure Riverpod and GoRouter.
- Initialize the React therapist dashboard.
- Configure TypeScript and Tailwind CSS.
- Establish initial frontend project structures.

#### 4.4 AI Service Foundation

- Initialize the Python AI service.
- Configure FastAPI.
- Set up the LangGraph development environment.
- Configure Gemini API integration.
- Define the initial AI service structure.

#### 4.5 UI/UX Design

- Design patient application screens.
- Design therapist dashboard screens.
- Define the platform's design system.
- Prepare initial navigation and user flows.

### Expected Deliverables

- Organized GitHub repository.
- Initial project documentation.
- Configured development environments.
- Initial backend and frontend project structures.
- Initial AI service structure.
- UI/UX design prototypes.
- Configured Jira project and sprint backlog.

## 5. Sprint 2 — Core Platform Development

**Duration:** Days 8–14

### Objective

Develop the foundational application features, including authentication, user management, database integration, patient workspaces, and the initial user interfaces.

### Key Activities

#### 5.1 Backend Development

- Implement patient and therapist registration.
- Implement login and authentication.
- Implement role-based authorization.
- Develop user and profile management modules.
- Implement therapist profile management.
- Implement patient workspace creation.
- Implement secure workspace invitation functionality.
- Establish initial REST API endpoints.

#### 5.2 Database Development

- Define the initial database schema.
- Create Prisma models.
- Establish entity relationships.
- Implement database migrations.
- Connect the backend to PostgreSQL.

#### 5.3 Patient Mobile Application

- Implement registration and login screens.
- Implement patient profile screens.
- Develop therapist discovery interfaces.
- Implement therapist profile viewing.
- Develop the initial patient dashboard.
- Implement workspace invitation access.

#### 5.4 Therapist Dashboard

- Implement therapist authentication.
- Develop the therapist dashboard layout.
- Implement patient management interfaces.
- Develop workspace creation interfaces.
- Implement the initial therapist profile management interface.

### Expected Deliverables

- Functional authentication system.
- Initial PostgreSQL database schema.
- Backend REST API foundation.
- Patient mobile application foundation.
- Therapist dashboard foundation.
- Patient workspace creation and invitation functionality.

## 6. Sprint 3 — AI Development and System Integration

**Duration:** Days 15–21

### Objective

Implement the main therapy-related features and integrate the AI Wellness Companion, Zemede, into the platform.

### Key Activities

#### 6.1 Journal and Exercise Management

- Implement therapist-configured journal questions.
- Implement patient journal submission.
- Implement journal history.
- Develop exercise creation and assignment.
- Implement exercise completion tracking.
- Develop therapist journal review interfaces with appropriate access controls.

#### 6.2 AI Wellness Companion — Zemede

- Implement the FastAPI AI endpoints.
- Develop the initial LangGraph conversation workflow.
- Integrate Gemini.
- Implement speech-to-text integration.
- Implement text-to-speech integration.
- Develop structured wellness check-in conversations.
- Implement therapist-configured check-in questions.
- Implement contextual follow-up questions.
- Implement structured journal generation.
- Implement AI wellness summary generation.

#### 6.3 AI Integration

- Connect the NestJS backend to the FastAPI service.
- Implement authenticated service-to-service communication.
- Integrate AI check-in data with the application database.
- Implement patient consent and session initiation checks.
- Make authorized wellness summaries available to therapists.

#### 6.4 Communication and Notifications

- Implement initial real-time text messaging.
- Integrate LiveKit for audio and video sessions.
- Configure Firebase Cloud Messaging.
- Implement appointment notification workflows.
- Implement scheduled AI check-in notifications.
- Configure background processing using Redis and BullMQ.

### Expected Deliverables

- Functional patient journaling module.
- Therapist exercise management module.
- Initial working Zemede voice conversation workflow.
- AI-generated journal entries and wellness summaries.
- Backend-to-AI service integration.
- Initial real-time communication functionality.
- Notification and background job foundation.

## 7. Sprint 4 — Testing, Optimization, and Deployment

**Duration:** Days 22–28

### Objective

Integrate the developed modules, validate system functionality, resolve major issues, and prepare the MVP for deployment.

### Key Activities

#### 7.1 System Integration

- Integrate the patient application with the backend.
- Integrate the therapist dashboard with the backend.
- Validate database operations.
- Complete AI service integration.
- Verify communication and notification workflows.
- Validate role-based access control.

#### 7.2 Testing

- Perform backend unit testing.
- Perform API integration testing.
- Test patient registration and authentication.
- Test therapist workspace creation and invitations.
- Test journal submission and review permissions.
- Test exercise assignment and completion.
- Test Zemede voice conversations.
- Test AI journal and summary generation.
- Test appointment and notification workflows.
- Perform frontend functionality testing.

#### 7.3 Security and Privacy Validation

- Validate authentication and authorization.
- Test patient workspace isolation.
- Validate invitation link access restrictions.
- Verify patient consent requirements.
- Check for accidental exposure of sensitive information.
- Verify that AI voice sessions do not start without patient acceptance.

#### 7.4 Optimization and Bug Fixing

- Resolve critical bugs.
- Improve application responsiveness.
- Optimize database queries where necessary.
- Improve error handling.
- Review API performance.
- Improve user experience based on testing feedback.

#### 7.5 Deployment

- Configure Dockerfiles for application services.
- Configure Docker Compose.
- Set up Nginx.
- Configure environment variables and production secrets.
- Prepare PostgreSQL and Redis services.
- Configure HTTPS.
- Set up the initial deployment environment.
- Deploy the MVP.
- Perform post-deployment validation.

### Expected Deliverables

- Integrated Efoy MVP.
- Tested patient mobile application.
- Tested therapist dashboard.
- Working AI Wellness Companion prototype.
- Integrated backend and database.
- Validated access control and privacy workflows.
- Docker-based deployment configuration.
- Initial deployed application.
- Final project documentation.

## 8. Team Responsibilities Across the Roadmap

The following table summarizes the primary ownership areas of each team member.

| Team Member | Primary Responsibility |
|---|---|
| Gelila | Project management, technical leadership, DevOps, AI architecture, and system integration |
| Robel | Backend development and database management |
| Eyerus | Flutter patient mobile application |
| Nardos | React therapist dashboard and journal/exercise interfaces |
| Efrata | AI voice interaction, speech-to-text, and text-to-speech |
| Tsion | Real-time communication, scheduling, and notifications |
| Marta | UI/UX design, administrator interfaces, and quality assurance |

Team members will collaborate where features require integration between different modules.

## 9. Development and Integration Strategy

To reduce integration problems, the team will follow a shared development workflow.

### 9.1 GitHub Workflow

- Maintain a shared GitHub repository.
- Use feature branches for individual development tasks.
- Create pull requests before merging significant changes.
- Review code before merging into the main branch.
- Keep the main branch in a stable state.
- Document important API and integration changes.

### 9.2 API Coordination

The backend and frontend teams will agree on API contracts before integrating dependent features.

API documentation should specify:

- Endpoint paths.
- HTTP methods.
- Request parameters.
- Request body structure.
- Response structure.
- Authentication requirements.
- Error responses.

### 9.3 Integration Strategy

Integration will happen progressively throughout the sprints rather than being postponed until the final week.

Each module should be tested independently before integration with other services.

## 10. MVP Scope and Delivery Priorities

The primary goal is to deliver a functional MVP within the 28-day development period.

### Must-Have MVP Features

- Patient and therapist authentication.
- Therapist discovery and profiles.
- Therapist workspace creation.
- Secure patient workspace invitations.
- Therapist-configured journal questions.
- Patient journal submission.
- Therapist exercise assignment.
- AI voice check-in prototype.
- Structured AI journal generation.
- AI wellness summaries.
- Basic appointment management.
- Basic communication functionality.
- Essential notifications.
- Role-based access control.

### Features That May Be Deferred

Depending on development progress and technical constraints, the following may be deferred to a later release:

- Advanced therapist analytics.
- Complex AI personalization.
- Advanced reporting dashboards.
- Large-scale infrastructure optimization.
- Advanced recommendation systems.
- Extensive administrative analytics.

Any deferred feature must be documented and added to the post-MVP backlog.

## 11. Project Completion Criteria

The MVP will be considered ready for initial delivery when:

1. Patients and therapists can register and authenticate.
2. Therapists can create patient workspaces.
3. Patients can access their authorized workspaces.
4. Therapists can configure journal questions and assign exercises.
5. Patients can submit journal entries and complete exercises.
6. Zemede can conduct a structured voice check-in after patient acceptance.
7. The AI service can generate structured journal entries and wellness summaries.
8. Authorized therapists can review permitted patient information.
9. Core communication and notification features function as expected.
10. Critical security and privacy requirements have been validated.
11. The application can be deployed in the configured environment.

## 12. Conclusion

This implementation roadmap provides a structured development plan for delivering the Efoy MVP within four sprints.

The incremental development approach allows the team to establish the technical foundation, implement the core platform, integrate AI capabilities, and validate the complete system before deployment.

The roadmap will be reviewed and adjusted as development progresses, based on technical challenges, sprint outcomes, and available resources.