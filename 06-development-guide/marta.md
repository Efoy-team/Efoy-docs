
# EFOY – Detailed Development and Setup Guide
## Marta: UI/UX Design, Administration, Verification, and Quality Assurance

**Developer:** Marta  
**Project:** Efoy – AI-Powered Mental Wellness Platform  
**Components:** UI/UX Design, Admin Dashboard, Verification, and Quality Assurance  
**Development Period:** 4 Weeks (28 Days)

---

# 1. Your Responsibility in Efoy

Efoy is a mental wellness platform that connects patients with therapists and provides an AI Wellness Companion called **Zemede**.

Your responsibility is to ensure that the platform is usable, accessible, secure from a user-experience perspective, and consistent with the product requirements.

You have four primary responsibilities:

1. **UI/UX Design:** Design intuitive and consistent interfaces for patients, therapists, and administrators.
2. **Admin Dashboard:** Implement administrative interfaces for managing users, therapist verification, and platform oversight.
3. **Verification Workflow:** Design and implement the interface and workflow for reviewing therapist registration and verification submissions.
4. **Quality Assurance:** Test the platform, identify defects, verify completed features, and ensure that the application meets its requirements.

You will collaborate closely with Nardos, who is responsible for implementing the main React web application.

You are not expected to build an entirely separate frontend application.

Your work should integrate into the existing Efoy web application.

---

# 2. Understand the Efoy Architecture

Before starting implementation, understand how your responsibilities connect to the other developers.

```text
                         EFOY PLATFORM
                               |
                +--------------+--------------+
                |                             |
                v                             v
         REACT WEB APP                  FLUTTER APP
           NARDOS                          EYERUS
                |                             |
                |                             |
                v                             v
         ADMIN DASHBOARD              ZEMEDE COMPANION
          AND VERIFICATION              VOICE INTERFACE
                |                             |
                +--------------+--------------+
                               |
                               v
                          NESTJS API
                            ROBEL
                               |
        +----------------------+----------------------+
        |                      |                      |
        v                      v                      v
  COMMUNICATION             DATABASE              AI SERVICES
      TSION                   ROBEL                  GELILA
        |                                             |
        v                                             v
  CHAT / LIVEKIT                              LANGGRAPH / GEMINI
        |
        v
  NOTIFICATIONS
```

Marta's work is primarily within the web application and its testing process.

## 2.1 Team Responsibilities

| Developer | Responsibility |
|---|---|
| Gelila | Project management, DevOps, AI agent and integration |
| Robel | NestJS backend, PostgreSQL, Prisma and authentication |
| Eyerus | Flutter Zemede companion |
| Nardos | React patient and therapist web application |
| Efrata | Speech-to-text and text-to-speech |
| Tsion | Socket.IO, LiveKit, scheduling and notifications |
| Marta | UI/UX, admin dashboard, verification and QA |

## 2.2 Important Collaboration Rule

Nardos owns the main React application.

You should collaborate with Nardos to implement your assigned interfaces inside the existing React project.

Do not:

- Create a second React application.
- Create a separate authentication system.
- Create a separate backend.
- Duplicate Nardos's patient and therapist dashboards.
- Create independent database models.
- Modify Robel's backend architecture without coordination.

Your responsibility is to design, implement, and validate the administrative and verification experience while helping ensure the overall application follows a consistent design system.

---

# 3. Tools and Software You Need to Install

Complete these installations before starting implementation.

## 3.1 Install Git

Git is required to collaborate with the team.

Download:

https://git-scm.com/downloads

After installation, open PowerShell:

```powershell
git --version
```

Configure your identity if necessary:

