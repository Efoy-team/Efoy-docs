
# EFOY — Nardos's React Web Application Development Guide

**Developer:** Nardos  
**Role:** Frontend Developer — React Web Application  
**Project:** Efoy (እፎይ)  
**Development period:** 4 weeks (28 days)  
**Application location:** `apps/web/`  
**Primary integration:** Robel's NestJS backend  
**Project branch:** `develop`

---

# 1. Project Overview

Efoy is a digital mental wellness and therapy platform that connects patients with therapists and provides structured mental wellness support through journal activities, exercises, appointments, and Zemede, the AI Wellness Companion.

The React web application is the main platform through which patients, therapists, and administrators interact with Efoy.

Nardos is responsible for developing this web application.

The web application must provide a secure, responsive, accessible, and consistent experience for all three user roles.

## 1.1 Core Architecture

Efoy has the following main components:

| Component | Technology | Responsible Developer |
|---|---|---|
| Web application | React + TypeScript | Nardos |
| Mobile voice companion interface | Flutter | Eyerus |
| Backend API | NestJS | Robel |
| Database | PostgreSQL + Prisma | Robel |
| AI agent orchestration | Python + FastAPI + LangGraph + Gemini | Gelila |
| Voice interaction | Speech-to-Text and Text-to-Speech | Efrata |
| Real-time communication | LiveKit + Socket.IO | Tsion |
| UI/UX and quality assurance | Design and testing | Marta |

## 1.2 Important Architectural Rule

All normal patient and therapist interactions happen through the React web application.

Flutter is not a second full patient application.

Flutter provides the mobile interface for Zemede's voice interaction. It does not independently implement patient onboarding, workspace management, journal management, exercise management, or therapist dashboards.

The React application must communicate with the NestJS backend through authorized APIs.

It must never:

- Connect directly to PostgreSQL.
- Access the database using Prisma.
- Store Gemini API keys.
- Directly access LangGraph internal services from the browser.
- Bypass backend authorization.
- Maintain separate patient accounts from the backend.
- Invent or independently implement backend business logic.

The backend is the source of truth for authentication, permissions, patient information, workspaces, journals, exercises, appointments, and reports.

---

# 2. Nardos's Main Responsibilities

Nardos is responsible for the implementation of the complete React web application.

Her responsibilities are divided into the following modules.

## 2.1 Authentication

Implement:

- Login page.
- Patient registration.
- Therapist login and access.
- Logout.
- Authentication state management.
- Session persistence.
- Protected routes.
- Role-based navigation.
- Unauthorized and forbidden access pages.
- Form validation.
- Authentication error handling.

The backend determines whether a user is authenticated and which permissions they have.

The frontend must not rely on hiding a button or route as its only security mechanism.

## 2.2 Patient Interface

Patients should be able to:

- Register and sign in.
- Access their assigned workspace.
- View their therapist and relevant workspace information.
- View journal questions configured by their therapist.
- Complete journal activities.
- View previous journal entries.
- View assigned exercises.
- Access exercise instructions.
- Track exercise completion where supported.
- View appointment information.
- Access notifications.
- View reports or feedback explicitly shared with them.

Patient data must only be accessible to the authenticated patient and authorized users.

## 2.3 Therapist Interface

Therapists should be able to:

- Sign in.
- Access their therapist dashboard.
- View their authorized patient list.
- View individual patient workspaces.
- Create and manage patient workspaces.
- Configure journal questions.
- Assign exercises to patients.
- Set exercise schedules or deadlines where supported.
- Review patient journal entries.
- Review AI-generated reports.
- View patient progress information.
- Manage appointment information.
- Send or manage reminders where supported.

The therapist must only access patients assigned to them or otherwise authorized by the backend.

## 2.4 Administrator Interface

The administrator interface should provide:

- Administrative dashboard.
- User management.
- User account status management.
- Platform oversight.
- Basic platform activity information.
- Administrative access controls.

Administrative features must follow the permissions defined by Robel's backend.

Do not implement unnecessary administrative functionality outside the agreed MVP scope.

## 2.5 Shared Application Features

The following features are shared across user roles:

- Workspaces.
- Journals.
- Exercises.
- Appointments.
- Reports.
- Notifications.
- User profile information.

Implement shared features as reusable modules rather than duplicating the same business logic inside patient and therapist folders.

