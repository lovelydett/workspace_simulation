# Project README: Immersive French Learning Environment — Personal Workspace Simulation

## 1. Project Vision & Overview

This document outlines the requirements for a **personal, single-user** web application designed to teach professional French through immersive workplace simulation. The project, referred to as "Workspace Simulation," simulates the daily working life of an IT engineer at a fictitious French investment bank.

The core concept is to abandon traditional language learning methods (grammar drills, vocabulary lists, exercises) in favor of full immersion. The user — the sole operator of this application — is onboarded as a new Infrastructure Software/Hardware Engineer at the simulated bank and learns French by performing realistic job tasks: reading and answering emails, replying to colleagues in chat, resolving tickets, and reacting to a continuous stream of simulated work events.

**This is a personal learning tool built for one user.** Every "colleague," "manager," "ticket reporter," and "system alert" is simulated. There are no real people on the other end, no multi-user support, and no shared environment. The entire simulation exists solely to serve the user's own learning.

## 2. Core Objectives

- **Primary Objective:** Provide an immersive French learning experience that prepares the user to work effectively as an IT engineer in a French-speaking corporate environment.
- **Secondary Objective:** Equip the user with domain-specific French vocabulary, expressions, and collaboration patterns relevant to the financial technology sector (investment banking IT).
- **Tertiary Objective:** Simulate the pressures and workflows of a real IT role — managing communications across multiple channels and responding to time-sensitive events — so that the language is learned in context, under realistic conditions.

## 3. Target User

This application has exactly one user: **the project owner.**

- **Role (simulated):** Infrastructure Software/Hardware Engineer at a large, fictitious investment bank.
- **Real-world goal:** To be able to work in French as an infrastructure engineer at a large investment bank in France.
- **Learning style:** Prefers experiential, contextual, and immersive learning over academic study.
- **Usage pattern:** Personal use, run locally by the user, on their own machine, at their own pace.

No user accounts, registration, roles, permissions, or profile management are required beyond a single local profile.

## 4. Key Features & Functional Requirements

### 4.1. Simulated Office Suite (The "Workspace")

The UI replicates a modern, integrated office collaboration platform (similar to Lark, Microsoft Teams, or Slack). **The entire UI chrome — buttons, menus, labels, and navigation — is in French** to maximize immersion; the glossary and translation assistant (Section 4.3) act as the safety net.

**Stage-1 scope:** text-only interaction, focusing on three modules first — **chat/group-chat, email, and tickets**. No audio, video, or voice. Calendar & task management (4.1.4) is a supporting module that may be simplified or deferred in stage 1.

- **4.1.1. Chat Client**
    - **Direct Messages (1:1):** Simulated colleagues initiate private chats for casual or focused discussions. Language register: informal and conversational (e.g., "tu," slang, abbreviations).
    - **Group Chats:** Simulated project teams and departments hold group chats for announcements, quick questions, and collaborative problem-solving. Language register: mixed casual and semi-formal.
    - **Channels:** Topic-based channels (e.g., `#infra-alertes`, `#equipe-reseau`, `#machine-a-cafe`).

- **4.1.2. Email Client**
    - A full-featured email interface for formal communication.
    - Simulated colleagues, managers, and external partners send emails. Language register: formal and professional (e.g., "vous," formal salutations, structured paragraphs).
    - The user reads, replies to, and follows up on emails as part of their tasks.

- **4.1.3. Ticket Management System**
    - A system for receiving and managing IT support tickets and project tasks (simulating tools like Jira or ServiceNow).
    - Tickets are raised by simulated users, describing technical issues in French.
    - The user reads the ticket, updates its status, and communicates with the (simulated) reporter via comments or linked chat messages.

- **4.1.4. Calendar & Task Management**
    - A calendar showing upcoming simulated meetings, deadlines, and events.
    - A to-do list populated by tasks generated from emails, chats, and tickets.

### 4.2. The Event Simulation Engine

This is the core backend component that drives the simulation for the single user.