```powershell
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

## 3.2 Install Visual Studio Code

Download:

https://code.visualstudio.com/

Recommended extensions:

- ESLint
- Prettier
- Tailwind CSS IntelliSense
- GitLens
- REST Client
- Error Lens
- Playwright Test for VSCode

## 3.3 Install Node.js

The Efoy web application uses React, TypeScript and Vite.

The team's current environment uses:

- Node.js 24.18.0
- npm 11.16.0

Download:

https://nodejs.org/

Verify:

```powershell
node --version
npm --version
```

Use the version specified by the repository if it changes.

## 3.4 Install Figma

Figma will be used for UI/UX design, wireframes, prototypes, and design collaboration.

Website:

https://www.figma.com/

Create or access the team's shared Efoy design workspace.

You should become familiar with:

- Frames and components.
- Auto Layout.
- Constraints and responsive layouts.
- Components and variants.
- Design tokens.
- Prototyping.
- Interactive components.
- Developer handoff.

## 3.5 Install Postman

Postman is useful for testing backend APIs.

Download:

https://www.postman.com/downloads/

You will use it to verify:

- Authentication.
- Therapist verification APIs.
- Admin APIs.
- User management.
- Appointment-related administrative operations.

Coordinate with Robel to obtain the current API collection or API documentation.

## 3.6 Install a Browser for Testing

Use Google Chrome or Firefox.

Recommended:

- Chrome Developer Tools.
- Responsive Design Mode.
- Accessibility inspection tools.
- Network inspection.
- Console error monitoring.

Chrome:

https://www.google.com/chrome/

## 3.7 Install Playwright

Playwright will be used for automated web application testing.

You will install it inside the existing React project after preparing the repository.

---

# 4. Prepare Your Development Environment

All your React implementation must happen inside the existing Efoy repository.

**Do not create another frontend project.**

Open PowerShell.

## Step 1: Navigate to the Efoy root

```powershell
cd C:\Users\hp\Downloads\Efoy
```

If your local repository is in a different directory, use that location.

## Step 2: Update the repository

```powershell
git checkout develop
git pull origin develop
```

Before pulling, make sure you have no uncommitted work that could be overwritten.

## Step 3: Create your feature branch

```powershell
git checkout -b feature/admin-verification-qa
```

If the branch already exists, check it out instead of creating it again.

## Step 4: Navigate to the React application

```powershell
cd apps\web
```

## Step 5: Install dependencies

```powershell
npm install
```

## Step 6: Start the application

```powershell
npm run dev
```

Open the local URL shown in the terminal.

The default Vite address is usually:

```text
http://localhost:5173
```

## Step 7: Verify the application

Run:

```powershell
npm run lint
npm run build
```

Both commands should complete successfully before you start modifying the project.

---

# 5. Understand the Existing React Structure

The existing web application is built with:

- React 19.
- TypeScript.
- Vite.
- React Router.
- Zustand.
- TanStack Query.
- Axios.
- React Hook Form.
- Zod.
- Tailwind CSS 4.

The existing structure includes:

```text
apps/web/src/
│
├── app/
│   ├── providers/
│   └── router/
│
├── components/
│   ├── layout/
│   └── ui/
│
├── config/
│
├── features/
│   ├── admin/
│   │   ├── api/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── pages/
│   │   └── types/
│   │
│   ├── appointments/
│   ├── auth/
│   ├── exercises/
│   ├── journal/
│   ├── notifications/
│   ├── patient/
│   ├── reports/
│   ├── therapist/
│   └── workspaces/
│
├── hooks/
├── lib/
│   ├── api/
│   └── utils/
│
├── styles/
├── test/
└── types/
```

The `features/admin` directory is particularly relevant to your work.

Before creating files, inspect the existing implementation.

Do not replace files that Nardos has already implemented without discussing the changes.

---

# 6. UI/UX Design Responsibilities

Your first responsibility is to establish a consistent and user-friendly visual experience across Efoy.

You should collaborate with Nardos before finalizing designs so that the implemented application matches the approved design.

## 6.1 Understand Efoy's Design Goals

Efoy is a mental wellness platform.

Its interface should communicate:

- Trust.
- Privacy.
- Safety.
- Calmness.
- Simplicity.
- Accessibility.
- Professionalism.

Avoid interfaces that look overly clinical, intimidating, crowded, or childish.

Patients may be using the platform during emotionally difficult moments.

The interface should therefore minimize unnecessary complexity and make important actions easy to understand.

## 6.2 Establish a Design System

Create a consistent design system containing:

1. Color palette.
2. Typography.
3. Spacing system.
4. Buttons.
5. Form fields.
6. Cards.
7. Navigation.
8. Modals and dialogs.
9. Alerts and notifications.
10. Loading and error states.

Suggested initial palette:

| Purpose | Color |
|---|---|
| Primary | Deep teal |
| Secondary | Soft teal |
| Background | Off-white |
| Surface | White |
| Main text | Dark slate |
| Secondary text | Muted gray |
| Success | Green |
| Warning | Amber |
| Error | Red |

The exact color values should be approved with Nardos and the project manager.

## 6.3 Typography

Choose readable typography.

Recommended:

- Inter.
- Roboto.
- Noto Sans for multilingual support.

Ensure that the selected fonts support the languages the platform intends to support.

## 6.4 Responsive Design

The web application must work on:

- Desktop.
- Laptop.
- Tablet.
- Mobile browsers.

Test layouts at different screen sizes.

Do not design only for desktop.

## 6.5 Accessibility

Follow accessibility best practices.

Implement and verify:

- Clear color contrast.
- Keyboard navigation.
- Visible focus indicators.
- Proper form labels.
- Meaningful error messages.
- Accessible buttons.
- Screen-reader-friendly labels.
- Appropriate heading hierarchy.
- Text resizing.
- Clear status indicators.

The interface should not depend exclusively on color to communicate status.

For example, a rejected verification request should display both a clear label and a visual status indicator.

---

# 7. Feature One: Admin Dashboard

## 7.1 Objective

Build the administrative interface that allows authorized administrators to oversee Efoy.

The admin dashboard should provide a clear overview of the platform.

## 7.2 Required Dashboard Sections

### A. Dashboard Overview

Display relevant administrative statistics:

- Total registered patients.
- Total registered therapists.
- Pending therapist verification requests.
- Approved therapists.
- Rejected verification requests.
- Active users.
- Total appointments.
- Platform activity summaries.

These statistics must come from the backend.

Do not hardcode production statistics.

### B. User Management

Administrators should be able to:

- View registered users.
- Search users.
- Filter by role.
- View account status.
- View relevant registration details.
- Suspend or deactivate accounts when authorized.
- Restore accounts where appropriate.

Administrative actions must require backend authorization.

### C. Therapist Management

Administrators should be able to:

- View therapist profiles.
- View verification status.
- Review submitted documentation.
- Approve therapists.
- Reject verification requests.
- Request additional information.
- View verification history.

### D. Platform Monitoring

Provide an administrative overview of:

- Recent registrations.
- Verification activity.
- Appointment activity.
- Platform errors or operational indicators where available.

Do not expose private journal entries or sensitive patient conversations in the general admin dashboard.

---

# 8. Feature Two: Therapist Verification System

This is one of your most important responsibilities.

## 8.1 Objective

Efoy must ensure that therapists using the platform go through an appropriate verification process.

Patients should be able to trust that therapists listed as verified have completed the platform's required review.

## 8.2 Expected Verification Workflow

```text
THERAPIST REGISTERS
        |
        v