---

# 3. Technology Stack

Use the following stack for the frontend.

| Technology | Responsibility |
|---|---|
| React 19 | Component-based user interface |
| TypeScript | Type safety |
| Vite | Development server and production build |
| Tailwind CSS 4 | Styling |
| React Router 7 | Routing and navigation |
| Axios | HTTP requests |
| TanStack Query | Server-state management and caching |
| Zustand | Lightweight client-side state |
| React Hook Form | Form management |
| Zod | Runtime form validation |
| Lucide React | Icons |
| ESLint | Code quality |
| Prettier | Code formatting |

## 3.1 Development Tools

Install and use:

- Node.js.
- npm.
- Visual Studio Code.
- Git.
- GitHub.
- Browser developer tools.
- Postman or Bruno for API testing.

Use the existing project dependencies where possible. Do not unnecessarily replace the installed stack.

## 3.2 Current Project Environment

The React project is already initialized.

Location:

`Efoy/apps/web`

Current versions include:

- Node.js 24.18.0
- npm 11.16.0
- React 19
- TypeScript 6
- Vite 8
- Tailwind CSS 4
- ESLint 10

The following packages are already installed:

- React Router.
- Axios.
- TanStack Query.
- Zustand.
- React Hook Form.
- Zod.
- Lucide React.
- ESLint.
- Prettier.
- Tailwind CSS.

Do not recreate the Vite project or delete the existing project configuration.

---

# 4. Required Project Structure

The initial folder scaffolding has already been created under `apps/web/src`.

Your responsibility is to develop the actual files inside these folders.

Use the following target architecture:

```text
apps/web/
├── public/
├── src/
│   ├── app/
│   │   ├── providers/
│   │   │   ├── AppProviders.tsx
│   │   │   ├── QueryProvider.tsx
│   │   │   └── AuthProvider.tsx
│   │   └── router/
│   │       ├── index.tsx
│   │       ├── ProtectedRoute.tsx
│   │       └── RoleBasedRoute.tsx
│   │
│   ├── assets/
│   │   ├── images/
│   │   └── icons/
│   │
│   ├── components/
│   │   ├── ui/
│   │   │   ├── Button.tsx
│   │   │   ├── Input.tsx
│   │   │   ├── Modal.tsx
│   │   │   ├── Card.tsx
│   │   │   ├── Badge.tsx
│   │   │   ├── Spinner.tsx
│   │   │   └── EmptyState.tsx
│   │   └── layout/
│   │       ├── AppLayout.tsx
│   │       ├── Sidebar.tsx
│   │       ├── Header.tsx
│   │       └── PageContainer.tsx
│   │
│   ├── config/
│   │   ├── env.ts
│   │   └── navigation.ts
│   │
│   ├── features/
│   │   ├── auth/
│   │   │   ├── api/
│   │   │   ├── components/
│   │   │   ├── hooks/
│   │   │   ├── pages/
│   │   │   ├── schemas/
│   │   │   └── types/
│   │   │
│   │   ├── patient/
│   │   │   ├── pages/
│   │   │   ├── components/
│   │   │   ├── api/
│   │   │   ├── hooks/
│   │   │   └── types/
│   │   │
│   │   ├── therapist/
│   │   │   ├── pages/
│   │   │   ├── components/
│   │   │   ├── api/
│   │   │   ├── hooks/
│   │   │   └── types/
│   │   │
│   │   ├── admin/
│   │   │   ├── pages/
│   │   │   ├── components/
│   │   │   ├── api/
│   │   │   ├── hooks/
│   │   │   └── types/
│   │   │
│   │   ├── workspaces/
│   │   │   ├── api/
│   │   │   ├── components/
│   │   │   ├── hooks/
│   │   │   ├── pages/
│   │   │   └── types/
│   │   │
│   │   ├── journal/
│   │   │   ├── api/
│   │   │   ├── components/
│   │   │   ├── hooks/
│   │   │   └── types/
│   │   │
│   │   ├── exercises/
│   │   ├── appointments/
│   │   ├── reports/
│   │   └── notifications/
│   │
│   ├── hooks/
│   ├── lib/
│   │   ├── api/
│   │   │   ├── axios.ts
│   │   │   ├── interceptors.ts
│   │   │   └── api-error.ts
│   │   └── utils/
│   │
│   ├── styles/
│   │   └── globals.css
│   │
│   ├── types/
│   │   ├── api.ts
│   │   ├── auth.ts
│   │   └── common.ts
│   │
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css
│
├── .env.example
├── .prettierrc.json
├── .prettierignore
├── eslint.config.js
├── package.json
└── vite.config.ts
```

