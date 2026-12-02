# 04 — System Architecture

## 1. Introduction

This document describes the proposed system architecture of **Efoy (እፎይ)**, a digital mental wellness and therapy platform.

The architecture defines the major components of the system, their responsibilities, communication mechanisms, data flow, and integration between the patient application, therapist dashboard, backend services, and AI Wellness Companion, Zemede.

Efoy follows a modular client-server architecture with independently organized services. This approach supports maintainability, scalability, security, and future expansion.

## 2. Architectural Overview

Efoy consists of five major architectural layers:

1. **Presentation Layer:** Interfaces through which patients, therapists, and administrators interact with the platform.
2. **Application Layer:** Backend services responsible for authentication, business logic, workspace management, appointments, and other platform operations.
3. **AI Layer:** The AI service responsible for structured voice conversations, wellness check-ins, journal generation, and wellness summaries.
4. **Data Layer:** Persistent and temporary storage for user accounts, patient information, journals, appointments, and application data.
5. **Infrastructure Layer:** Deployment, communication, background processing, monitoring, and operational services.

### 2.1 High-Level Architecture Diagram

```mermaid
flowchart TB
    subgraph CLIENT["Presentation Layer"]
        PA["Patient Mobile App<br/>Flutter"]
        TD["Therapist Dashboard<br/>React + TypeScript"]
        AD["Admin Dashboard<br/>React + TypeScript"]
    end

    subgraph BACKEND["Application Layer"]
        API["Backend API<br/>NestJS"]
        AUTH["Authentication & Authorization"]
        USER["User & Profile Management"]
        WORK["Workspace Management"]
        JOURNAL["Journal & Exercise Management"]
        APPT["Appointment Management"]
        COM["Communication Management"]
        NOTIF["Notification Management"]
    end

    subgraph AI["AI Layer"]
        AIAPI["AI Service API<br/>FastAPI"]
        GRAPH["Agent Workflow<br/>LangGraph"]
        LLM["Gemini"]
        VOICE["Speech-to-Text<br/>& Text-to-Speech"]
        REPORT["Journal & Wellness<br/>Summary Generation"]
    end

    subgraph DATA["Data Layer"]
        DB[("PostgreSQL<br/>Primary Database")]
        REDIS[("Redis<br/>Cache & Job Queue")]
    end

    subgraph INFRA["Infrastructure & External Services"]
        LIVE["LiveKit<br/>Audio & Video"]
        SOCKET["Socket.IO<br/>Real-Time Events"]
        FCM["Firebase Cloud Messaging"]
        JOBS["BullMQ<br/>Background Jobs"]
    end

    PA --> API
    TD --> API
    AD --> API

    API --> AUTH
    API --> USER
    API --> WORK
    API --> JOURNAL
    API --> APPT
    API --> COM
    API --> NOTIF

    AUTH --> DB
    USER --> DB
    WORK --> DB
    JOURNAL --> DB
    APPT --> DB

    API <--> AIAPI
    AIAPI --> GRAPH
    GRAPH --> LLM
    GRAPH --> VOICE
    GRAPH --> REPORT

    AIAPI --> DB
    API --> REDIS
    REDIS --> JOBS
    JOBS --> FCM
    NOTIF --> FCM

    API <--> SOCKET
    COM <--> LIVE