SUBMITS VERIFICATION DETAILS
        |
        v
BACKEND STORES SUBMISSION
        |
        v
ADMIN RECEIVES REQUEST
        |
        v
ADMIN REVIEWS INFORMATION
        |
        +------------------------+
        |                        |
        v                        v
    APPROVED                  REJECTED
        |                        |
        v                        v
STATUS UPDATED             REASON RECORDED
        |                        |
        +------------+-----------+
                     |
                     v
             THERAPIST NOTIFIED
```

## 8.3 Verification Dashboard

Create an interface that displays:

- Therapist name.
- Profile information.
- Specialization.
- Submitted credentials.
- Verification status.
- Submission date.
- Review history.
- Reviewer information.
- Available administrative actions.

## 8.4 Verification Statuses

Use clear verification statuses.

| Status | Meaning |
|---|---|
| Pending | Submitted and awaiting review |
| Under Review | Administrator is reviewing the submission |
| Approved | Verification requirements have been satisfied |
| Rejected | Submission did not satisfy requirements |
| More Information Required | Additional information is needed |

The final status values must match Robel's backend enums.

## 8.5 Verification Review Interface

The administrator should be able to:

1. Open a verification request.
2. View the therapist's submitted details.
3. Review uploaded credentials securely.
4. Compare the submission with the verification requirements.
5. Approve the request.
6. Reject the request with a reason.
7. Request additional information.
8. View the resulting status.
9. Confirm that the therapist is notified.

## 8.6 Verification Security

Therapist documents are sensitive.

Ensure that:

- Only authorized administrators can review documents.
- Documents are not publicly accessible.
- The interface does not expose permanent storage URLs.
- The backend validates access to every document.
- Verification decisions are recorded.
- Rejection reasons are stored appropriately.
- Administrative actions are auditable.

Never assume that hiding a button in React is sufficient authorization.

Robel must enforce permissions on the backend.

## 8.7 Important Collaboration with Robel

Robel owns:

- Verification database models.
- Document storage integration.
- Verification API endpoints.
- Role-based authorization.
- Verification status persistence.
- Audit records.

You own:

- Verification interface.
- Review workflow experience.
- Form validation and feedback.
- Administrative usability.
- Verification-related UI testing.

Coordinate the exact API contract before implementing the frontend.

---

# 9. Feature Three: Admin API Integration

Your React admin interface must communicate with Robel's NestJS backend.

Do not use hardcoded arrays as the final data source.

## 9.1 Expected API Capabilities

These are proposed endpoint examples. Confirm the actual routes with Robel.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/v1/admin/dashboard` | Dashboard statistics |
| GET | `/api/v1/admin/users` | Retrieve users |
| GET | `/api/v1/admin/therapists` | Retrieve therapists |
| GET | `/api/v1/admin/verifications` | Retrieve verification requests |
| GET | `/api/v1/admin/verifications/:id` | View a verification request |
| POST | `/api/v1/admin/verifications/:id/approve` | Approve a request |
| POST | `/api/v1/admin/verifications/:id/reject` | Reject a request |
| POST | `/api/v1/admin/verifications/:id/request-info` | Request more information |