This is the target structure, not a requirement to create every file immediately.

Create files as the relevant features are implemented.

For shared features, keep their API communication, hooks, components, and types inside the respective feature folder.

Avoid creating duplicate implementations of journal, workspace, or exercise functionality for different roles.

---

# 5. Application Design System

Before implementing the individual screens, establish a consistent design system.

Coordinate with Marta for the UI/UX decisions and approved designs.

The design must feel:

- Calm.
- Professional.
- Trustworthy.
- Accessible.
- Comfortable for mental wellness interactions.
- Consistent across desktop, tablet, and mobile browsers.

## 5.1 Suggested Design Direction

Use a restrained visual style with:

- Deep teal as a primary brand color.
- Soft off-white backgrounds.
- White or subtle neutral cards.
- Dark slate text.
- Light teal surfaces for secondary sections.
- A restrained warm accent for important actions.

The final color values, typography, logo, and visual assets must be agreed with Marta.

Do not independently introduce a completely different design language.

## 5.2 Reusable UI Components

Create reusable components for:

- Buttons.
- Inputs.
- Text areas.
- Select fields.
- Cards.
- Modals.
- Dialogs.
- Dropdowns.
- Badges.
- Navigation menus.
- Sidebars.
- Headers.
- Loading indicators.
- Empty states.
- Error states.
- Confirmation dialogs.

Use reusable components to maintain consistency and reduce duplicated code.

## 5.3 Responsive Design

The application must work on:

- Desktop.
- Laptop.
- Tablet.
- Mobile browser.

The layout should adapt without horizontal overflow.

Important interfaces such as journal entry forms and therapist patient lists must remain usable on smaller screens.

## 5.4 Accessibility

Implement:

- Semantic HTML.
- Keyboard-accessible navigation.
- Visible focus states.
- Accessible labels.
- Appropriate color contrast.
- Descriptive error messages.
- Screen-reader-friendly form controls.
- Clear confirmation and loading states.

Avoid relying on color alone to communicate important information.

---

# 6. Application Architecture and State Management

## 6.1 Application Entry Point

`src/main.tsx`

Responsibilities:

- Mount the React application.
- Import global styles.
- Render the root application.
- Use React StrictMode.

Do not put feature-specific business logic in `main.tsx`.

## 6.2 Global Providers

`src/app/providers/`

Configure:

- TanStack Query provider.
- Authentication provider or equivalent centralized auth state.
- Any global UI providers that are actually needed.

Create a single `AppProviders.tsx` to organize the provider tree.

## 6.3 Routing

Use React Router.

Create routes for:

### Public Routes

- `/`
- `/login`
- `/register`
- `/forgot-password`

### Patient Routes

- `/patient/dashboard`
- `/patient/workspace`
- `/patient/journal`
- `/patient/exercises`
- `/patient/appointments`
- `/patient/reports`
- `/patient/settings`

### Therapist Routes

- `/therapist/dashboard`
- `/therapist/patients`
- `/therapist/patients/:patientId`
- `/therapist/workspaces`
- `/therapist/journals`
- `/therapist/exercises`
- `/therapist/reports`
- `/therapist/appointments`

### Administrator Routes

- `/admin/dashboard`
- `/admin/users`
- `/admin/settings`

These are proposed frontend route paths. They are not backend API endpoint definitions.

Routes can be adjusted to match the final product design.

## 6.4 Protected Routes

Implement:

- Authentication checks.
- Role-based frontend navigation.
- Loading states while authentication is being restored.
- Redirects for unauthenticated users.
- Unauthorized pages for users without the required role.

The backend must independently enforce all authorization rules.

A user must never gain access to another patient's records by manually changing a URL or request parameter.

## 6.5 State Management

Use the appropriate state-management tool for each type of data.

| State | Recommended Tool |
|---|---|
| Backend data | TanStack Query |
| Authentication/session UI state | Zustand or agreed auth provider |
| Modal visibility | Local React state |
| Form state | React Hook Form |
| Form validation | Zod |
| Temporary UI preferences | Zustand or local state |

