# Sprint 2 – App Implementation

## 1. Business Questions (BQs) Implemented in Sprint 2

We are implementing 4 business questions (Type 2) from Sprint 1. The table below shows each BQ, its type, and the rationale for the type. The type determines how we answer the question (monitoring, real-time, strategic, what-if, funnel). All BQs are answered using our analytics pipeline (see Section 2).

| ID | Business Question | Rationale for Type | Responsable |
|----|-------------------|--------------------|-------------|
| BQ3 | Which tutors with rating >4.5 are available in the next 4 hours? | **Type 2 (Direct user experience improvement):** Needs real-time query of current availability and ratings; the answer is shown directly to students to help them find a tutor quickly. | Nikol Katherin rodriguez Ortiz |
| BQ4 | What is the student search volume per hour for a tutor's specific subjects compared to their current availability? | **Type 2:** Combines real-time search logs with availability data to help balance supply and demand. |  |
| BQ5 | For a student searching for help right now, can they book the earliest slot within the next few hours without any back-and-forth? | **Type 2:** Measures the success rate of the “Earliest Available” flow. This metric helps evaluate if the real-time booking engine is working as intended. *(Originally phrased as a yes/no question; we rephrased it to make it measurable.)* | Maria Lucia Benavides Domínguez |
| BQ6 | Which tutors have the highest teaching-depth scores and lowest cancellation rates for repeat subject bookings? |  **Type 2:** It identifies high-performing, reliable patterns in tutor behavior to improve the UX, allowing the platform to proactively surface the best matches for students and reduce the friction of finding a quality tutor. | Daniel Camilo Quimbay Velásquez |


---

## 2. Analytics Pipeline (AP)

We designed an analytics pipeline to collect, store, and process events from the mobile app and backend. The pipeline enables us to answer all BQs.

### Pipeline Components and Rationale


---

## 3. Architectural Design (AD)

### 3.1 Architectural Styles

| Style | Description | Rationale | Responsable |
|---|---|---|---|
| Client-Server | Mobile app (client) communicates with a centralized NestJS backend (server). | Centralizes business logic, authentication, and data management. Enables multi-platform clients (iOS/Android). | -|
| Layered Architecture | Backend is organized into layers: Controllers (presentation), Services (business), Repositories (data access), and Infrastructure (Firebase, external APIs). | Improves maintainability, testability, and separation of concerns. Each layer has a clear responsibility. | - |
| Modular Monolith | The backend is split into domain modules (User, Auth, Academic, etc.) but deployed as a single unit. | Modules are loosely coupled, allowing independent development, but deployment is simpler than microservices. | - |

### 3.2 Architectural Patterns Implemented

| Pattern | Where Used | Rationale | Responsable |
|---|---|---|---|
| **MVVM (Model-View-ViewModel)** | Used in **Kotlin** (Jetpack Compose) and **Flutter** (Bloc/Provider). | Separates the UI from the business logic. In the student app, the ViewModel maintains the booking state even during rotation or network loss, preventing the confirmation void. | - |
| **Repository Pattern** | Acts as the single source of truth within each app. In the flutter App, we encapsulate the data access with abstract interfaces so the app doesn't talk directly with the HTTP client.  | It mediates between local cache and Firebase. This is critical for solving the lie-fi connectivity problem, ensuring a student can still see their subjects list even without a perfect signal. In the flutter app, the controller receives a Repository it has no knowledge of HTTP, JSON, or the NestJS backend.| Flutter |
| **Observer Pattern** | In the Flutter App, the controller holds state and notifies registered listeners whenever the state changes. The screen reacts to those notifications without being explicitly called.|Flutter's ChangeNotifier is a direct implementation of the Gang of Four Observer pattern. The screen and controller are decoupled — the controller never imports or calls back into the screen.| Flutter |
| **Composite Pattern** |In the Flutter App, the UI is broken into small, focused, reusable widgets rather than one large build method.|This is the Composite pattern from GoF and the basis of Flutter's own widget architecture. It also enforces a dependency rule: core/ never imports from features/, keeping the foundation stable.| Flutter |
| Service Layer Pattern | Services contain business logic (e.g., `TutoringSessionService`). | Keeps controllers thin; promotes reuse and testability. |
| DTO Pattern | Data Transfer Objects (e.g., `CreateAvailabilityDto`) validate and shape API requests/responses. | Ensures data integrity and clear API contracts. | - |
| Guard Pattern | `FirebaseAuthGuard` protects routes. | Separates authentication concerns from business logic. | - |
| Facade Pattern | Modules like `CalicoCalendarService` encapsulate complex interactions with Google Calendar API. | Hides external complexity behind a simple interface. | - |