The actual endpoints must follow Robel's API design.

## 9.2 Required Frontend Behavior

Implement:

- Loading indicators.
- Empty states.
- Error states.
- Success messages.
- Pagination.
- Search.
- Filtering.
- Form validation.
- Confirmation dialogs for important actions.

For example, approving a therapist should not silently change the interface without confirming the backend operation succeeded.

## 9.3 Suggested Admin Structure

```text
features/admin/
│
├── api/
│   ├── admin.api.ts
│   ├── users.api.ts
│   └── verification.api.ts
│
├── components/
│   ├── AdminSidebar.tsx
│   ├── AdminHeader.tsx
│   ├── DashboardStatCard.tsx
│   ├── UserTable.tsx
│   ├── VerificationTable.tsx
│   ├── VerificationDetails.tsx
│   ├── VerificationStatusBadge.tsx
│   └── RejectionDialog.tsx
│
├── hooks/
│   ├── useAdminDashboard.ts
│   ├── useAdminUsers.ts
│   └── useVerifications.ts
│
├── pages/
│   ├── AdminDashboardPage.tsx
│   ├── AdminUsersPage.tsx
│   ├── AdminTherapistsPage.tsx
│   └── AdminVerificationsPage.tsx
│
└── types/
    ├── admin.types.ts
    ├── user.types.ts
    └── verification.types.ts
```

This is a suggested structure.

Adapt it to the actual files and conventions Nardos establishes.

---

# 10. Feature Four: Quality Assurance

Your QA responsibility is not limited to testing your own components.

You must verify that the complete Efoy application behaves according to its requirements.

