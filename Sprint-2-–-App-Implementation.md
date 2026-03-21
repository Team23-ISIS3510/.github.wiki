# Sprint 2 – App Implementation

## General Information
- **Sprint:** Sprint 2 – App implementation
- **Team Members:**  
    * Daniel Camilo Quimbay Velasquez [d.quimbay@uniandes.edu.co](mailto:d.quimbay@uniandes.edu.co)
    * Nikol Katherine Rodriguez Ortiz [nk.rodriguez@uniandes.edu.co](mailto:nk.rodriguez@uniandes.edu.co)
    * Paola Catherine Jimenez Jaque [p.jimenezj@uniandes.edu.co](mailto:p.jimenezj@uniandes.edu.co)
    * Maria Lucia Benavides Domínguez [m.benavidesd@uniandes.edu.co](mailto:m.benavidesd@uniandes.edu.co) 


---

## 1. Problem, Solution, Revenue Model, and Value Proposition

### 1.1 Problem Description
The university peer-tutoring ecosystem is currently paralyzed by structural disorganization, relying on informal, decentralized channels like WhatsApp that create a significant "coordination and discovery gap". This fragmentation forces students into a 48-hour confirmation void while preventing qualified tutors from efficiently broadcasting their availability to those in need. Because there is no centralized platform for academic transparency, students are forced into a "quality gamble", risking time and money on superficial assistance rather than the deep foundational understanding required for long-term success. Ultimately, this lack of a formal marketplace transforms what should be a simple academic exchange into a frustrating, inefficient, and unreliable process for both parties.


### 1.2 Proposed Solution
Our solution is a Centralized Peer-Tutoring Marketplace that replaces informal negotiation with a professionalized, dual-sided ecosystem built on a synchronous booking engine and verified academic transparency. By centralizing the tutor-student connection, the platform allows students to move instantly from "academic crisis" to a confirmed session via real-time scheduling and verified tutor profiles that emphasize teaching depth. Simultaneously, the platform empowers tutors by providing a professional management dashboard to track performance, earnings, and availability, effectively transforming fragmented peer-help into a reliable, scalable, and data-driven academic economy.