Do not use Zustand as a replacement for TanStack Query.

Server data should be fetched, cached, invalidated, and synchronized through TanStack Query.

---

# 7. Backend API Integration

Robel is responsible for the NestJS backend.

Nardos must coordinate with Robel before implementing backend-dependent features.

## 7.1 Axios Client

Create a shared Axios instance.

Recommended location:

`src/lib/api/axios.ts`

Responsibilities:

- Base URL configuration.
- Request timeout.
- Common headers.
- Authentication handling.
- Consistent response handling.
- Error handling.

The API base URL must come from environment configuration.

Example `.env.example`:

```env
VITE_API_BASE_URL=http://localhost:3000/api
```

The actual URL and API prefix must be confirmed with Robel.

Never place passwords, database credentials, private keys, or Gemini API keys in frontend environment variables.

Remember that Vite variables prefixed with `VITE_` are exposed to browser code.

## 7.2 API Feature Organization

Keep API functions close to their features.

Examples:

```text
features/
├── auth/api/auth.api.ts
├── workspaces/api/workspace.api.ts
├── journal/api/journal.api.ts
├── exercises/api/exercise.api.ts
├── reports/api/report.api.ts
└── appointments/api/appointment.api.ts
```

Use typed request and response structures.

Do not place every API call in one large file.

## 7.3 API Contract Coordination

Before implementing each feature, obtain the following from Robel:

1. Endpoint URL.
2. HTTP method.
3. Authentication requirements.
4. Required request fields.
5. Response structure.
6. Error response structure.
7. Required permissions.
8. Pagination behavior, if applicable.
9. Example successful request and response.

Use the actual backend API contract.

Do not invent endpoint names, payload fields, or response structures.

If the backend endpoint is not ready, use clearly labeled mock data behind a repository or service abstraction.

Mock data must never be presented as real backend integration.

## 7.4 Error Handling

Handle:

- Network errors.
- Unauthorized responses.
- Forbidden responses.
- Validation errors.
- Not-found responses.
- Server errors.
- Expired sessions.
- Empty responses.

Provide understandable messages to users.

Do not expose internal server stack traces or sensitive backend information.

## 7.5 TanStack Query

Use TanStack Query for server data.

Implement:

- Loading states.
- Error states.
- Empty states.
- Cache invalidation after mutations.
- Query keys.
- Refetching when appropriate.
- Pagination where required.

For example, after a therapist assigns an exercise, the affected patient exercise query should be refreshed or invalidated.

---

# 8. Authentication and Security

Authentication must be implemented in coordination with Robel.

## 8.1 Authentication Workflow

Expected flow:

1. User opens the web application.
2. User registers or logs in.
3. Credentials are sent to the NestJS backend over HTTPS in deployed environments.
4. Backend validates the credentials.
5. Backend returns the agreed authentication response.
6. Frontend establishes the session according to the agreed token or cookie strategy.
7. User is directed to the appropriate interface based on the authenticated role.

The exact session mechanism must be agreed with Robel.

If the backend uses secure, HTTP-only cookies, configure Axios with the appropriate credential behavior and coordinate CSRF protection.

If the backend uses bearer tokens, follow the agreed token lifecycle and secure storage strategy.

Do not independently choose a token-storage approach that conflicts with Robel's implementation.

## 8.2 Security Requirements

- Never hardcode credentials.
- Never commit `.env` files containing secrets.
- Never expose private API keys in frontend code.
- Never store sensitive patient information in unnecessary browser storage.
- Do not log patient journal entries or sensitive reports to the console.
- Do not trust role information supplied by an unverified client.
- Do not bypass backend authorization.
- Use HTTPS in production.
- Avoid exposing sensitive data in URL parameters.
- Clear appropriate client-side cached data when a user logs out or changes accounts.

Mental wellness records are sensitive. Minimize the amount of patient information retained in the browser.

---

# 9. Feature Implementation Requirements

## 9.1 Authentication Feature

Expected pages:

- Login.
- Patient registration.
- Forgot password.
- Authentication error states.

Expected components:

- Login form.
- Registration form.
- Password input.
- Form validation messages.
- Loading and submission states.

Acceptance criteria:

- Users can submit valid forms.
- Invalid fields display useful validation messages.
- Authentication errors are handled correctly.
- Users are redirected according to their authorized role.
- Protected pages are inaccessible without an authenticated session.