You should test features developed by all team members.

## 10.1 What Is Your QA Responsibility?

You should verify:

- Functional correctness.
- UI consistency.
- Responsive behavior.
- Accessibility.
- Form validation.
- Authentication behavior.
- Authorization behavior from the user interface.
- Error handling.
- Integration between frontend and backend.
- Security-related user flows.
- Performance and usability.

You should report issues clearly and assign them to the responsible developer.

## 10.2 Testing Tools

Use:

| Tool | Purpose |
|---|---|
| Playwright | Automated browser testing |
| Chrome DevTools | Browser inspection |
| Postman | API testing |
| Figma | Design comparison |
| Lighthouse | Performance and accessibility checks |
| Jest/Vitest | Unit and component tests |
| GitHub Issues | Bug tracking |

The exact test framework should follow the existing project setup.

## 10.3 Install Playwright

From:

```text
Efoy/apps/web
```

Run:

```powershell
npm install -D @playwright/test
```

Install browser binaries:

```powershell
npx playwright install
```

Create the initial configuration:

```powershell
npx playwright init
```

If the installed Playwright version does not provide that command, follow its current setup instructions and create `playwright.config.ts` manually.

Create a test directory if one does not already exist:

```powershell
New-Item -ItemType Directory -Force -Path tests
```

## 10.4 Required Testing Categories

### A. Authentication Testing

Test:

- Patient registration.
- Therapist registration.
- Login.
- Logout.
- Invalid credentials.
- Password validation.
- Session expiration.
- Protected routes.
- Role-based redirects.

### B. Patient Interface Testing

Test:

- Patient dashboard.
- Profile editing.
- Workspace access.
- Assigned exercises.
- Journal entry creation.
- Journal history.
- Appointment views.
- Notifications.
- Zemede check-in availability.

### C. Therapist Interface Testing

Test:

- Therapist dashboard.
- Patient workspace access.
- Exercise assignment.
- Journal question configuration.
- Patient report viewing.
- Appointment management.
- Messaging.
- Therapist profile.

### D. Admin Interface Testing

Test:

- Admin login.
- Admin dashboard.
- User management.
- Therapist verification.
- Approval workflow.
- Rejection workflow.
- Additional information requests.
- Unauthorized access prevention.

### E. Voice Interaction Testing

Coordinate with Eyerus, Efrata and Gelila.

Test:

- Check-in availability.
- Microphone permission handling.
- Voice session start and end.
- STT response handling.
- TTS playback.
- Session error states.
- User cancellation.

Remember that a scheduled check-in must never automatically activate the microphone.

### F. Real-Time Communication Testing

Coordinate with Tsion.

Test:

- Chat message delivery.
- Message history.
- Read status.
- Audio/video room joining.
- Unauthorized room access.
- Appointment reminders.
- Push notifications.

---

# 11. Feature Five: UI/UX Quality Validation

You should compare the implemented interface against the approved Figma designs.

## 11.1 Visual Testing

Check:

- Correct spacing.
- Correct typography.
- Consistent colors.
- Button sizes.
- Form alignment.
- Navigation behavior.
- Responsive layouts.
- Modal positioning.
- Table readability.
- Loading states.
- Empty states.
- Error states.

## 11.2 Responsive Testing

Test at different viewport sizes.

Suggested test widths:

| Device | Approximate Width |
|---|---:|
| Mobile | 375 px |
| Large mobile | 430 px |
| Tablet | 768 px |
| Laptop | 1366 px |
| Desktop | 1440 px |

These are test viewport sizes, not strict design requirements.

## 11.3 Accessibility Testing

Verify:

- Keyboard navigation.
- Focus visibility.
- Form labels.
- Screen-reader descriptions.
- Color contrast.
- Button accessibility.
- Modal focus behavior.
- Error-message announcements.

Use Lighthouse and browser accessibility inspection tools.

---

# 12. Bug Reporting and Issue Management

Every issue you identify should be documented.

Do not report bugs only through informal messages.