### 3.3 Architectural Tactics

| Tactic | Description | Quality Attribute | Reponsable |
|---|---|---|---|
| Separation of Concerns | Layers and modules have distinct responsibilities. | Maintainability, Modifiability | - |
| Input Validation | DTOs validate all incoming data. | Security, Robustness | - |
| Authentication Boundary | Firebase Auth + Guards protect all sensitive endpoints. | Security, Integrity | - |
| Retry with Idempotency | Payment and booking requests are idempotent; retries are safe. | Reliability, Availability | - |
| Graceful Degradation | If Google Calendar is down, the app shows last known availability. | Resilience, Usability | - |
| Audit Logging | All critical actions (booking, payment, cancellation) are logged for monitoring. | Maintainability, Security | - |

### 3.4 Architecture Diagrams

#### Component Diagram

<img alt="ContextCanva" src="https://github.com/Team23-ISIS3510/.github/blob/main/Sprint%202/Component%20Diagram.png" />


This diagram shows the main modules of the backend and their interactions with the mobile app and external services.

**Rationale:**  
This diagram helps visualize the modular structure and how the mobile app communicates with the backend. Each module is responsible for a specific domain, making the system easier to develop and maintain.

#### Deployment Diagram

<img alt="ContextCanva" src="https://github.com/Team23-ISIS3510/.github/blob/main/Sprint%202/Deployment%20Diagram.png" />

This diagram shows how the system is deployed on the cloud.

**Rationale:**  
The deployment diagram shows the physical distribution of components. Using Google Cloud Run allows the backend to scale automatically. Firebase services provide managed authentication, database, and push notifications.

#### Data Flow Diagram (Booking a Session)

<img src="https://github.com/Team23-ISIS3510/.github/blob/main/Sprint%202/Data%20Flow%20Diagram%20(Booking%20a%20Session).png" />

This diagram illustrates how data moves through the system when a student books a session.

**Rationale:**  
This sequence diagram makes the flow of a critical use case (booking) clear. It shows the order of operations, which services are involved, and how we ensure consistency (e.g., validating availability before payment).

---

## 4. List of Implemented Features (IF) in Sprint 2

We have implemented the following features in Sprint 2, covering all required categories:


Category | Feature | Description | Responsable Flutter | Responsable Kotlin
-- | -- | -- | -- | --
Authentication | Firebase Auth Login | Users can sign up and log in using email/password or Google account. Tokens are managed securely. | Yes | Yes
Type 2 BQ Answer | “Tutors Available Now” Screen | Shows tutors with rating >4.5 who have free slots in the next 4 hours. Answers BQ3 in real time. | NA | Yes
Type 2 BQ Answer | (Empty) | (No feature defined) | NA | NA
Context-Aware | Automatic Session Reminders | Before a session starts, both student and tutor receive a push notification (time context). | Yes | Yes
Context-Aware | Role-Based UI | After login, the app shows student or tutor views based on user role (user context). | Yes | Yes
Smart Feature | Tutor Recommendations | Based on past bookings and searches, the app suggests relevant tutors (collaborative filtering). | NA | Yes
Smart Feature | (Empty) | (No feature defined) | NA | NA
External Service | Google Calendar Sync | Tutors can sync their availability with Google Calendar; events are fetched via OAuth. | NA | Yes
External Service | Backend Sync | Sync app data with backend services and APIs. | Yes | Yes