## 9.2 Patient Dashboard

The dashboard should provide a clear overview of:

- Assigned therapist.
- Current workspace.
- Assigned exercises.
- Upcoming appointments.
- Journal activity.
- Relevant notifications.
- Reports or feedback available to the patient.

The dashboard must not expose information belonging to other patients.

## 9.3 Workspace Feature

The workspace is the central area connecting a patient with their therapist.

The therapist should be able to create a workspace using the backend-supported workflow and associate it with the correct patient.

The patient should be able to access the workspace assigned to them.

Workspace information may include:

- Workspace information.
- Therapist information.
- Journal configuration.
- Assigned exercises.
- Relevant progress information.

The frontend must use the backend's workspace and membership permissions.

## 9.4 Journal Feature

The journal feature is a major part of Efoy.

The therapist should be able to:

- Configure journal questions.
- Manage the questions associated with a patient or workspace.
- Review patient journal entries.
- View available journal history.

The patient should be able to:

- View assigned journal questions.
- Complete journal activities.
- Submit responses.
- Review their own journal history.

Journal questions may include structured questions about:

- Mood.
- Sleep.
- Daily activities.
- Feelings.
- Food and routine.
- Other therapist-configured topics.

The final questions and schedules must be determined by the therapist or the agreed product requirements.

Important: Zemede also interacts with journal information through authorized backend services. The React application must not independently implement a second AI journaling engine.

## 9.5 Exercise Feature

The therapist should be able to:

- View available exercises.
- Assign exercises.
- Configure instructions and schedules where supported.
- Review completion information.

The patient should be able to:

- View assigned exercises.
- Read instructions.
- Record completion where supported.
- Review their exercise history.

Do not invent an exercise completion workflow that the backend does not support.

## 9.6 Appointment Feature

Implement the agreed appointment workflow.

Expected capabilities may include:

- Viewing appointments.
- Appointment details.
- Scheduling information.
- Appointment status.
- Relevant reminders.

Real-time audio/video session implementation is coordinated with Tsion and the backend team.

Do not build an independent video-calling system inside the React application.

## 9.7 Reports Feature

The therapist should be able to view reports generated by Zemede and made available through the backend.

Report interfaces should support:

- Report list.
- Individual report details.
- Patient association.
- Report date.
- Relevant journal or progress summaries.
- Review status where supported.

Reports must be clearly distinguished from therapist-authored notes.

Patients should only see reports or feedback explicitly authorized for their access.

The frontend must not independently make clinical conclusions from raw journal data.

## 9.8 Notifications

Implement the notification interface using backend-supported notification data.

Examples:

- New assigned exercise.
- Upcoming appointment.
- New report available.
- Workspace update.
- Reminder.

Notification delivery and scheduling must be coordinated with Tsion and Robel.

---

# 10. Coordination With Other Developers

Nardos's work depends on other parts of the Efoy system.

She must communicate with the relevant developers rather than making assumptions about their implementations.

| Developer | What Nardos Needs |
|---|---|
| Robel | Authentication APIs, API contracts, workspace APIs, journal APIs, exercise APIs, report APIs, appointment APIs |
| Gelila | Zemede architecture, AI report workflow, authorized backend-to-agent integration requirements |
| Eyerus | Mobile companion behavior and shared authentication/session expectations |
| Efrata | Voice interaction requirements and the relationship between voice sessions and journal data |
| Tsion | Real-time communication, appointment integration, notification and scheduling behavior |
| Marta | UI/UX designs, visual assets, user flows, usability feedback |

## 10.1 Coordination With Robel

This is the most important frontend integration relationship.

Before building a feature, Nardos must confirm:

- Whether the backend module exists.
- Whether the API endpoint is implemented.
- What the request payload looks like.
- What response structure is returned.
- What authentication is required.
- Which roles have access.

Maintain an API integration checklist.

Example:

| Feature | Backend Owner | Contract Confirmed | Integration Tested |
|---|---|---|---|
| Authentication | Robel | Pending | Pending |
| Workspaces | Robel | Pending | Pending |
| Journal | Robel | Pending | Pending |
| Exercises | Robel | Pending | Pending |
| Appointments | Robel / Tsion | Pending | Pending |
| Reports | Robel / Gelila | Pending | Pending |
| Notifications | Robel / Tsion | Pending | Pending |