Use the project's GitHub Issues or Jira workflow.

## 12.1 Bug Report Template

Create issues using this structure:

```markdown
# Bug Report

## Bug Title

Short description of the problem.

## Feature

Which feature is affected?

## Environment

- Browser:
- Device:
- Operating system:
- Application version:

## Steps to Reproduce

1.
2.
3.

## Expected Result

What should happen?

## Actual Result

What actually happens?

## Severity

- Critical
- High
- Medium
- Low

## Screenshots or Videos

Attach relevant evidence.

## Assigned Developer

Responsible team member.

## Status

- Open
- In Progress
- Fixed
- Retest Required
- Closed
```

## 12.2 Bug Severity

| Severity | Meaning |
|---|---|
| Critical | Prevents a core workflow or creates a serious security/privacy issue |
| High | Major functionality is broken |
| Medium | Functionality works incorrectly but has a workaround |
| Low | Minor visual or usability issue |

## 12.3 Retesting

When a developer reports that an issue is fixed:

1. Pull the updated branch or commit.
2. Reproduce the original steps.
3. Confirm that the problem is resolved.
4. Check for regressions.
5. Update the issue status.

Do not close a bug only because someone says it has been fixed.

Verify it.

---

# 13. Privacy and Safeguarding Requirements

Efoy handles sensitive mental wellness information.

The user interface must support privacy and safe interaction.

Important requirements:

- Do not expose journal content in the admin dashboard unnecessarily.
- Do not show private patient information to unauthorized users.
- Do not expose therapist verification documents publicly.
- Do not display sensitive information in notification previews.
- Use clear consent explanations for voice sessions.
- Make microphone permissions understandable.
- Provide clear session start and stop controls.
- Display understandable errors when access is denied.
- Avoid misleading AI capability claims.
- Make it clear that Zemede does not replace professional therapists.

For critical privacy or authorization defects, report them immediately to Gelila and Robel.

---

# 14. Integration Responsibilities

You must coordinate with every relevant developer.

| Developer | What You Need to Coordinate |
|---|---|
| Nardos | Figma designs, shared components, admin dashboard implementation, responsive layouts |
| Robel | Admin APIs, verification APIs, role permissions, backend validation |
| Gelila | Product requirements, AI interface states, integration testing |
| Eyerus | Flutter companion experience and voice interaction testing |
| Efrata | Voice session states, STT/TTS errors, language and playback behavior |
| Tsion | Chat UI, LiveKit call UI, notifications and appointment flows |

## 14.1 Coordination with Nardos

This is your closest frontend collaboration.

Agree on:

- Shared color palette.
- Typography.
- Spacing.
- Component library.
- Navigation patterns.
- Form styles.
- Table styles.
- Responsive breakpoints.
- Admin route structure.

Nardos should not have to redesign the application while implementing it.

Your approved designs should provide clear implementation guidance.

## 14.2 Coordination with Robel

Confirm:

- Admin roles.
- Therapist verification statuses.
- Verification API routes.
- Document access rules.
- User-management permissions.
- Dashboard statistics.
- Audit history.
- Error response formats.

Do not invent backend behavior to make a frontend demonstration work.

## 14.3 Coordination with Gelila

Confirm:

- Product requirements.
- AI-related interface states.
- Zemede session lifecycle.
- User consent experience.
- Final MVP acceptance criteria.

You should report any mismatch between the implemented application and the intended product requirements.

---

# 15. Four-Week Development Schedule

## Week 1 – Design System and Product Familiarization

### Tasks

1. Install Git.
2. Install Node.js.
3. Install VS Code.
4. Install Figma.
5. Install Postman.
6. Install Playwright.
7. Clone and inspect the Efoy repository.
8. Inspect the existing React structure.
9. Review the functional requirements.
10. Review the system architecture.
11. Collaborate with Nardos on the design system.
12. Design the admin dashboard wireframes.
13. Design therapist verification wireframes.
14. Prepare the QA strategy.

### Deliverables