- **4.2.1. Timeline Simulation:** The engine operates on a simulated timeline, advancing at an accelerated pace (e.g., one simulated day per one or two real hours), with configurable speed and pausability. Events trigger based on this timeline. The user's **first day runs at a slower, near real-time pace** so onboarding content can be absorbed; later days may accelerate.
- **4.2.2. Event Generation:** The engine generates a continuous stream of events requiring the user's attention:
    - **New Emails:** A request from a manager, an HR notification, a report from a monitoring system.
    - **Chat Messages:** A colleague asking for help, a team member posting an update in a group chat.
    - **New Tickets:** A user reporting a server issue, a task assigned by a project manager.
    - **System Alerts:** Simulated alerts from monitoring tools (e.g., "High CPU usage on server-01").
- **4.2.3. Base State vs. Generated Events:**
    - **Base State (Origin):** The initial world — organization, personas, projects, and a full Day-1 state (pre-existing emails, chat history, tickets, calendar) — is pre-authored in abundance and persisted as the **origin** of the timeline. This is what the user sees on first login.
    - **Post-Kickoff Events:** After the user starts the simulation, all **new** events (incoming emails, chat messages, tickets, alerts) are generated dynamically by an **LLM**, grounded in the current scenario context, personas, and projects. The LLM provider and API key are configurable (the key will be supplied later).
    - Because there is only one user, generated content can be tailored directly to the user's current level and recent mistakes.
- **4.2.4. Asynchronous Execution:** The backend runs background jobs/goroutines to advance the timeline and schedule events so the user's interface remains responsive and events arrive "on their own," as in a real workplace.
- **4.2.5. Event Triggers & Dependencies:** The engine supports chained events. For example:
    - Replying to a specific email may trigger a follow-up chat message from the sender.
    - Resolving a ticket may close the associated to-do item and trigger a "thank you" message.
    - Ignoring a critical alert for too long may escalate to an urgent direct message from a "manager."
- **4.2.6. Pause / Resume / Reset:** Since this is a personal tool, the user must be able to pause the simulation, resume it later, fast-forward, or reset the scenario state at will.

### 4.3. Learning & Language Feedback System

Immersion is the primary method; a subtle support layer is provided.

- **4.3.1. Integrated Glossary:** Hover-over or select-to-translate for any word in the simulation, showing English translation and definition. Pre-populated with common financial and IT terms.
- **4.3.2. "Translation Assistant":** Compose a message in English and receive a suggested, context-aware French translation. Intended as a training wheel to build confidence.
- **4.3.3. Interaction Logging & Review:** All user interactions (messages sent, emails replied, tickets updated) are logged locally so the user can review their own French over time.

### 4.4. The Simulated World — Base State (Origin)

The world must feel lived-in from the very first login. The base state is pre-authored and persisted as the origin of the timeline.

- **4.4.1. Company:** A fictitious French investment bank (placeholder name, e.g., "Banque Artois"). The user works in its Global Markets technology division.
- **4.4.2. Organization Structure:**
    - The user belongs to the **Equity Trading department** (~22 people), which owns the technology supporting the bank's equities trading business.
    - Within it, the user joins the **Infrastructure sub-team** (5 people including the user), responsible for the servers, network, and hardware underpinning the trading systems.
