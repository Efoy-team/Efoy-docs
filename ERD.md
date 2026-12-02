# Entity Relationship Diagram

```mermaid
%%{init: {'theme': 'neutral', 'themeVariables': {'background': '#ffffff'}}}%%
erDiagram
  %% ===== RELATIONSHIPS =====
  User ||--o| PatientProfile : "is"
  User ||--o| TherapistProfile : "is"
  User ||--o| AdminProfile : "is"
  User ||--o{ Notification : "receives"
  User ||--o{ AuditLog : "performs"
  User ||--o{ Message : "sends"
  User ||--o{ WorkspaceInvitation : "bound to"
  TherapistProfile ||--o{ TherapistVerification : "submits"
  AdminProfile ||--o{ TherapistVerification : "reviews"
  TherapistProfile ||--o{ TherapistSpecialization : "has"
  Specialization ||--o{ TherapistSpecialization : "classifies"
  PatientProfile ||--o{ PatientConcern : "describes"
  PatientProfile ||--o{ ContactRequest : "sends"
  TherapistProfile ||--o{ ContactRequest : "receives"
  PatientConcern |o--o{ ContactRequest : "attached to"
  ContactRequest ||--o| Workspace : "leads to"
  PatientProfile ||--o{ Workspace : "joins"
  TherapistProfile ||--o{ Workspace : "owns"
  Workspace ||--o{ WorkspaceInvitation : "issues"
  PatientProfile ||--o{ Consent : "records"
  Workspace |o--o{ Consent : "scopes"
  Workspace ||--o{ Appointment : "schedules"
  Appointment ||--o| TherapySession : "held as"
  Workspace ||--o| Conversation : "has chat"
  ContactRequest ||--o| Conversation : "pre-workspace chat"
  Conversation ||--o{ Message : "contains"
  Workspace ||--o{ Exercise : "assigns"
  Exercise ||--o{ ExerciseSubmission : "receives"
  ExerciseSubmission ||--o{ ExerciseFeedback : "gets"
  Workspace ||--o{ JournalQuestionnaire : "configures"
  JournalQuestionnaire ||--o{ JournalQuestion : "contains"
  JournalQuestion ||--o{ JournalQuestionVersion : "versioned as"
  PatientProfile ||--|| AISettings : "configures"
  PatientProfile ||--o{ AICheckInSchedule : "has"
  AICheckInSchedule ||--o| AISession : "starts"
  PatientProfile ||--o{ AISession : "takes part in"
  Workspace |o--o{ AISession : "linked to"
  AISession ||--o| JournalEntry : "produces"
  JournalEntry ||--o{ JournalResponse : "contains"
  JournalQuestionVersion ||--o{ JournalResponse : "answered by"
  JournalEntry ||--o{ JournalCorrection : "corrected by"
  Workspace ||--o{ TherapistReport : "summarised in"

  %% ===== IDENTITY AND THERAPISTS =====
  User {
    uuid id PK
    string email UK
    string password_hash
    UserRole role
    AccountStatus status
    boolean mfa_enabled
    datetime created_at
  }
  PatientProfile {
    uuid id PK
    uuid user_id FK, UK
    string full_name
    string display_name
    string language
    string timezone
  }
  TherapistProfile {
    uuid id PK
    uuid user_id FK, UK
    string full_name
    text bio
    int years_experience
    string_array languages
    decimal consultation_fee
    json availability
    VerificationStatus verification_status
  }
  AdminProfile {
    uuid id PK
    uuid user_id FK, UK
    string full_name
    string job_title
    datetime created_at
  }
  TherapistVerification {
    uuid id PK
    uuid therapist_id FK
    string document_url
    VerificationStatus status
    uuid reviewed_by FK
    datetime reviewed_at
    text rejection_reason
  }
  Specialization {
    uuid id PK
    string name UK
    text description
    boolean is_active
  }
  TherapistSpecialization {
    uuid therapist_id PK, FK
    uuid specialization_id PK, FK
  }
  PatientConcern {
    uuid id PK
    uuid patient_id FK
    text description
    json categories
    boolean share_with_therapist
    datetime created_at
  }

  %% ===== CARE RELATIONSHIP =====
  ContactRequest {
    uuid id PK
    uuid patient_id FK
    uuid therapist_id FK
    uuid concern_id FK
    RequestStatus status
    text message
    datetime created_at
    datetime responded_at
  }
  Workspace {
    uuid id PK
    uuid patient_id FK
    uuid therapist_id FK
    uuid contact_request_id FK, UK
    string display_name
    WorkspaceStatus status
    datetime created_at
    datetime activated_at
    datetime archived_at
  }
  WorkspaceInvitation {
    uuid id PK
    uuid workspace_id FK
    uuid invited_user_id FK
    string token_hash UK
    InvitationStatus status
    datetime expires_at
    datetime used_at
  }
  Consent {
    uuid id PK
    uuid patient_id FK
    uuid workspace_id FK
    ConsentType type
    boolean granted
    datetime recorded_at
  }

  %% ===== COMMUNICATION AND SCHEDULING =====
  Appointment {
    uuid id PK
    uuid workspace_id FK
    uuid therapist_id FK
    datetime starts_at
    int duration_minutes
    SessionMode mode
    AppointmentStatus status
    string recurrence_rule
    datetime created_at
  }
  TherapySession {
    uuid id PK
    uuid appointment_id FK, UK
    uuid workspace_id FK
    string room_name
    SessionMode mode
    SessionStatus status
    datetime started_at
    datetime ended_at
  }
  Conversation {
    uuid id PK
    uuid workspace_id FK, UK
    uuid contact_request_id FK, UK
    datetime created_at
  }
  Message {
    uuid id PK
    uuid conversation_id FK
    uuid sender_id FK
    text body
    datetime sent_at
    datetime read_at
  }
  Notification {
    uuid id PK
    uuid user_id FK
    NotificationType type
    string title
    json payload
    NotificationStatus status
    datetime read_at
    datetime created_at
  }
  AuditLog {
    uuid id PK
    uuid actor_id FK
    string action
    string resource_type
    uuid resource_id
    string ip_address
    datetime created_at
  }

  %% ===== EXERCISES AND QUESTIONNAIRES =====
  Exercise {
    uuid id PK
    uuid workspace_id FK
    uuid created_by FK
    string title
    text description
    text instructions
    string frequency
    datetime due_at
    ExerciseStatus status
  }
  ExerciseSubmission {
    uuid id PK
    uuid exercise_id FK
    uuid patient_id FK
    CompletionStatus completion_status
    text reflection
    datetime submitted_at
    datetime reviewed_at
  }
  ExerciseFeedback {
    uuid id PK
    uuid submission_id FK
    uuid therapist_id FK
    text comment
    datetime created_at
  }
  JournalQuestionnaire {
    uuid id PK
    uuid workspace_id FK
    string title
    boolean is_active
  }
  JournalQuestion {
    uuid id PK
    uuid questionnaire_id FK
    uuid workspace_id FK
    uuid current_version_id FK
    string category
    string frequency
    int priority
    boolean allow_followup
    boolean is_active
    datetime active_from
    datetime expires_at
  }
  JournalQuestionVersion {
    uuid id PK
    uuid question_id FK
    int version_number
    text question_text
    uuid created_by FK
    datetime created_at
  }

  %% ===== ZEMEDE AND JOURNALS =====
  AISettings {
    uuid id PK
    uuid patient_id FK, UK
    boolean ai_enabled
    boolean scheduled_checkins_enabled
    int checkin_interval_minutes
    time allowed_start_time
    time allowed_end_time
    json quiet_hours
    int max_duration_minutes
    boolean wake_word_enabled
    boolean paused
    string language
    string timezone
    datetime updated_at
  }
  AICheckInSchedule {
    uuid id PK
    uuid patient_id FK
    datetime scheduled_at
    CheckInStatus status
    string idempotency_key UK
    datetime handled_at
  }
  AISession {
    uuid id PK
    uuid patient_id FK
    uuid workspace_id FK
    uuid checkin_id FK, UK
    ActivationType activation_type
    SessionStatus status
    datetime started_at
    datetime ended_at
    string end_reason
  }
  JournalEntry {
    uuid id PK
    uuid ai_session_id FK, UK
    uuid patient_id FK
    uuid workspace_id FK
    json reported_data
    json ai_observations
    text summary
    boolean is_ai_generated
    ReviewStatus review_status
    SharingStatus sharing_status
    datetime created_at
  }
  JournalResponse {
    uuid id PK
    uuid journal_entry_id FK
    uuid question_version_id FK
    text answer_text
    boolean is_unknown
    boolean is_followup
  }
  JournalCorrection {
    uuid id PK
    uuid journal_entry_id FK
    string field_path
    json previous_value
    json new_value
    datetime corrected_at
  }
  TherapistReport {
    uuid id PK
    uuid workspace_id FK
    date period_start
    date period_end
    json content
    boolean is_ai_generated
    json source_entry_ids
    datetime generated_at
  }
```