- Completed development environment.
- Efoy design system.
- Admin dashboard wireframes.
- Therapist verification wireframes.
- Initial QA plan.
- Shared component specifications.

## Week 2 – Admin Dashboard and Verification

### Tasks

1. Finalize admin dashboard designs.
2. Implement admin navigation and layout with Nardos.
3. Implement dashboard statistics interface.
4. Implement user management interface.
5. Implement therapist management interface.
6. Implement verification request listing.
7. Implement verification details interface.
8. Implement approval and rejection dialogs.
9. Integrate the admin APIs with Robel.
10. Test the verification workflow.

### Deliverables

- Functional admin dashboard.
- User management interface.
- Therapist management interface.
- Verification review interface.
- API integration.
- Verification test results.

## Week 3 – Platform-Wide QA

### Tasks

1. Test authentication.
2. Test patient dashboard.
3. Test therapist dashboard.
4. Test workspace management.
5. Test journal functionality.
6. Test exercise assignment.
7. Test appointment management.
8. Test real-time chat.
9. Test LiveKit sessions.
10. Test Zemede voice interactions.
11. Test notification behavior.
12. Record and assign defects.

### Deliverables

- Functional test report.
- UI/UX review report.
- Bug reports.
- Accessibility findings.
- Integration test results.

## Week 4 – Final Validation and Release Readiness

### Tasks

1. Retest fixed defects.
2. Perform regression testing.
3. Test responsive layouts.
4. Run accessibility checks.
5. Run Playwright tests.
6. Verify therapist verification permissions.
7. Verify privacy-related UI behavior.
8. Check all critical user journeys.
9. Coordinate final fixes.
10. Prepare final QA report.
11. Prepare the final demonstration.

### Deliverables

- Final QA report.
- Verified admin dashboard.
- Verified therapist verification workflow.
- Responsive UI validation.
- Accessibility review.
- Automated test results.
- Final demonstration.

---

# 16. Git Workflow

From the Efoy root:

```powershell
cd C:\Users\hp\Downloads\Efoy
```

Check your current branch:

```powershell
git branch
git status
```

Create your feature branch if it does not already exist:

```powershell
git checkout develop
git pull origin develop
git checkout -b feature/admin-verification-qa
```

When your changes are ready:

```powershell
git add apps/web
git commit -m "feat(admin): implement admin dashboard and verification UI"
```

For QA documentation:

```powershell
git add docs
git commit -m "docs(qa): add platform testing documentation"
```

Push your branch:

```powershell
git push -u origin feature/admin-verification-qa
```

Create a Pull Request targeting `develop`.

Never push directly to `main`.

Before committing, inspect:

```powershell
git status
```

Never commit:

- `.env` files.
- Passwords.
- API secrets.
- Firebase service-account credentials.
- Private therapist documents.
- Patient records or real patient screenshots.

---

# 17. Required Documentation

Maintain the following documentation:

```text
docs/
├── design/
│   ├── design-system.md
│   ├── color-palette.md
│   ├── typography.md
│   └── component-guidelines.md
│
├── admin/
│   ├── admin-dashboard.md
│   └── therapist-verification.md
│
└── qa/
    ├── qa-strategy.md
    ├── test-cases.md
    ├── bug-reports.md
    ├── accessibility-report.md
    └── final-qa-report.md
```

Use the existing documentation conventions if these directories already exist.

## 17.1 Test Case Template

```markdown
# Test Case

## Test ID

## Feature

## Test Objective

## Preconditions

## Test Steps

1.
2.
3.

## Expected Result

## Actual Result

## Status

- Passed
- Failed
- Blocked

## Evidence

## Related Bug
```

## 17.2 Daily Development Log

```markdown
# Development Log

## Date

## Tasks Completed

## Designs Created or Updated

## Components Implemented

## Tests Performed

## Bugs Identified

## Bugs Retested

## Issues Encountered

## Pending Tasks

## Integration Dependencies
```

---

# 18. Definition of Done

Your work is complete when:

## UI/UX