You can find here the diferent parts of our apps
- [Flutter Application](https://github.com/Team23-ISIS3510/calico-mobile-flutter)
- [Kotlin Application](https://github.com/Team23-ISIS3510/calico-mobile-kotlin)
- [Backend for both](https://github.com/Team23-ISIS3510/backend)
- [Analytics Pipelines](https://github.com/Team23-ISIS3510/backend/tree/dev/src/modules/analytics) Its inside our backend!


## 1. Business Questions (BQs) Implemented in Sprint 2

We are implementing 4 business questions (Type 2) from Sprint 1. The table below shows each BQ, its type, and the rationale for the type. The type determines how we answer the question (monitoring, real-time, strategic, what-if, funnel). All BQs are answered using our analytics pipeline (see Section 2).

| ID | Business Question | Rationale for Type | Responsable |
|----|-------------------|--------------------|-------------|
| BQ3 | Which tutors with rating >4.5 are available in the next 4 hours? | **Type 2 (Direct user experience improvement):** Needs real-time query of current availability and ratings; the answer is shown directly to students to help them find a tutor quickly. | Maria Lucia Benavides Domínguez |
| BQ4 | What is the student search volume per hour for a tutor's specific subjects compared to their current availability? | **Type 2:** Combines real-time search logs with availability data to help balance supply and demand. | Nikol Katherin Rodriguez Ortiz |
| BQ5 | What percentage of booking attempts for the earliest available slot succeed instantly without requiring manual confirmation? | **Type 2:** Measures the success rate of the “Earliest Available” flow. This metric helps evaluate if the real-time booking engine is working as intended. |  |
| BQ6 | Which tutors have the highest teaching-depth scores and lowest cancellation rates for repeat subject bookings? |  **Type 2:** It identifies high-performing, reliable patterns in tutor behavior to improve the UX, allowing the platform to proactively surface the best matches for students and reduce the friction of finding a quality tutor. | Daniel Camilo Quimbay Velásquez |


---

## 2. Analytics Pipeline (AP)

We designed an analytics pipeline to collect, store, and process events from the mobile app and backend. The pipeline enables us to answer all BQs.


### BQ3 – Available High-Rated Tutors (Next 4 Hours)

#### Business Question
Which tutors with a rating greater than 4.5 are available for a session within the next 4 hours?

#### Type of BQ
This is a **Type 2 Business Question (Analytical)** because it requires:

- Real-time + near-future filtering (time-window constraint)
- Multi-stage filtering (course, rating, availability)
- Derived operational metrics (next available slot, available slots count)
- Combination of database queries and in-memory processing

#### How the Question is Answered

The system computes a filtered and ranked list of tutors based on availability and quality.

**Core Logic**

- Filter tutors by subject (course)
- Filter tutors by rating (> 4.5)
- Identify availability within the next 4 hours
- Rank tutors by quality and immediacy

**Processing Steps**

1. **Course Filter (Firestore query)**
   - Retrieve tutors associated with the requested course
   - Output: raw tutor documents

2. **Rating Filter (in-memory)**
   - Keep only tutors where `rating > 4.5`
   - Output: candidate tutors

3. **Availability Filter (parallel queries)**
   - Query availability collection for each tutor
   - Filter slots:
     - Start time within next 4 hours
     - Slot is active
   - Output: active slots per tutor

4. **Aggregation & Sorting**
   - Sort slots by `startDateTime` → extract earliest (`nextSlot`)
   - Count total available slots → `availableSlotsCount`
   - Sort tutors by:
     - Rating (DESC)
     - Earliest availability

**Derived Metrics**

- **Next Available Slot**  
  = Earliest available session within the time window

- **Available Slots Count**  
  = Number of valid slots within the next 4 hours

#### Architectural Location

This BQ is implemented in the backend under:

**analytics → availableTutors (BQ3)**

It resides in the analytics layer and combines **Firestore querying + in-memory transformation**.

#### Role in the Analytics Pipeline

BQ3 acts as a **hybrid filtering and aggregation component**:

- Consumes raw data (Users, Availability)
- Applies multi-step filtering (course, rating, time window)
- Produces ranked, enriched tutor objects
- Prepares data for immediate frontend consumption

#### Visualization Justification

This BQ is included in the application UI because:

- It powers a **real-time tutor discovery feature**
- The output is directly consumed by a **carousel component**
- It requires **low latency**, making backend aggregation essential

#### Business Value

This analysis enables:

- Fast discovery of high-quality tutors
- Reduced student decision time
- Increased booking conversion rates
- Better utilization of high-performing tutors


#### Rationale

The pipeline follows a **Bronze → Silver → Gold architecture**:

- **Bronze Layer**
  - Raw collections:
    - Users
    - Availability

- **Silver Layer**
  - Stepwise filtering:
    - Course filtering (DB level)
    - Rating filtering (in-memory)
    - Availability filtering (parallel queries)
  - Produces structured intermediate data (active slots per tutor)

- **Gold Layer**
  - Final transformations:
    - **AGGREGATE**: slot sorting, counting
    - **SHAPE**: tutor object with enriched fields
    - **WRAP**: query metadata (filters, counts)
    - **SERVE**: API endpoint  
      `GET /analytics/available-tutors?course=X`

This layered design ensures **clear separation between querying, computation, and delivery**, while maintaining consistency with the analytics architecture.

---

### Smart Feature Flutter – Personalized “Go-To Tutor” Recommendation

#### Purpose
This feature provides a **personalized recommendation** by identifying the tutor a student trusts most and checking their availability.

#### Processing Logic

1. **History Aggregation**
   - Group tutoring sessions by:
     - Student
     - Course
     - Tutor
   - Compute:
     - `bookingCount` per tutor

2. **Ranking**
   - Sort tutors by `bookingCount DESC`
   - Select top tutor per course  
   → “Most trusted tutor”

3. **Availability Check**
   - Query availability for selected tutor
   - Retrieve:
     - Next available slot
     - Total available slots

#### Business Value

- Delivers a **highly personalized experience**
- Reduces friction in repeat bookings
- Increases retention and session frequency
- Surfaces insights not visible in standard UI flows


### Diagram for BQ3 and Smart feature Flutter
<img width="1981" height="512" alt="Context Canvas-Medallion drawio" src="https://github.com/user-attachments/assets/d58bd516-f08b-4479-a786-c60fa5d7662c" />

### BQ4 – Tutor Occupancy Justification

#### Business Question
**What is the student search volume per hour for a tutor's specific subjects compared to their current availability?**


#### Type of BQ
This is a **Type 2 Business Question (Analytical)** because it requires:
- Historical data processing (last 2 years)
- Aggregations (total hours, session counts)
- Derived metrics (occupancy rate, sessions per hour)


#### How the Question is Answered
The system computes two main metrics:

- **Occupancy Rate (%)** = (Total session hours / Total available hours) × 100  
- **Sessions per Hour** = Total sessions / Total available hours  

Process:
1. Retrieve all tutor sessions within the last 2 years  
2. Filter valid sessions (with scheduled date)  
3. Group sessions by subject  
4. Retrieve tutor availability in the same period  
5. Compute global metrics  
6. Split data into high-demand and normal periods  
7. Compute metrics for each period  



#### Architectural Location
This BQ is implemented in the backend under:

analytics → tutorOccupancy (occupancyTutor)

It is part of the analytics layer and consumes raw data (sessions and availability) to produce aggregated metrics.



#### Role in the Analytics Pipeline
BQ4 acts as a transformation component in the analytics pipeline:
- Processes raw data
- Generates business metrics
- Performs time-based segmentation (high vs normal demand)



#### Visualization Justification
This BQ is **not included in the analytics visualization layer** because:
- It is a **Type 2 BQ already consumed directly by the mobile application (Kotlin)**
- The visualization is handled in the frontend as part of a smart feature
- It fulfills the requirement of answering analytical questions within the app interface



#### Business Value
This analysis enables:
- Identification of underutilized or overloaded tutors  
- Understanding demand patterns  
- Better session allocation decisions  


#### Analytics Pipeline Diagram (BQ4)

<img src="https://github.com/Team23-ISIS3510/.github/blob/main/Sprint%202/Context%20Canvas-BQ4.drawio.png" />

**Rationale:**  
The diagram structures the occupancy calculation (BQ4) into three logical layers—Bronze, Silver, and Gold—to clearly separate data sources, processing steps, and final output. Bronze defines the raw input collections (Sessions and Availability), Silver decomposes the transformation into sequential stages (grouping, summing, splitting by demand periods, and in‑memory aggregation), and Gold encapsulates the final data contracts (Aggregate, SHAPE, WRAP, SERVE) that the frontend consumes. This layered architecture ensures maintainability, separates concerns, and aligns with the existing analytics pattern used in the application.

---
## 3. Architectural Design (AD)

### 3.1 Backend Architecture

#### 3.1.1 Architectural Styles

| Style | Description | Rationale |
|-------|-------------|-----------|
| Client‑Server | Mobile apps (clients) communicate with a centralized NestJS backend (server). | Centralizes business logic, authentication, and data management. Enables multi‑platform clients (iOS/Android). |
| Layered Architecture | Backend is organized into layers: Controllers (presentation), Services (business), Repositories (data access), and Infrastructure (Firebase, external APIs). | Improves maintainability, testability, and separation of concerns. Each layer has a clear responsibility. |
| Modular Monolith | The backend is split into domain modules (User, Auth, Academic, etc.) but deployed as a single unit. | Modules are loosely coupled, allowing independent development, while deployment is simpler than microservices. |

#### 3.1.2 Architectural Patterns Implemented

| Pattern | Where Used | Rationale |
|---------|------------|-----------|
| Service Layer Pattern | Backend services contain business logic (e.g., `TutoringSessionService`). | Keeps controllers thin; promotes reuse and testability. |
| DTO Pattern | Data Transfer Objects (e.g., `CreateAvailabilityDto`) validate and shape API requests/responses. | Ensures data integrity and clear API contracts. |
| Guard Pattern | `FirebaseAuthGuard` protects routes. | Separates authentication and authorization concerns from business logic. |
| Facade Pattern | Modules like `CalicoCalendarService` encapsulate complex interactions with Google Calendar API. | Hides external complexity behind a simple interface. |
| Factory Pattern | Used in the backend for DTO conversion (e.g., `AvailabilityResponseDto.fromEntity()`). | Encapsulates the instantiation logic of complex objects. |
| Transaction Pattern | Firestore `runTransaction()` is used for critical operations (e.g., in `TutoringSessionRepository`). | Ensures ACID properties (Atomicity, Consistency, Isolation, Durability) for operations that involve multiple steps, like booking a session. |
| Strategy Pattern | A mapping strategy (e.g., `mapFirebaseError()`) translates Firebase errors into specific NestJS exceptions. | Provides a clean and centralized way to handle errors from external services. |

#### 3.1.3 Architectural Tactics

| Tactic | Description | Quality Attribute |
|--------|-------------|-------------------|
| Separation of Concerns | Layers and modules have distinct responsibilities. | Maintainability, Modifiability |
| Input Validation | DTOs validate all incoming data. | Security, Robustness |
| Authentication Boundary | Firebase Auth + Guards protect all sensitive endpoints. | Security, Integrity |
| Dependency Injection (IoC) | Backend uses constructor injection. | Testability, Loose Coupling |
| Retry with Idempotency | Payment and booking requests are idempotent; retries are safe. | Reliability, Availability |
| Graceful Degradation | If Google Calendar is down, the app shows last known availability. | Resilience, Usability |
| Audit Logging | All critical actions (booking, payment, cancellation) are logged for monitoring. | Maintainability, Security |
| Error Mapping Centralized | Firebase errors are mapped to specific NestJS exceptions. | Robustness, Maintainability |

#### 3.1.4 Architecture Diagrams

**Component Diagram**

<img alt="Component Diagram" src="https://github.com/Team23-ISIS3510/.github/blob/main/Sprint%202/Component%20Diagram.png" />

This diagram shows the main modules of the backend and their interactions with the mobile app and external services.

**Rationale:**  
This diagram helps visualize the modular structure and how the mobile app communicates with the backend. Each module is responsible for a specific domain, making the system easier to develop and maintain.

**Deployment Diagram**

<img alt="Deployment Diagram" src="https://github.com/Team23-ISIS3510/.github/blob/main/Sprint%202/Deployment%20Diagram.png" />

This diagram shows how the system is deployed on the cloud.

**Rationale:**  
The deployment diagram shows the physical distribution of components. Using Google Cloud Run allows the backend to scale automatically. Firebase services provide managed authentication, database, and push notifications.

**Data Flow Diagram (Booking a Session)**

<img src="https://github.com/Team23-ISIS3510/.github/blob/main/Sprint%202/Data%20Flow%20Diagram%20(Booking%20a%20Session).png" />

This diagram illustrates how data moves through the system when a student books a session.

**Rationale:**  
This sequence diagram makes the flow of a critical use case (booking) clear. It shows the order of operations, which services are involved, and how we ensure consistency (e.g., validating availability before payment).

---

### 3.2 Flutter Architecture

#### 3.2.1 Architectural Styles

The Flutter client combines two complementary styles:

| Style | Scope | Evidence |
|---|---|---|
| **Client–Server** | Network boundary | `ApiClient` sends HTTP requests to the NestJS backend; the app owns no persistent local store. |
| **Feature-First Layered Architecture** | Internal structure | Code is split into vertical slices (`auth/`, `home/`, `profile/`), each divided horizontally into three layers: `domain → data → presentation`. |

The combination means that every feature is self-contained **and** communicates with the server through a single, uniform HTTP adapter.

---

#### 3.2.2 Internal Layer Structure

Each feature follows a strict three-layer hierarchy. The dependency rule is one-directional: outer layers may import inner layers, but inner layers never import outer ones.

<img width="649" height="583" alt="image" src="https://github.com/user-attachments/assets/e2742465-2a89-4e21-bbfd-02bad5507fd2" />


> `domain/` is pure Dart — no Flutter imports, no network imports. This is what makes it independently testable.

**Concrete file mapping:**

```
lib/
├── core/
│   ├── network/api_client.dart          ← single HTTP façade (GET/POST/PATCH)
│   ├── errors/app_exception.dart        ← unified error type
│   ├── validators/form_validators.dart  ← client-side validation rules
│   └── widgets/                         ← shared reusable widgets
│
└── features/
    ├── auth/
    │   ├── domain/repositories/auth_repository.dart      ← abstract contract
    │   ├── data/repositories/auth_repository_impl.dart   ← HTTP impl
    │   └── presentation/
    │       ├── controllers/login_controller.dart         ← ChangeNotifier
    │       └── screens/login_screen.dart                 ← StatefulWidget
    │
    └── home/
        ├── domain/repositories/
        │   ├── course_repository.dart      ← abstract
        │   ├── session_repository.dart     ← abstract
        │   └── analytics_repository.dart   ← abstract (smart features)
        ├── data/repositories/
        │   ├── course_repository_impl.dart
        │   ├── session_repository_impl.dart
        │   └── analytics_repository_impl.dart
        └── presentation/
            ├── controllers/home_controller.dart
            └── screens/
                ├── home_screen.dart
                └── course_detail_screen.dart
```

---

#### 3.2.3 Architectural Patterns Implemented

| Pattern | Where Applied | Rationale |
|---|---|---|
| **Repository Pattern** | `domain/repositories/` (abstract) + `data/repositories/` (impl) | The presentation layer depends only on the abstract interface; the concrete HTTP implementation is invisible to screens. Swapping the transport layer (e.g. to GraphQL or a local cache) requires no UI changes. |
| **MVC with ChangeNotifier** | `presentation/controllers/` + `presentation/screens/` | Controllers extend `ChangeNotifier` and expose state via getters; screens call `addListener` and rebuild with `setState`. This is Flutter's native state management — no third-party library (no Bloc, no Provider, no Riverpod). |
| **Observer Pattern** | `ChangeNotifier.addListener` / `removeListener` | The screen registers itself as a listener in `initState` and unregisters in `dispose`, ensuring no memory leaks. The controller never holds a reference back to the screen. |
| **Composite Pattern** | All UI screens | Screens are composed from small, single-purpose widgets (`CourseCard`, `SessionCard`, `TutorCarouselCard`, `SectionHeader`, `AppBottomNav`). `core/widgets/` components never import from `features/`, keeping the foundation stable. |
| **Façade Pattern** | `ApiClient` | A single class wraps `http.Client`, serializes JSON, applies a 15-second timeout, and converts all failure cases into a single `AppException` type — all HTTP details are hidden from repositories. |

---

#### 3.2.4 Data Flow — Request Lifecycle

The following sequence shows what happens from a user action to a screen rebuild, using the Home screen as the reference.

<img width="1529" height="831" alt="image" src="https://github.com/user-attachments/assets/c1a52a5b-0f17-483f-b238-c8b3246bf475" />


---

#### 3.2.5 Authentication Flow

Firebase Auth is the identity provider. The controller orchestrates the token exchange before any backend call is made.

<img width="953" height="934" alt="image" src="https://github.com/user-attachments/assets/a2add816-a429-4227-9639-47c64300b571" />


---

#### 3.2.6 Architectural Tactics

| Tactic | Implementation | Quality Attribute |
|---|---|---|
| **Separation of Concerns** | Three distinct layers per feature; `core/` never imports from `features/` | Maintainability, Modifiability |
| **Dependency Inversion** | Screens and controllers depend on abstract `Repository` interfaces, not on `RepositoryImpl` | Testability, Replaceability |
| **Client-Side Input Validation** | `FormValidators` (full name, email, password, phone) fires before any HTTP call is made | Security, UX, Reduced server load |
| **Timeout & Uniform Error Handling** | `ApiClient` enforces a 15 s timeout on every request; all error paths (`TimeoutException`, `ClientException`, `FormatException`, HTTP 4xx/5xx) are normalized to `AppException` | Reliability, Fault Tolerance |
| **Observer Lifecycle Safety** | `addListener` in `initState`, `removeListener` + `dispose()` in `dispose` | Stability, Memory Safety |
| **Authentication Boundary** | Firebase `idToken` (JWT) is obtained before any backend call; token is passed in request body; backend verifies with Firebase Admin SDK | Security, Integrity |

---

### 3.3 Kotlin Architecture

#### 3.3.1 Architectural Styles

| Style | Description | Rationale |
|-------|-------------|-----------|
| Clean Architecture + MVVM | The Kotlin frontend enforces a unidirectional data flow separated into Presentation, Domain, and Data layers. | Ensures a clear separation of concerns, making the codebase highly testable, maintainable, and independent of external frameworks like network or database. |

#### 3.3.2 Architectural Patterns Implemented

| Pattern | Where Used | Rationale |
|---------|------------|-----------|
| MVVM (Model‑View‑ViewModel) | Used with Jetpack Compose and `StateFlow`. | Separates UI from business logic. The ViewModel maintains state even during configuration changes. |
| Repository Pattern | Implemented in `domain/repository/` and `data/repository/`. | Mediates between local cache and remote sources. The UI has no knowledge of HTTP, JSON, or the backend. |
| Observer Pattern | `StateFlow<AuthState>` provides reactive UI updates. | Screens observe state changes and recompose automatically, decoupling UI from business logic. |
| Composite Pattern | UI is built from small, reusable composables. | Enforces a dependency rule where core components never import from feature‑specific ones, keeping the foundation stable. |
| Guard Pattern | Combined with interceptors for token management and route protection. | Separates authentication concerns from business logic. |

#### 3.3.3 Architectural Tactics

| Tactic | Description | Quality Attribute |
|--------|-------------|-------------------|
| Separation of Concerns | Data, Domain, and Presentation layers have distinct responsibilities. | Maintainability, Modifiability |
| Input Validation | User input is validated before sending requests. | Security, Robustness |
| Authentication Boundary | Tokens are managed via interceptors and `EncryptedSharedPreferences`. | Security, Integrity |
| Dependency Injection (IoC) | A `ServiceLocator` resolves all dependencies. | Testability, Loose Coupling |
| Retry with Idempotency | `RetryQueue` handles transient errors with safe retries. | Reliability, Availability |
| Error Mapping Centralized | Sealed class `Result<T>` provides type‑safe error handling. | Robustness, Maintainability |
| Secure Data Storage | `EncryptedSharedPreferences` stores sensitive tokens securely. | Security |
| Token Refresh Automatically | `TokenAuthenticator` intercepts 401 responses and refreshes tokens without user intervention. | Usability, Security |


#### 3.3.5 Architecture Diagrams

**Component Diagram**
<img alt="Component Diagram" src="https://github.com/Team23-ISIS3510/.github/blob/main/Sprint%202/Components%20diagrams%20kotlin.png" />

This diagram shows the main modules of the backend and their interactions with the mobile app and external services.

**Rationale:**  
his component diagram decomposes the Kotlin application into its major structural units, organized by Clean Architecture layers. The UI layer contains screens and ViewModels that observe state via StateFlow. The domain layer encapsulates business logic through use cases, defines repository interfaces (contracts), and holds pure domain models. The data layer implements those interfaces with concrete repositories that coordinate remote data sources (Retrofit services) and local storage (TokenManager with encrypted preferences). Interceptors and authenticators manage token injection and automatic refresh, while a ServiceLocator handles dependency injection. The diagram emphasizes the dependency inversion principle—the domain layer is independent of framework details—and shows how each component has a single responsibility, promoting testability and maintainability across the codebase.



**Deployment Diagram**

<img alt="Deployment Diagram" src="https://github.com/Team23-ISIS3510/.github/blob/main/Sprint%202/Deployment%20diagram%20kotlin.png" />

This diagram shows how the system is deployed on the cloud.

**Rationale:**  

This graph‑based deployment diagram maps the physical infrastructure from development to runtime. It distinguishes the developer machine (Android Studio, build tools), the build process (compilation, APK generation), the target Android device/emulator (installed app, encrypted local storage), the network layer (local WiFi or emulator addresses), and the backend server with its REST endpoints. By showing how the app is built, installed, and how it communicates with specific endpoints (/auth/login, /tutoring-sessions/tutor/{id}, /courses/{id}), the diagram clarifies deployment dependencies, network requirements, and the interaction between the client and server in a development environment.

**Data Flow Diagram (Booking a Session)**

<img src="https://github.com/Team23-ISIS3510/.github/blob/main/Sprint%202/Flow%20diagram%20kotlin.png" />

This sequence diagram illustrates the complete login and session-loading flow, demonstrating the unidirectional data flow enforced by the Clean Architecture and MVVM patterns. The UI emits events to the ViewModel, which delegates to a use case that orchestrates the business logic. The repository abstracts data sources, storing tokens securely in EncryptedSharedPreferences and extracting the Firebase UID for subsequent API calls. After a successful login, the home screen asynchronously fetches previous sessions and course names using coroutines, updating the UI reactively via StateFlow. This flow ensures clear separation of concerns, testability of each component, and a seamless user experience.

**Rationale:**  


---

## 4. List of Implemented Features (IF) in Sprint 2

### 4.1 Features of Kotlin 

We have implemented the following features in Sprint 2, covering all required categories:

| Category           | Feature                      | Description                                                                                                                                                                                                                                                                                                                                 |
|-------------------|------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Authentication    | Firebase Auth Login          | Users can sign up and log in using email/password or Google account. Tokens are managed securely.                                                                                                                                                                                                                                        |
| Type 2 BQ4 Answer | Occupancy                    | The functionality answers the Business Question: “What is the student search volume per hour for a tutor's specific subjects compared to their current availability?” It calculates and displays the tutor’s occupancy level by analyzing the number of tutoring sessions per hour for each subject and comparing it against the tutor’s available time slots. Additionally, it highlights the most in-demand weeks to identify peak periods. |
| Sensors Feature   | N/A                          | No feature defined.                                                                                                                                                                                                                                                                                                                          |
| Smart Feature     | Tutor Recommendations        | Based on past bookings and searches, the app suggests relevant tutors using collaborative filtering.                                                                                                                                                                                                                                      |
| External Service  | Previous & Upcoming Sessions | Connects to the backend to display the two previous sessions and the two upcoming sessions of the tutor.                                                                                                                                                                                                                                  |

### 4.2 Features of Flutter

| Category | Feature | Description |
|---|---|---|
| **b. Type 2 — Real-Time Query** | Top Rated & Available Soon | Queries tutors with rating > 4.5 who have an open availability slot in the next 4 hours for the selected course. Surfaced as a horizontal carousel inside the Course Detail screen. |
| **b. Type 2 — Real-Time Query** | Your Go-To Tutor | Queries the student's session history for a course, ranks tutors by booking count, and returns the top-ranked tutor with an upcoming slot in the next 48 hours. Shown as a highlighted card above the carousel. |
| **c. Context-Aware** | Time-of-Day Greeting Banner | Displays *Buenos días / Buenas tardes / Buenas noches* with a matching icon (☀ / 🌤 / 🌙) based on the current device time. |
| **c. Context-Aware** | Session-Aware Motivational Message | The banner message adapts to both the time of day and whether the student has upcoming sessions — six distinct messages across morning / afternoon / evening × has-sessions / no-sessions. |
| **c. Context-Aware** | Live Slot Countdown on Tutor Cards | Each tutor card computes a real-time countdown to the next available slot (*"in 30 min"*, *"in 2h 15min"*, *"Ongoing"*, *"Starting now"*) relative to the moment the screen is opened. |
| **c. Context-Aware** | Today / Tomorrow Slot Label | Slot pills display *"Today"* or *"Tomorrow"* when relevant, falling back to a formatted date, so availability is always framed in the student's current temporal context. |
| **d. Smart Feature** | Top Rated & Available Soon Carousel | Data-driven recommendation of the best tutors for a course at the exact moment a student is deciding whether to book, filtered by quality (rating > 4.5) and real-time availability. |
| **d. Smart Feature** | Your Go-To Tutor Card | Personalised recommendation of the student's most-booked tutor for a course, shown only when that tutor has an upcoming slot. Displays a *"Booked N×"* badge as social proof. |
| **d. Smart Feature** | Booking History Badge | A *"Booked N×"* chip with a history icon appears on tutor cards exclusively when `bookingCount` is present and greater than zero, reinforcing familiarity with a recurring tutor. |
| **e. Authentication** | Email & Password Registration | Students register with full name, email, and password. Fields are validated client-side before the request is sent. On success the student is navigated to the Home screen with their Firebase UID. |
| **e. Authentication** | Email & Password Login | Students log in with email and password. The backend returns a Firebase `localId` propagated as `studentId` throughout the session. |
| **e. Authentication** | Google Sign-In | Students authenticate via their Google account through Firebase Auth. The app exchanges the Google credential for a Firebase `idToken`, which the NestJS backend verifies server-side. |
| **e. Authentication** | Session Propagation | After any successful login the `userId` (Firebase UID) is forwarded to every screen that requires personalised data (`HomeScreen`, `CourseDetailScreen`, `ProfileScreen`). |
| **f. External Services** | NestJS Backend REST API | All domain data — courses, sessions, user profiles, and analytics — is fetched from the project's own backend through a central `ApiClient` (GET / POST / PATCH). |
| **f. External Services** | Firebase Authentication SDK | Firebase Auth is used client-side to obtain a valid `idToken` from Google credentials, which is then verified by the backend via the Firebase Admin SDK. |
| **f. External Services** | Google Sign-In SDK | The `google_sign_in` package handles the OAuth2 consent flow and returns Google account credentials fed into Firebase Auth. |
| **f. External Services** | URL Launcher — Tutor Application Form | The Profile screen opens an external Google Form (`forms.gle`) in the device browser, allowing students to apply to become tutors. |
| **Core Browsing** | Course Catalogue | All available courses are fetched from the backend and displayed in a list. Load runs in parallel with the sessions request on app start. |
| **Core Browsing** | Course Search & Filter | Students filter the course list in real time by name or code. Filtering is performed client-side on already-loaded data with no additional network request. |
| **Core Browsing** | Course Detail View | Shows course name, code, credits, and faculty, together with the two smart feature sections below. |
| **Core Browsing** | Upcoming Sessions List | Displays all future tutoring sessions for the logged-in student, loaded in parallel with courses on app start. |
| **Core Browsing** | Session Detail View | Full detail of a tutoring session with date, tutor, course, and a colour-coded status badge (*Pending / Scheduled / Completed / Cancelled*). |
| **Profile Management** | Student Profile View | Displays the student's avatar (initial letter), full name, and email fetched from the backend. |
| **Profile Management** | Edit Profile Description | Students edit their personal description through an in-app dialog. The change is persisted to the backend immediately via PATCH. |
| **Validation & Resilience** | Client-Side Form Validation | Registration fields (full name, email, password) are validated before any HTTP call — format checks, length limits, character restrictions — with inline real-time error messages. |
| **Validation & Resilience** | Request Timeout Handling | Every HTTP request has a hard 15-second timeout. On expiry an `AppException` is thrown with a user-readable message, preventing the UI from hanging indefinitely. |
| **Validation & Resilience** | Uniform Error Normalization | All failure paths (`TimeoutException`, `ClientException`, HTTP 4xx/5xx, `FormatException`) are converted to a single `AppException` type exposed as a plain string to the UI. |
| **Validation & Resilience** | Retry on Failure | When the Home screen data load fails, a *Retry* button re-triggers the parallel load of courses and sessions. |
| **Validation & Resilience** | Silent Failure on Smart Sections | If analytics endpoints fail or return empty, the carousel and the Go-To Tutor card are hidden. The rest of the screen remains fully functional. |
                                                                                                                                                               