Update the table as implementation progresses.

## 10.2 Coordination With Marta

Marta should provide:

- Approved design references.
- Page layouts.
- Color palette.
- Typography.
- Component appearance.
- Responsive design expectations.
- Feedback on implemented interfaces.

Nardos should not wait until the end of the project to request design review.

Share early screenshots and working pages with Marta.

---

# 11. Four-Week Implementation Plan

The project has four seven-day development sprints.

## Week 1 — Frontend Foundation

**Objective:** Establish a functioning and maintainable React application architecture.

Tasks:

1. Verify the existing Vite and React configuration.
2. Verify Tailwind CSS integration.
3. Configure the Efoy design system.
4. Configure global styles.
5. Create reusable UI components.
6. Configure React Router.
7. Configure global providers.
8. Create shared layouts.
9. Implement the initial login and registration interfaces.
10. Establish API client structure.
11. Coordinate initial API contracts with Robel.

Deliverables:

- Working React application.
- Design system.
- Reusable UI components.
- Routing structure.
- Shared layouts.
- API client foundation.
- Authentication interface.
- Week 1 development report.

## Week 2 — Authentication and Core Patient/Therapist Workflows

**Objective:** Implement authenticated user experiences and the main workspace interactions.

Tasks:

1. Integrate authentication with the backend.
2. Implement session handling.
3. Implement protected routes.
4. Implement role-based routing.
5. Implement patient dashboard.
6. Implement therapist dashboard.
7. Implement workspace interfaces.
8. Integrate workspace APIs.
9. Begin patient and therapist profile interfaces.
10. Test access restrictions.

Deliverables:

- Working authentication integration.
- Patient dashboard.
- Therapist dashboard.
- Workspace interfaces.
- Protected routing.
- API integration report.
- Week 2 development report.

## Week 3 — Journal, Exercises, Reports, and Appointments

**Objective:** Complete the core Efoy functionality.

Tasks:

1. Implement journal interfaces.
2. Implement therapist journal question configuration.
3. Implement patient journal submission.
4. Implement journal history.
5. Implement exercise assignment interfaces.
6. Implement patient exercise interfaces.
7. Integrate report viewing.
8. Implement appointment interfaces.
9. Implement notification interfaces.
10. Coordinate Zemede report integration with Gelila and Robel.

Deliverables:

- Journal module.
- Exercise module.
- Report module.
- Appointment module.
- Notification interface.
- Backend integration for available modules.
- Week 3 development report.

## Week 4 — Administration, Integration, Testing, and Finalization

**Objective:** Complete the MVP and ensure the web application works with the rest of Efoy.

Tasks:

1. Implement administrator interfaces.
2. Complete unfinished patient workflows.
3. Complete unfinished therapist workflows.
4. Test role-based permissions.
5. Test all integrated API features.
6. Test responsive layouts.
7. Fix frontend defects.
8. Improve loading and error states.
9. Test the full patient-to-therapist workflow.
10. Test Zemede report visibility.
11. Prepare final documentation.
12. Participate in the integrated Efoy demonstration.

Deliverables:

- Administrator interface.
- Completed MVP web application.
- Integration test results.
- Responsive interface.
- Final frontend documentation.
- Week 4 development report.
- Final demonstration.

**Scope rule:** Prioritize working end-to-end MVP workflows over implementing many incomplete screens. If a backend dependency is delayed, document it and coordinate a mock-data fallback rather than silently claiming integration is complete.

---

# 12. Git and GitHub Workflow

The project uses a shared Git repository.

Nardos must not commit directly to `main` or `develop`.

## 12.1 Start From the Project Root

```powershell
cd C:\Users\hp\Downloads\Efoy
```

Check the branch:

```powershell
git branch
git status
```

## 12.2 Create a Feature Branch

Use the naming convention:

```text
feature/nardos-authentication
feature/nardos-design-system
feature/nardos-patient-dashboard
feature/nardos-therapist-dashboard
feature/nardos-journal
feature/nardos-workspaces
feature/nardos-reports
```

Example:

```powershell
git checkout develop
git pull origin develop
git checkout -b feature/nardos-authentication
```

Create a separate feature branch for each substantial feature.

## 12.3 Commit Changes

Before committing:

```powershell
cd apps/web
npm run lint
npm run build
npm run format:check
```

If formatting fails, run:

```powershell
npm run format
```

Return to the repository root:

```powershell
cd ../..
```

Stage only relevant changes:

```powershell
git add apps/web
```

Commit:

```powershell
git commit -m "feat(web): implement authentication interface"
```

Push:

```powershell
git push -u origin feature/nardos-authentication
```

Create a Pull Request targeting `develop`.

## 12.4 Commit Message Convention

Use conventional commit messages:

```text
feat(web): implement patient dashboard
feat(web): integrate authentication API
feat(web): add therapist workspace management
fix(web): correct protected route behavior
style(web): improve responsive dashboard layout
refactor(web): organize journal feature
test(web): add authentication tests
docs(web): document API integration
```

Do not push unfinished work directly into the shared development branch.

---

# 13. Testing Requirements

Testing is part of implementation, not an activity reserved for the last week.

## 13.1 Required Testing Areas

### Authentication

- Valid login.
- Invalid login.
- Registration validation.
- Logout.
- Session restoration.
- Expired session behavior.
- Protected routes.

### Role-Based Access

- Patient cannot access therapist pages.
- Patient cannot access administrator pages.
- Therapist cannot access administrator pages without permission.
- Unauthorized API requests are rejected by the backend.
- Patients cannot access another patient's records.

### Journal

- Patient can submit a valid journal entry.
- Invalid submissions are rejected.
- Journal history displays correctly.
- Therapist can review authorized patient entries.
- Empty states display correctly.

### Exercises

- Therapist can assign exercises when supported.
- Patient can view assigned exercises.
- Exercise status displays correctly.
- Invalid or unauthorized operations are handled.

### Reports

- Therapist can view authorized reports.
- Patient can only access reports shared with them.
- Loading, error, and empty states work correctly.

### Responsive Design

Test:

- Desktop.
- Tablet.
- Mobile browser.

## 13.2 Testing Tools

Use:

- TypeScript compiler.
- ESLint.
- Browser developer tools.
- Postman or Bruno.
- React Testing Library and Vitest when configured.
- Manual end-to-end testing.

Do not mark a feature complete merely because the page renders.

---

# 14. Documentation Requirements

Nardos must maintain documentation throughout development.

## 14.1 Daily Development Log

Create:

`docs/development-log/nardos.md`

Use this format:

```markdown
# Nardos Development Log

## Date:

### Tasks completed
-

### Files created or modified
-

### Features implemented
-

### Backend integration
-

### Testing performed
-

### Problems encountered
-

### Dependencies or blockers
-

### Next tasks
-
```

Update this file every development day.

## 14.2 Frontend Documentation

Maintain:

```text
docs/
├── development-guides/
│   └── nardos-react-web-development-guide.md
├── development-log/
│   └── nardos.md
└── frontend/
    ├── architecture.md
    ├── routing.md
    ├── api-integration.md
    ├── authentication.md
    └── components.md
```

Document:

- Application architecture.
- Folder responsibilities.
- Route definitions.
- API integrations.
- Authentication strategy.
- Environment variables.
- Reusable components.
- Known limitations.

## 14.3 API Integration Documentation

For every integrated backend feature, record:

- Endpoint.
- HTTP method.
- Authentication requirements.
- Request payload.
- Response structure.
- Error behavior.
- Integration status.

Use the actual contracts provided by Robel.

---

# 15. Definition of Done

A feature is complete only when:

- [ ] The feature follows the agreed architecture.
- [ ] The UI matches the approved design.
- [ ] The feature is responsive.
- [ ] TypeScript types are defined.
- [ ] Form validation works where applicable.
- [ ] Backend integration uses the agreed API contract.
- [ ] Loading states are implemented.
- [ ] Error states are implemented.
- [ ] Empty states are implemented where relevant.
- [ ] Authentication and permissions are respected.
- [ ] Sensitive information is handled appropriately.
- [ ] ESLint passes.
- [ ] TypeScript compilation passes.
- [ ] Production build succeeds.
- [ ] Relevant tests pass.
- [ ] Documentation is updated.
- [ ] Changes are committed to a feature branch.
- [ ] Pull Request is reviewed and merged into `develop`.

A page with static mock data is not considered a completed backend-integrated feature.

Clearly document any feature still using mock data.

---