- **4.4.3. The User's Immediate Team (5 people):**
    - **Team Lead** (the user's "leader"): manages the infrastructure team, assigns work, reviews deliverables.
    - **Senior Engineer** (the user's "mentor"): an experienced colleague who guides the new joiner day-to-day.
    - **Two peer engineers:** fellow infrastructure engineers the user collaborates with closely.
    - **The User:** onboarded as an **Associate Infrastructure Engineer**, a new joiner.
- **4.4.4. Personas:** Every colleague is a generated persona with a name, title, seniority, personality traits, and a consistent communication style (formal in email, casual in chat). The broader department includes managers, traders, quants, support staff, HR, and external partners/vendors.
- **4.4.5. Ongoing Projects (already active at Day 1):** The department has multiple projects underway, each with an owner, deadline, linked tickets, and a dedicated channel — e.g., a trading network migration, a market-data server upgrade, a monitoring platform rollout, and a security patching campaign.
- **4.4.6. Day-1 State (what the user sees on first login):**
    - Welcome/onboarding emails (HR, IT, the team lead).
    - A pending IT access-provisioning ticket for the new joiner.
    - Welcome messages from the mentor and team lead in chat, plus pre-existing group-chat history so channels feel active.
    - An existing backlog of open tickets and a calendar of onboarding meetings.

## 5. Technical Requirements & Architecture

- **Platform:** Web-based application, run locally by the single user.
- **Deployment:** Local-first. Runs on the user's own machine via a single command. No cloud hosting, no multi-tenancy.
- **Backend:** **Go (Golang)** hosting the simulation engine, the timeline/event scheduler, LLM integration, and the HTTP API.
- **Frontend:** **React** single-page application (SPA), built and served by the Go backend as static assets. The frontend and backend are cleanly segregated: the SPA calls backend REST/JSON APIs to send commands and retrieve state.
- **Real-time Updates:** The frontend receives pushed events (new messages, emails, tickets, alerts) via **WebSockets or Server-Sent Events (SSE)**. Since it's a single user on localhost, an in-process event bus is sufficient.
- **Database:** A local embedded database (e.g., **SQLite**) or file-based storage (JSON) for simulation state, event queues, message history, personas, and the persisted base state. No external database server required.
- **LLM Integration:** A configurable, pluggable LLM client used to generate post-kickoff events. Provider and API key are set via local configuration; the simulation must run even if the LLM is unavailable (with graceful degradation).
- **Authentication:** None required beyond an optional local passcode, if the user wants one.

## 6. Non-Functional Requirements

- **Realism:** Language, company culture, and technical scenarios must be as authentic as possible — formal email register vs. casual chat register, realistic investment-banking IT vocabulary, plausible incidents and requests.
- **Full French Immersion:** The entire UI (buttons, menus, labels) is in French, not just the simulated content. The glossary and translation assistant serve as the safety net when the user is stuck.
- **Engagement:** The simulated workflow should create a sense of responsibility and purpose that motivates learning.
- **Usability:** The UI should feel like a tool the user already knows (Slack/Teams/Outlook-style), minimizing friction so attention stays on the French.
- **Pace Control:** The user must be able to slow down, pause, or reset the simulation at any time — this is a study tool, not a job.
- **Cost & Simplicity:** Should run locally with minimal setup and low running cost (no paid infrastructure). LLM usage is configurable and optional.

## 7. Assumptions & Constraints

- **Single user only.** No multi-user support, no accounts, no collaboration between real people.
- **All participants are simulated.** Every colleague, manager, and reporter is a generated persona.
- **Personal, non-commercial use.** No need for analytics, billing, or admin panels.
- **Language scope:** French (target) with English support for glossaries and the translation assistant. Other languages are out of scope unless the user chooses to extend it later.
- **Stage-1 scope:** Text-only interactions. Audio, video, and voice are out of scope for the first stage.

## 8. Future Scope

Potential extensions for the user's own benefit (all still single-user):

- **Voice & Video Simulation:** Simulated voice calls or "meetings" for speaking and listening practice.
- **Advanced Feedback:** AI-assisted analysis of the user's written French, with notes on grammar, tone, and register.
- **Expanded Scenario Library:** New scenarios such as a network outage, a security incident, or a major software deployment.
- **Spaced Repetition:** Automatically resurface vocabulary and phrases the user struggled with in earlier interactions.
- **Additional Languages / Roles:** Adapt the platform for another language or a different professional role, if desired.

---

This document defines a focused, single-user, locally-run immersive learning tool: the entire "company" is simulated for one person, and every feature exists to serve that person's own path toward working in French as an investment-banking IT engineer.