- [ ] Efoy design system is documented.
- [ ] Shared components have consistent styling.
- [ ] Responsive layouts are verified.
- [ ] Accessibility requirements are checked.
- [ ] Designs are coordinated with Nardos.

## Admin Dashboard

- [ ] Admin dashboard is implemented.
- [ ] Dashboard statistics use backend data.
- [ ] User management works.
- [ ] Therapist management works.
- [ ] Admin access is protected.
- [ ] Loading and error states are implemented.

## Therapist Verification

- [ ] Verification requests can be listed.
- [ ] Verification details can be viewed.
- [ ] Documents are accessible only to authorized reviewers.
- [ ] Approval works.
- [ ] Rejection works.
- [ ] Additional information can be requested.
- [ ] Verification status updates correctly.
- [ ] Verification actions are recorded by the backend.
- [ ] Therapist notification behavior is verified.

## Quality Assurance

- [ ] Authentication tests pass.
- [ ] Patient workflow tests pass.
- [ ] Therapist workflow tests pass.
- [ ] Admin workflow tests pass.
- [ ] Voice interaction tests pass.
- [ ] Chat and video session tests pass.
- [ ] Appointment and notification tests pass.
- [ ] Responsive tests pass.
- [ ] Accessibility checks are completed.
- [ ] Critical and high-severity defects are resolved or explicitly tracked.
- [ ] Final QA report is completed.

---

# 19. Final Demonstration Scenarios

At the end of the development period, demonstrate the following.

## Scenario A: Admin Dashboard

1. Administrator logs in.
2. Administrator opens the dashboard.
3. Dashboard statistics are retrieved from the backend.
4. Administrator opens the user-management section.
5. Administrator searches for a user.
6. Administrator views the user's account information.
7. Unauthorized users cannot access the admin routes.

## Scenario B: Therapist Verification

1. Therapist submits registration and verification details.
2. Verification request appears in the admin dashboard.
3. Administrator opens the request.
4. Administrator reviews the submitted information.
5. Administrator approves or rejects the request.
6. The backend updates the verification status.
7. Therapist receives the appropriate notification.
8. The resulting status appears correctly in the therapist interface.

## Scenario C: Platform Quality Assurance

1. Patient logs in.
2. Patient opens their workspace.
3. Patient completes a journal entry.
4. Patient views assigned exercises.
5. Patient checks appointment information.
6. Patient starts a Zemede voice check-in with consent.
7. Therapist opens the assigned workspace.
8. Therapist reviews the relevant patient report.
9. Patient and therapist exchange messages.
10. The platform behaves correctly across desktop and mobile screen sizes.

---

# 20. Your First-Day Checklist

Start in this order:

- [ ] Install Git.
- [ ] Install Node.js.
- [ ] Install VS Code.
- [ ] Install Figma.
- [ ] Install Postman.
- [ ] Open the Efoy repository.
- [ ] Create `feature/admin-verification-qa`.
- [ ] Navigate to `apps/web`.
- [ ] Install dependencies.
- [ ] Run the existing application.
- [ ] Run lint and build.
- [ ] Inspect the existing React folder structure.
- [ ] Read the functional requirements.
- [ ] Review the system architecture.
- [ ] Meet with Nardos to agree on design responsibilities.
- [ ] Meet with Robel to agree on admin and verification APIs.
- [ ] Prepare the design system and initial wireframes.

---

# 21. Final Expectations

Your role is to ensure that Efoy is not only technically functional but also understandable, accessible, trustworthy, and reliable.

You must pay particular attention to:

1. The patient's experience when using a mental wellness platform.
2. The therapist's ability to manage patients and review reports.
3. The administrator's ability to verify therapists responsibly.
4. The privacy of patient and therapist information.
5. The consistency of the interface across the application.
6. The reliability of the complete platform through systematic testing.

**Your final deliverable is not just an admin dashboard.**

It is a coherent design system, a functional administrative and verification experience, and evidence that the complete Efoy application has been tested against its requirements.
