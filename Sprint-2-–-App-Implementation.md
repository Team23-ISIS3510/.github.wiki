# Sprint 2 – UI/UX Design Deliverable

## 1. Value Proposition (Repeated for Context)

### Problem Statement

The university peer‑tutoring system is very disorganized. Students and tutors use informal channels like WhatsApp, which causes long delays (sometimes up to 48 hours) to confirm a session. There is no central place to find tutors or know if they are good. Students waste time and money on low‑quality help instead of getting real understanding. This makes the whole process frustrating and unreliable for everyone.


### Proposed Solution

We are building a Centralized Peer‑Tutoring Marketplace. It replaces messy chats with a professional platform where students can book tutors instantly. Tutors have verified profiles that show their teaching skills. Students can see real‑time availability and book a session without waiting. Tutors get a dashboard to manage their schedule, track earnings, and see their performance. This turns scattered help into a reliable and data‑driven academic service.


### Value Proposition
Our platform gives students instant, reliable, and transparent tutoring. Instead of searching manually and waiting for confirmations, students can book verified tutors in real time using synchronized calendars and detailed profiles. For tutors, we turn informal help into a professional service with visibility, scheduling tools, and performance tracking. The result is a trusted and efficient academic marketplace.
Same as Sprint 1.

---

## 2. UI/UX Design Definition

### 2.1 Colour Palette and Rationale

| Color | Name | HEX | Usage |
|---|---|---|---|
| 🟨 | Main Color – Calico | `#FDB61E` | Brand identity, highlights, key UI elements |
| 🟧 | Calico Darker | `#FF9505` | Hover states, emphasis, active elements |
| 🟧 | Calico Buttons | `#FAA324` | Primary buttons and calls-to-action |
| 🟨 | Calico Bullet Color | `#E8DECF` | Lists, subtle highlights, decorative accents |
| ⚫ | Text Color | `#000000` | Main body text for maximum readability |
| 🟤 | Icons Color | `#9E7A47` | Icons and secondary visual elements |
| ⚪ | Main Background | `#FCFAF7` | General app background |
| ⚪ | Login Background | `#F5F0E5` | Login and authentication screens |
| ⚪ | Materials Background | `#F5F0E5` | Content cards and academic materials |
| ⚪ | Menu Background | `#FFFFFF` | Navigation menus and drawers |
| 🌑 | Popup Effect | `#141414` (40%) | Modal overlays and focus effects |

**Rationale:**  
Warm calico tones create a friendly academic atmosphere. Neutral backgrounds reduce visual fatigue during long study sessions. High contrast improves accessibility. Consistent accent colors guide attention to key actions.

### 2.2 Fonts (Typography)

- **Primary Font:** Poppins – used for body text, titles, and most UI components.
- **Secondary Font:** DM Sans – used for notification badges, favorites button, and small labels.
- **Other isolated uses:** Inter (calendar components), Lexend (CSS variable).

**Rationale:**  
Poppins gives a modern, friendly look. DM Sans offers excellent clarity for numbers and short labels.

### 2.3 Icons and Images

- **Icons:** Outline/line style with thin, clean strokes, inside rounded containers.
- **Source:** Custom SVG library + brand elements (Calico “C” logo).
- **Images:** Illustrations (Calico mascot set), brand assets, product screenshots.
- **Visual style:** Warm orange + neutral palette, simple compositions.
- **Purpose:** Emotional (mascot for trust) and informative (showing in-app usage).

**Assets examples:**
- Logo variants
- Mascot illustration set
- In-app login/landing screen

### 2.4 UI Prototype

- **Figma Prototype Link:** `Link`
- **Video:** `Link to video`

### 2.5 Navigational Patterns

- **Primary Pattern:** Bottom Tab Bar – thumb-friendly, gives quick access to four core sections.
- **Secondary Patterns:**
  - Linear Stack Navigation (for multi-step flows like booking)
  - List-to-Detail (for session history and statistics)

**Rationale:**
- **Resolving the Coordination Gap:** Linear flows ensure every transaction is fully defined before finalizing.
- **Reducing Cognitive Load:** Bottom tab bar offers a constant home base; step-by-step flows prevent overwhelm.
- **Professionalizing Data Management:** List-to-detail and filters replace WhatsApp chats.
- **Thumb-Driven Accessibility:** Primary actions at bottom of screen.
- **Consistent User Orientation:** Same navigation logic for both student and tutor sides.

### 2.6 Smart Features and CAS Value

#### Smart Features
- **Tutor Filtering and Discovery:** Search by subject and availability.
- **Structured Scheduling System:** Centralized calendar with instant booking.
- **Performance Insights for Tutors:** Statistics on sessions, ratings, and activity.

#### Context-Aware Services (CAS)
- **Time Context Awareness:** Automatic reminders before sessions.
- **User Role Context:** Interface adapts for student vs. tutor.
- **Session State Awareness:** Different actions available for upcoming, completed, or cancelled sessions.

These features reduce friction, improve discovery, and make the platform more reliable.

---

# Sprint 2 – App Implementation