# 16. Final Expected Deliverables

At the end of the four-week development period, Nardos is expected to deliver:

| No. | Deliverable | Expected Result |
|---|---|---|
| 1 | React application foundation | Configured React + TypeScript + Vite application |
| 2 | Design system | Consistent Efoy visual language and reusable components |
| 3 | Routing | Public, patient, therapist, and administrator routes |
| 4 | Authentication | Integrated login, registration, and session management |
| 5 | Patient interface | Functional patient-facing workflows |
| 6 | Therapist interface | Functional therapist dashboard and management workflows |
| 7 | Administrator interface | Basic administrative workflows |
| 8 | Workspace module | Patient and therapist workspace interactions |
| 9 | Journal module | Journal question, submission, and review workflows |
| 10 | Exercise module | Exercise assignment and patient exercise interfaces |
| 11 | Reports module | Authorized access to Zemede-generated reports |
| 12 | Appointment module | Appointment interfaces integrated with available backend functionality |
| 13 | Notifications | Notification interface |
| 14 | API integration | Integration with Robel's NestJS backend |
| 15 | Testing | Documented frontend and integration testing |
| 16 | Documentation | Architecture, integration, and daily development documentation |

---

# 17. Final Acceptance Scenario

The following end-to-end scenario should work during the final demonstration.

1. A patient registers and logs into Efoy.
2. The patient accesses their assigned workspace.
3. The patient views journal questions configured by their therapist.
4. The patient completes a journal activity.
5. The patient views an exercise assigned by the therapist.
6. The therapist logs into the therapist dashboard.
7. The therapist views their authorized patient list.
8. The therapist opens the patient's workspace.
9. The therapist reviews the patient's journal information.
10. The therapist assigns an exercise.
11. Zemede conducts an authorized voice check-in through its mobile interface.
12. Zemede processes the check-in through the AI/backend integration.
13. The resulting report becomes available through the backend.
14. The therapist views the report in the React dashboard.
15. The patient sees only information that has been authorized for patient access.

This scenario validates the integration between the React application, backend, mobile companion, and AI service.

The AI report workflow depends on Gelila's and Robel's implementation and must be tested with their services.

---

# 18. Communication and Working Rules

Nardos must:

1. Communicate backend dependencies early.
2. Coordinate design decisions with Marta.
3. Follow the agreed API contracts.
4. Keep feature branches focused.
5. Push work regularly.
6. Maintain daily development logs.
7. Report blockers immediately.
8. Avoid modifying another developer's modules without coordination.
9. Test before opening Pull Requests.
10. Participate in integration testing and the final demonstration.

If an API or feature is not ready, document the dependency and continue with a clearly isolated mock implementation where appropriate.

Do not silently replace an agreed integration with a fake implementation.

---

# 19. First Tasks — Start Here

Complete these tasks in order:

### Task 1 — Verify the Existing Project

- Inspect `package.json`.
- Verify Vite configuration.
- Verify Tailwind CSS 4 integration.
- Verify ESLint.
- Verify Prettier.
- Run the production build.

### Task 2 — Configure the Design System

- Coordinate with Marta.
- Define CSS variables and theme tokens.
- Configure global typography.
- Establish responsive layout rules.
- Build reusable UI components.

### Task 3 — Configure the Application Shell

- Implement application providers.
- Configure React Router.
- Create shared layouts.
- Establish public and protected route structures.
- Add error and not-found pages.

### Task 4 — Prepare Backend Integration

- Contact Robel.
- Obtain the authentication API contract.
- Confirm the backend base URL.
- Confirm the authentication/session strategy.
- Implement the shared Axios client.

### Task 5 — Begin Authentication

- Build login and registration interfaces.
- Implement validation.
- Integrate the agreed authentication endpoints.
- Implement session restoration.
- Implement protected routes.

**Do not start implementing all patient and therapist pages before the shared architecture and authentication are established.**

---

# Final Responsibility Statement

Nardos owns the React web application from frontend architecture through final integration.

Her primary responsibility is to deliver a complete, responsive, secure, and maintainable web experience for patients, therapists, and administrators.

She must work closely with Robel for backend integration, Marta for design, Gelila for Zemede report integration, and the remaining developers for cross-platform workflows.

The final objective is not simply to create attractive React pages. It is to deliver a working web application that integrates correctly with the entire Efoy platform.