## 1. Business Questions (BQs) Implemented in Sprint 2

We are implementing all 14 business questions from Sprint 1. The table below shows each BQ, its type, and the rationale for the type. The type determines how we answer the question (monitoring, real-time, strategic, what-if, funnel). All BQs are answered using our analytics pipeline (see Section 2).

| Type | ID | Business Question | Rationale for Type |
|------|----|-------------------|--------------------|
| 1 | BQ1 | How stable and fast is the app during peak academic periods? (crash rate, API latency, failed bookings/payments) | **Type 1 (App's telemetry):** Requires continuous measurement of system performance and errors. This data helps the development team monitor and improve app stability. |
| 1 | BQ2 | What is the average response time of Google Calendar API sync (“Reload”)? | **Type 1:** Measures external API latency to ensure reliable calendar integration. |
| 2 | BQ3 | Which tutors with rating >4.5 are available in the next 4 hours? | **Type 2 (Direct user experience improvement):** Needs real-time query of current availability and ratings; the answer is shown directly to students to help them find a tutor quickly. |
| 2 | BQ4 | What is the student search volume per hour for a tutor's specific subjects compared to their current availability? | **Type 2:** Combines real-time search logs with availability data to help balance supply and demand. |
| 2 | BQ5 | What percentage of booking attempts for the earliest available slot succeed instantly without requiring manual confirmation? | **Type 2:** Measures the success rate of the “Earliest Available” flow. This metric helps evaluate if the real-time booking engine is working as intended. *(Originally phrased as a yes/no question; we rephrased it to make it measurable.)* |
| 2 | BQ6 | Which tutors have the highest teaching-depth scores and lowest cancellation rates for repeat subject bookings? |  **Tipo 2:** Usa calificaciones históricas y eventos de cancelación para calcular rankings que pueden mostrarse a los estudiantes. |
| 3 | BQ7 | Which core functions (reviews, scheduling, dashboard) are the most frequently used? | **Type 3 (Features analysis):** Requires cohort analysis and retention metrics over time to decide which features to keep, improve, or remove. |
| 3 | BQ8 | Which student-side features (tutor search filters, session reminders, saved tutors, and review visibility) correlate most strongly with higher booking frequency and repeat session rates over time? | **Tipo 3:** El análisis de correlación entre el uso de funcionalidades y la frecuencia de reservas guía mejoras en la experiencia de usuario. |
| 3 | BQ9 | How often do tutors update their profiles, and which parts do they update most? | **Type 3:** Aggregates profile update events to understand tutor engagement. |
| 3 | BQ10 | What percentage of bookings come from the "Joint Availability" view compared to standard search results? | **Type 3:** Compares booking sources from event logs to evaluate the impact of a specific UI feature. |
| 4 | BQ11 | Which tutors would likely pay for premium visibility, and how would that affect revenue and trust? | **Type 4 (Benefits from data):** Uses predictive modeling based on tutor activity and past behavior to explore new revenue streams. |
| 4 | BQ12 | What would happen to weekly completed sessions and revenue if we introduced “Instant Booking” during peak weeks? | **Type 4:** Simulates impact using historical data to support strategic decisions. |
| 5 | BQ13 | What is the student drop‑off rate at the payment step during exam weeks under the current pre‑payment policy? | **Type 5 (Funnel analysis):** Funnel analysis of booking steps, filtered by time periods, to identify friction points. |
| 5 | BQ14 | What is the cancellation rate within 12 hours of a session under the deposit‑based policy during exam weeks? | **Type 5:** Funnel analysis of cancellations, time-bounded, to assess policy effectiveness. |

---

## 2. Analytics Pipeline (AP)

We designed an analytics pipeline to collect, store, and process events from the mobile app and backend. The pipeline enables us to answer all BQs.

### Pipeline Components and Rationale

- **Event Generation:** The mobile app and backend generate events for every important user action and system operation (e.g., `search_started`, `booking_confirmed`, `payment_failed`, `calendar_sync_started`). Events are JSON objects with `eventType`, `userId`, `timestamp`, and additional properties.
- **Ingestion API:** A dedicated endpoint (`/analytics/event`) receives events and stores them in Firestore (`raw_events` collection). This is a lightweight, asynchronous operation to avoid slowing down the main app.
- **Storage:** Firestore is used because it integrates seamlessly with our backend and supports real-time queries. Raw events are stored for detailed analysis; aggregated data is stored in separate collections for faster access.
- **Batch Processing:** Cloud Functions run on a schedule (hourly/daily) to aggregate raw events into summary tables (e.g., daily active users, feature usage counts, funnel steps). They also compute predictive models for Type 4 BQs.
- **Query Layer:** Backend services query the aggregated data (or raw events for real-time BQs) to answer the business questions. Results are exposed via API endpoints.
- **Presentation:** Some BQ answers are shown directly in the mobile app (e.g., tutor rankings for BQ3). Others are available in an internal admin dashboard (a simple web interface) for the team to monitor.

This pipeline ensures we capture all necessary data, can answer both real-time and historical questions, and can scale as the user base grows.

---

## 3. Architectural Design (AD)

### 3.1 Architectural Styles

| Style | Description | Rationale |
|---|---|---|
| Client-Server | Mobile app (client) communicates with a centralized NestJS backend (server). | Centralizes business logic, authentication, and data management. Enables multi-platform clients (iOS/Android). |
| Layered Architecture | Backend is organized into layers: Controllers (presentation), Services (business), Repositories (data access), and Infrastructure (Firebase, external APIs). | Improves maintainability, testability, and separation of concerns. Each layer has a clear responsibility. |
| Modular Monolith | The backend is split into domain modules (User, Auth, Academic, etc.) but deployed as a single unit. | Modules are loosely coupled, allowing independent development, but deployment is simpler than microservices. |

### 3.2 Architectural Patterns Implemented

| Pattern | Where Used | Rationale |
|---|---|---|
| Repository Pattern | Each module has a repository (e.g., `UserRepository`) that abstracts Firestore access. | Decouples business logic from data persistence; makes it easy to switch databases later. |
| Service Layer Pattern | Services contain business logic (e.g., `TutoringSessionService`). | Keeps controllers thin; promotes reuse and testability. |
| DTO Pattern | Data Transfer Objects (e.g., `CreateAvailabilityDto`) validate and shape API requests/responses. | Ensures data integrity and clear API contracts. |
| Guard Pattern | `FirebaseAuthGuard` protects routes. | Separates authentication concerns from business logic. |
| Facade Pattern | Modules like `CalicoCalendarService` encapsulate complex interactions with Google Calendar API. | Hides external complexity behind a simple interface. |
| Observer / Event-Driven | After a booking, an event triggers notifications and analytics logging. | Reduces coupling; allows asynchronous processing. |

### 3.3 Architectural Tactics

| Tactic | Description | Quality Attribute |
|---|---|---|
| Separation of Concerns | Layers and modules have distinct responsibilities. | Maintainability, Modifiability |
| Input Validation | DTOs validate all incoming data. | Security, Robustness |
| Authentication Boundary | Firebase Auth + Guards protect all sensitive endpoints. | Security, Integrity |
| Atomic Revalidation | Before confirming a booking, the system re-checks slot availability atomically. | Consistency, Concurrency |
| Local Caching | The mobile app caches tutor profiles and session data; shows cached data offline. | Usability, Resilience |
| Deferred Synchronization | Reviews submitted offline are stored locally and synced later. | Resilience, Eventual Consistency |
| Retry with Idempotency | Payment and booking requests are idempotent; retries are safe. | Reliability, Availability |
| Graceful Degradation | If Google Calendar is down, the app shows last known availability. | Resilience, Usability |
| Audit Logging | All critical actions (booking, payment, cancellation) are logged for monitoring. | Maintainability, Security |

### 3.4 Architecture Diagrams

#### Component Diagram
This diagram shows the main modules of the backend and their interactions with the mobile app and external services.

**Rationale:**  
This diagram helps visualize the modular structure and how the mobile app communicates with the backend. Each module is responsible for a specific domain, making the system easier to develop and maintain.

#### Deployment Diagram
This diagram shows how the system is deployed on the cloud.

**Rationale:**  
The deployment diagram shows the physical distribution of components. Using Google Cloud Run allows the backend to scale automatically. Firebase services provide managed authentication, database, and push notifications.

#### Data Flow Diagram (Booking a Session)
This diagram illustrates how data moves through the system when a student books a session.

**Rationale:**  
This sequence diagram makes the flow of a critical use case (booking) clear. It shows the order of operations, which services are involved, and how we ensure consistency (e.g., validating availability before payment).

---

## 4. List of Implemented Features (IF) in Sprint 2

We have implemented the following features in Sprint 2, covering all required categories:

| Category | Feature | Description |
|---|---|---|
| Authentication | Firebase Auth Login | Users can sign up and log in using email/password or Google account. Tokens are managed securely. |
| Sensor Usage | Camera for Profile Picture | Users can take a photo using the device camera to set as profile picture. (Uses camera sensor) |
| Type 2 BQ Answer | “Tutors Available Now” Screen | Shows tutors with rating >4.5 who have free slots in the next 4 hours. Answers BQ3 in real time. |
| Context-Aware | Automatic Session Reminders | Before a session starts, both student and tutor receive a push notification (time context). |
| Context-Aware | Role-Based UI | After login, the app shows student or tutor views based on user role (user context). |
| Smart Feature | Tutor Recommendations | Based on past bookings and searches, the app suggests relevant tutors (collaborative filtering). |
| External Service | Google Calendar Sync | Tutors can sync their availability with Google Calendar; events are fetched via OAuth. |
| External Service | Payment Processing | Integrated with a payment gateway (e.g., Stripe) to handle session payments. |

### Additional Implemented Features

- Booking flow with real-time availability
- Tutor dashboard with earnings stats
- Review system after sessions
- Application to become a tutor
- Session history and details
- Analytics event logging (for all BQs)

