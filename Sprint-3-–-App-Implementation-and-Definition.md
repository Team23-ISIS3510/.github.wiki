# Sprint 3 – App Implementation and Definition

## General Information

| | |
|---|---|
| **Sprint** | Sprint 3 – App Implementation and Definition |
| **Daniel Camilo Quimbay Velasquez** | d.quimbay@uniandes.edu.co |
| **Nikol Katherine Rodriguez Ortiz** | nk.rodriguez@uniandes.edu.co |
| **Paola Catherine Jimenez Jaque** | p.jimenezj@uniandes.edu.co |
| **Maria Lucia Benavides Domínguez** | m.benavidesd@uniandes.edu.co |

| Repository | Link |
|---|---|
| Flutter App | [calico-mobile-flutter](https://github.com/Team23-ISIS3510/calico-mobile-flutter) |
| Kotlin App | [calico-mobile-kotlin](https://github.com/Team23-ISIS3510/calico-mobile-kotlin) |
| Backend | [backend](https://github.com/Team23-ISIS3510/backend) |
| Analytics Pipelines | [backend/analytics](https://github.com/Team23-ISIS3510/backend/tree/dev/src/modules/analytics) |

---

## 1. Problem & Solution

### Problem

The university peer-tutoring ecosystem is currently paralyzed by structural disorganization, relying on informal, decentralized channels like WhatsApp that create a significant "coordination and discovery gap". This fragmentation forces students into a 48-hour confirmation void while preventing qualified tutors from efficiently broadcasting their availability to those in need. Because there is no centralized platform for academic transparency, students are forced into a "quality gamble", risking time and money on superficial assistance rather than the deep foundational understanding required for long-term success. Ultimately, this lack of a formal marketplace transforms what should be a simple academic exchange into a frustrating, inefficient, and unreliable process for both parties.

### Solution

Our solution is a Centralized Peer-Tutoring Marketplace that replaces informal negotiation with a professionalized, dual-sided ecosystem built on a synchronous booking engine and verified academic transparency. By centralizing the tutor-student connection, the platform allows students to move instantly from "academic crisis" to a confirmed session via real-time scheduling and verified tutor profiles that emphasize teaching depth. Simultaneously, the platform empowers tutors by providing a professional management dashboard to track performance, earnings, and availability, effectively transforming fragmented peer-help into a reliable, scalable, and data-driven academic economy.

---

## 2. Business Questions (BQs)

| ID | Business Question | Type | Owner |
|----|-------------------|------|-------|
| **BQ14** | What is the cancellation rate of confirmed tutoring sessions within 12 hours of start time under the current deposit-based confirmation policy during exam weeks? | Type 5 | Daniel Camilo Quimbay Velásquez |
| **BQ8** | Which student-side features correlate most strongly with higher booking frequency and repeat session rates over time? | Type 3 | Maria Lucia Benavides Domínguez |
| **BQ15** | Does the average homepage load time exceed the performance threshold of 2 seconds, and in what percentage of sessions is this target not met? | Type 1 | Nikol Katherin Rodriguez Ortiz |
| **BQ10** | What percentage of booked sessions originate from the "Combined availability" view versus the standard search results with specific availability? | Type 3 | Paola Catherine Jimenez Jaque |

### BQ15

**Owner:** Nikol Katherin Rodriguez Ortiz

> **Question:** Does the average homepage load time exceed the performance threshold of 2 seconds, and in what percentage of sessions is this target not met?

---

#### Type of BQ

This is a **Type 1 Business Question (App Telemetry & Performance Monitoring)** because it:
- Measures application performance through homepage load time
- Uses internal telemetry data collected from user sessions
- Evaluates whether the system meets a defined performance threshold (2 seconds)
- Helps identify stability and performance issues that impact user perception

---

#### How the Question Is Answered

For each app session within a defined time window, a performance record is built containing:

- The measured homepage load time in milliseconds (`load_time_ms`)
- A binary flag indicating whether the session exceeded the 2-second threshold (`exceeded_threshold`)
- Session metadata: `user_id`, `session_id`, `timestamp`, `device_type`

Then, across all sessions, the following are computed:

- **Average load time** — mean of all `load_time_ms` values
- **Threshold exceedance rate** — percentage of sessions where `load_time_ms > 2000 ms`

The BQ is answered with two outcomes:
1. Does the average load time exceed 2 seconds? → **Yes / No**
2. What percentage of individual sessions fail to meet the target? → **X%**

---

#### Processing Steps (High-Level Summary)

1. Read raw `app_events` from the data source, filtering by `event_type = 'homepage_load'` and the selected analysis time window
2. Join with `users` to enrich records with user context (optional: segment by user role, device, OS)
3. Filter valid sessions — exclude:
   - Incomplete loads (app crashed before homepage rendered)
   - Sessions with missing or null `load_time_ms`
4. Per session, evaluate:
   - `exceeded_threshold = load_time_ms > 2000`
5. Aggregate:
   - `total_sessions` — total valid homepage load events
   - `exceeded_sessions` — count where `exceeded_threshold = true`
6. Calculate final metrics:
   - `avg_load_time_ms = mean(load_time_ms)`
   - `pct_exceeding = (exceeded_sessions / total_sessions) × 100`
7. Return BQ15 answer via `GET /analytics/homepage-performance`

---

#### Metrics Derived from This Processing

| Metric | Description |
|---|---|
| **Sessions (Cohort)** | Total valid homepage load events within the selected time window |
| **Average Load Time (ms)** | Mean homepage load duration across all sessions in the cohort |
| **Threshold Exceedance Rate (%)** | Percentage of sessions where load time exceeded 2000 ms |
| **Exceeded Session Count** | Raw count of sessions above the 2-second threshold |
| **Within-Threshold Session Count** | Raw count of sessions that met the ≤ 2s target |
| **BQ15 Answer** | Boolean: does `avg_load_time_ms > 2000`? + the exceedance percentage |
| **Temporal Trend** | Whether exceedance rate remains stable or worsens across time buckets within the window |

---

### Pipeline Diagram


<img width="688" height="1843" alt="image" src="https://github.com/Team23-ISIS3510/.github/blob/main/bq15_pipeline_bronze_silver_gold.png" />

---


### BQ8

#### How the Question Is Answered

For each student within a defined time window, a profile is built containing:

- Whether the student has each feature or not (binary features)
- Two outcome metrics:
  - Booking frequency
  - Repeat session rate

Then, for each feature, the association between that yes/no condition and each outcome is measured using:

- Point-biserial correlation
- Uplift analysis between:
  - students with the feature
  - students without the feature

Features are then ranked by the strength of that association, and a time-based analysis is added to evaluate whether the pattern remains stable across different periods.

#### Processing Steps (High-Level Summary)

1. Read tutoring sessions and auxiliary datasets
   (booking context, carousel events when applicable, tutor ratings)
2. Filter by:
   - analysis time window
   - valid sessions only
   (excluding cancelled / declined / rejected sessions)
3. Aggregate by student:
   - binary feature flags
   - the two outcome metrics
4. Calculate:
   - feature × outcome correlations
   - uplift values
5. Flag low-support features
   (insufficient sample size)
6. Rank features by absolute correlation
7. Add temporal trend analysis using time buckets

#### Metrics Derived from This Processing

| Metric | Reference |
|---|---|
| **Students / Sessions (Cohort)** | Who is included in the analysis and how many valid sessions exist within the selected time window |
| **Average Frequency (Cohort)** | Average number of sessions per week across students |
| **Average Repeat Rate (Cohort)** | Average fraction of sessions that repeat the same tutor + course pair |
| **Adoption** | Percentage and counts of students with vs without a given feature |
| **Frequency / Repeat Correlation** | How strongly using a feature (yes/no) is associated with more bookings per week or higher repeat rate |
| **Uplift** | How much these metrics increase (or decrease) on average for students who use the feature vs those who do not |
| **Ranking** | Ordering by strength of association (absolute correlation) against frequency or repeat rate |
| **Low Support** | Indicates insufficient data in one of the groups; ranking reliability is reduced |
| **Time-Period Trend** | Whether uplift remains stable when the analysis window is divided into time segments |

#### Pipeline Diagram

<img width="688" height="1843" alt="image" src="https://github.com/user-attachments/assets/a63c7b49-1206-4da4-b039-e1ff8c08a318" />

-----

### BQ10 – Booking Source Distribution
**Owner:** Paola Catherine Jimenez Jaque

> **Question:** What percentage of booked sessions originate from the "Combined availability" carousel view versus standard search results?

#### Type of BQ

This is a **Type 3 Business Question (Monitoring & Funnel Analysis)** because it:
- Tracks user behavior across different booking entry points
- Measures the effectiveness of the carousel feature vs standard search
- Helps evaluate which UI flow drives more conversions over time

#### How the Question is Answered

**Core Logic**
- Every booking attempt records a `bookingSource` field in `tutoringSessions`
- `bookingSource: 'carousel'` → originated from the "Top Rated & Available Soon" carousel
- `bookingSource: 'search'` → originated from standard search results
- Distribution = COUNT per source / COUNT total × 100

#### Processing Steps

| Step | Layer | Description |
|------|-------|-------------|
| 1. Source Tagging | Bronze | Flutter app sends `bookingSource` field in `POST /tutoring-sessions` at booking time |
| 2. Session Storage | Bronze | `tutoringSessions` collection stores every booking with its `bookingSource` |
| 3. Aggregation | Silver | `GET /analytics/booking-source-stats` queries Firestore and groups sessions by `bookingSource` |
| 4. Metric Calculation | Silver | Computes `carouselBookings`, `otherBookings`, and `carouselPercentage` in-memory |
| 5. Visualization | Gold | Dashboard displays a card with total bookings, carousel %, and a bar chart over time |

#### Derived Metrics

| Metric | Formula |
|--------|---------|
| **Carousel Bookings** | COUNT(tutoringSessions where `bookingSource = 'carousel'`) |
| **Other Bookings** | COUNT(tutoringSessions where `bookingSource ≠ 'carousel'`) |
| **Carousel Percentage** | carouselBookings / totalSessions × 100 |

#### Pipeline Architecture

| Layer | Contents |
|-------|----------|
| **Bronze** | `tutoringSessions` — raw session documents with `bookingSource` field |
| **Silver** | Source grouping → COUNT per source → percentage calculation |
| **Gold** | AGGREGATE → SHAPE → WRAP → SERVE `GET /analytics/booking-source-stats` → Dashboard card |

#### Pipeline Diagram

<img width="65%" alt="Pipeline2" src="https://github.com/user-attachments/assets/2a1aa1b0-9072-4d5a-94ef-12fd7dfb0f70" />

---

## 3. All the Features in Each App

### Flutter

### Kotlin

---

## 4. Eventual Connectivity Strategies

### Flutter

### Feature 1 — Profile Edit with Offline Queue
**Owner:** Paola Catherine Jimenez Jaque

| Field | Content |
|-------|---------|
| **Event description** | User taps edit on their profile description and saves. |
| **System response** | **Offline:** description saved to `SharedPreferences` under `pending_profile_update_<userId>`. Profile updated optimistically in memory, UI reflects change immediately with a *"Pending sync"* badge. **Online:** `PATCH /users/<userId>` called normally, response cached. **On reconnect:** `StreamSubscription` detects connectivity, syncs pending update, removes key on success. |
| **Possible anti-patterns** | Blocking UI waiting for PATCH response · Not clearing the pending key after sync · Overwriting a newer server value with stale local data · Storing raw objects instead of JSON strings. |
| **Caching strategy** | Full profile JSON cached after every successful API call. No TTL, invalidated explicitly when a successful PATCH returns. Cache hit shows an orange *"Showing saved data"* badge. |
| **Storage type** | **SharedPreferences**, ideal for a single small JSON object per user. Hive or SQLite would be overkill here. |
| **Stored data type** | `String` (JSON). Serialized via `jsonEncode(profile.toJson())`, deserialized via `UserProfile.fromJson(jsonDecode(stored))`. |

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/977384f0-2cc3-405d-b7ca-f405fbf2dbcf" />
<img width="25%" alt="image" src="https://github.com/user-attachments/assets/92c4d777-e84d-4429-b954-480e25da5c39" />



---

### Feature 2 — Tutor Availability Cache 
**Owner:** Paola Catherine Jimenez Jaque

| Field | Content |
|-------|---------|
| **Event description** | User opens a course detail screen, triggering `getAvailableTutors(courseId)`. |
| **System response** | **Cache hit (< 30 min):** returns cached JSON immediately, no network call. **Cache miss / expired:** fetches from `/analytics/bookable-tutors`, caches result with timestamp. **Offline + expired:** serves stale cache instead of empty screen. |
| **Possible anti-patterns** | No TTL (stale slots shown as available) · In-memory only cache (lost on restart) · Never invalidating after a booking. |
| **Caching strategy** | TTL-based (30 min). Each entry stores a `cachedAt` timestamp. Explicitly invalidated per `courseId` after a successful booking. |
| **Storage type** | **Hive**, stores multiple entries (one per courseId) efficiently. Simpler than SQLite for a key-value structure with no relational needs. |
| **Stored data type** | `String` (JSON with shape `{"tutors": [...], "cachedAt": "ISO8601"}`). Deserialized via `AvailableTutorModel.fromJson()`. |

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/d0f62e77-375c-4672-b104-e149ec2d6b15" />
<img width="25%" alt="image" src="https://github.com/user-attachments/assets/0e63cc08-81e5-4c27-be5b-1b0afa74a4f3" />



---

### Feature 3 — Offline Session Booking Queue 
**Owner:** Paola Catherine Jimenez Jaque

| Field | Content |
|-------|---------|
| **Event description** | User taps "Book Now" while offline. Sync triggered on reconnect via `StreamSubscription`. |
| **System response** | **Offline:** row inserted into `pending_sessions` table with `synced = false`. Home screen shows a *"Pending Sync"* section with badges. **On reconnect:** `SyncService` reads all unsynced rows, POSTs each to `/tutoring-sessions`, marks `synced = true` on success. Booking moves to *"Upcoming Sessions"* automatically. |
| **Possible anti-patterns** | Blocking UI on DB insert · No per-row failure isolation (one bad row blocks all) · Polling instead of streaming connectivity · Deleting rows instead of marking synced. |
| **Caching strategy** | No TTL, rows kept until synced. `synced = true` acts as the invalidation flag. Audit trail preserved after sync. |
| **Storage type** | **SQLite via Drift**, structured relational data with sync state that needs querying (`WHERE synced = false`). SharedPreferences can't query by field; Hive lacks type-safe queries. |
| **Stored data type** | Typed Drift columns, `TextColumn`, `DateTimeColumn`, `IntColumn`, `BoolColumn`. No manual serialization needed; Drift handles all type mapping automatically. |

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/edc86894-536e-473a-a923-9b4f25f66ec0" />
<img width="25%" alt="image" src="https://github.com/user-attachments/assets/0547c6dc-3038-4e91-8ead-49ecbec3f59b" />
<img width="25%" alt="image" src="https://github.com/user-attachments/assets/3cd02769-3b9b-41f4-ae6c-b28bbdc6a571" />


### Kotlin

#### Overview

The application implements an **offline-first eventual connectivity strategy**, ensuring that users can interact with the app regardless of network availability.

All operations are executed locally and synchronized with the backend once connectivity is restored. This guarantees:

- No data loss
- Smooth user experience without blocking
- Eventual consistency with the backend

### 4.1 Home Page
**Owner:** Nikol Katherin Rodriguez Ortiz

#### Covered Scenarios

- User opens the app without internet connection
- Connection is lost during data loading
- API fails despite having connectivity

#### Behavior

| Situation | Behavior |
|-----------|----------|
| No connection | Data is loaded from local cache (memory or SQLite) |
| Connection available | Data is fetched from API and cache is updated |
| API failure | Stale cached data is served (stale fallback) |

#### Strategy

The Home Page follows a **read-through cache with offline fallback**.

**Flow**

1. Attempt to retrieve data from memory cache (L1)
2. If not found → retrieve from SQLite (L2)
3. If not found or expired → call API
4. If API fails → fallback to cached data

> This ensures the UI is never empty, even without internet.

### 4.2 Availabilities
**Owner:** Nikol Katherin Rodriguez Ortiz

#### Covered Scenarios

- Create availability without internet
- Edit availability without internet
- Delete availability without internet
- Automatic recovery after reconnection

#### Strategy

The Availabilities feature implements:
**Offline mutations + synchronization queue (eventual consistency)**

#### Behavior per Action

| Action | Offline | Online |
|--------|---------|--------|
| Create | Stored in local queue + optimistic UI update | Sent to API and removed from queue |
| Edit | Local update + queued operation | Same flow with immediate sync |
| Delete | Immediate removal in UI + queued operation | Deleted in backend |

#### Pending Operations Queue

Stored in SQLite table: `pending_availabilities`

| Field | Description |
|-------|-------------|
| `id` | Primary key |
| `availability_json` | Full data of the operation |
| `action_type` | CREATE, UPDATE, DELETE |
| `availability_id` | ID of the affected availability |
| `created_at` | Timestamp |

**Characteristics:**
- Persistent across app restarts
- FIFO processing
- Automatic retry on failure

#### Automatic Synchronization

Implemented using: `ConnectivityManager.NetworkCallback`

**Process when connection is restored:**

1. Network becomes available
2. `syncPendingActions()` is triggered
3. Pending operations are sent to backend
4. Records are marked as synced

#### User Feedback

| Banner | Message |
|--------|---------|
| Offline banner | *"No internet connection. Changes will be saved later."* |
| Sync success banner | *"Changes synchronized successfully."* |

> This improves UX and keeps users informed.

---

## 5. Local Storage Strategies

### Flutter
**Owner:** Maria Lucia Benavides Domínguez

#### Local Storage Strategy

The app uses 3 local storage strategies depending on the type of data and the required behavior.

#### 5.1 SharedPreferences (Key-Value)

Used for small and simple user settings that must persist between app restarts.

**Used for:**
- Motion emergency alert configuration
- Alert email
- Student name
- Location
- Enabled/disabled status

**Why:** It provides fast access for lightweight data and is ideal for user preferences.

> **Important:** Sensitive alert preferences are cleared on logout for privacy.

#### 5.2 SQLite (Local Database)

Used for structured data that requires querying, ordering, and offline fallback.

**Used for:**
- Upcoming sessions
- Availability for the next 4 hours
- "Your go-to tutor"
- Profile offline fallback

**Why:** It allows remote-first loading with local cache support when there is no internet connection.

**Behavior:**
- If internet is available → fetch from API and update cache
- If internet fails → load cached local data

This improves offline experience and avoids losing access to important information.

#### 5.3 Local Files (Private App Storage)

Used for append-only historical records that do not require relational queries.

**Used for:**
- Motion alert history log

**Stored data:**
- Timestamp
- Reason
- Destination email
- Location
- Success / failure status
- Error message (if failed)

**Why:** It is simple and effective for event history and audit tracking.

> **Important:** Alert history is also deleted on logout for privacy protection.

#### Privacy Decision

Because motion alerts contain sensitive data (email, location, timestamps), the app performs cleanup on logout:

- Stop active monitoring
- Clear SharedPreferences alert settings
- Delete local alert history file

This prevents old session data from being visible after a new login.

#### Summary

The app combines:

- **SharedPreferences** → small settings and preferences
- **SQLite** → structured offline-capable feature data
- **Local Files** → alert history records

This strategy improves offline support, performance, and user privacy.

**Owner:** Paola Catherine Jimenez Jaque

| Technology | Feature | Why chosen | Access pattern | Persistence |
|------------|---------|------------|----------------|-------------|
| **Drift (SQLite)** | Pending session booking queue | Structured relational data with multiple typed fields. Needs querying by `synced = false` — impossible with key-value stores without loading everything into memory. | `SELECT WHERE synced=false` · `UPDATE synced=true` | Until explicitly confirmed by server |
| **Hive** | Tutor availability cache | Document-style data (list of tutors per course) with no relationships. Only needs lookup by `courseId` and full replacement on refresh. No schema or migrations needed. | `box.get(courseId)` · `box.put(courseId, json)` | 30-minute TTL, invalidated after booking |
| **SharedPreferences** | Profile cache + offline edit queue | Single small JSON values keyed by `userId`. Profile is at most a few hundred bytes. Using a DB here would be over-engineering — native key-value is O(1) with zero setup. | `getString(key)` · `setString(key, json)` | Until sync confirmed or overwritten |

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/562c3ecf-87d6-4bf6-82e0-8bdb5b4c0d1d" />

### Kotlin


#### Technologies Used

| Component | Technology | Justification |
|-----------|------------|----------------|
| API cache | SQLite | Lightweight persistence |
| Offline queue | SQLite | Reliable storage for pending operations |
| Preferences | DataStore | Reactive key-value storage |
| BQ records | Room (SQLite) | Structured persistence |

#### 5.1 Home Page
**Owner:** Nikol Katherin Rodriguez Ortiz

**Stored Data**
- Sessions
- Occupancy
- Recommended subjects

**Table: `cache_home`**

| Field | Description |
|-------|-------------|
| `id` | Primary key |
| `json_data` | Cached response payload |
| `timestamp` | Time of cache storage |

**Policy**
- **TTL**: 5 minutes (configurable)
- If expired:
  - With internet → refresh
  - Without internet → serve stale data

#### 5.2 Availabilities
**Owner:** Nikol Katherin Rodriguez Ortiz

**Stored Data**
- Cached availability list
- Pending operations queue

**Benefits**
- Data persistence across sessions
- Deferred synchronization

---

## 6. Multithreading Strategies

### Flutter
**Owner:** Maria Lucia Benavides Domínguez

The first implementation was focused on the features: Upcoming Sessions, Your Go To Tutor, Available in the next 4 hours and Movement detection.

#### 6.1 Future Strategy (Request-Response Asynchrony)

`Future` was used for specific backend query operations where the app needs to wait for a response without blocking the UI.

**Where it was used:**
- `StudentTutoringRepositoryImpl.getAvailableTutorsNext4Hours(...)`
- `StudentTutoringRepositoryImpl.getGoToTutor(...)`
- `StudentTutoringRepositoryImpl.getUpcomingSessions(...)` (fetch phase)

**Why it was used:** These operations are I/O-bound (network/API calls), not continuous processing. `Future` allows the interface to remain responsive while data is being retrieved.

#### 6.2 Stream Strategy (Continuous Reactive Processing)

`Stream` was used for real-time accelerometer monitoring in the alert feature.

**Where it was used:**
- `MotionAlertService` with `accelerometerEventStream().listen(...)`

**Why it was used:** Sensors generate continuous events, not a single response. `Stream` allows reacting to each event individually and applying detection rules (threshold, time window, cooldown) to trigger alerts.

#### 6.3 Isolate Strategy (Explicit Multithreading in Flutter)

`Isolate` was explicitly implemented to move processing outside the main UI thread.

**Where it was used:**
- `StudentTutoringRepositoryImpl.getUpcomingSessions(...)`
- Using `dart:isolate`, `ReceivePort`, `SendPort`, and `Isolate.spawn(...)`
- Isolate entry function: `_upcomingSessionsIsolateEntry(...)`

**What is processed inside the isolate:**
- Filtering upcoming sessions
- Sorting sessions by start date

**Why it was used:** This processing can grow significantly as the number of sessions increases. Running it inside an isolate prevents heavy work on the main thread and helps maintain better UI responsiveness.

### Strategy 1 — `Future.wait` with `.then()` / `.catchError()`
| Field | Content |
|-------|---------|
| **How it works** | `initState` calls `_controller.markLoading()` then fires `Future.wait([loadCourses, loadSessions, loadPendingSessions], eagerError: false)`. All three I/O waits overlap on the event loop simultaneously. `.then((_) { _controller.markSuccess(); setState(() {}); })` transitions to success state. `.catchError((e) { _controller.markFailure(e.toString()); setState(() {}); })` transitions to failure state and shows a retry button. `eagerError: false` ensures all three futures run to completion even if one fails — partial data (e.g. courses without sessions) is still rendered. |
| **Why this over alternatives** | A `Stream` would be wrong here — these are one-shot requests, not continuous events. An `Isolate` would be wrong too — network I/O is already non-blocking; spawning a worker isolate for HTTP calls adds overhead with no benefit. `Future.wait` is the exact tool for "fire multiple async operations and wait for all". |
| **Threading model** | Runs entirely on the **main isolate**. Network I/O is handled by the platform thread underneath — Dart's event loop simply awaits the result without blocking. The UI thread is never frozen because `await` yields control back to the event loop while waiting. |
| **Error handling** | `eagerError: false` prevents one failing future from cancelling the others. `.catchError()` catches any unhandled exception and calls `markFailure(e.toString())` which triggers a retry button. Individual repository methods wrap their own errors in `AppException` before propagating. |
| **Code location** | `lib/features/home/presentation/screens/home_screen.dart` → `initState` · `lib/features/home/presentation/controllers/home_controller.dart` → `loadData()`, `markLoading()`, `markSuccess()`, `markFailure()` |

---

### Strategy 2 — `StreamSubscription` on Connectivity Changes

| Field | Content |
|-------|---------|
| **Mechanism** | `Stream<List<ConnectivityResult>>` + `StreamSubscription`, reactive event-driven pattern |
| **Problem it solves** | Without a Stream, the only alternative is polling (`Timer.periodic`), checking connectivity every N seconds wastes battery and introduces latency. A Stream emits exactly when the network state changes, with zero polling overhead. Forgetting to cancel the subscription causes `setState`-after-dispose crashes because the callback fires on a destroyed widget. |
| **How it works** | `Connectivity().onConnectivityChanged` emits a new `List<ConnectivityResult>` on every network change. `_connectivitySubscription` stores the subscription as a field. On each emission: if all results are `ConnectivityResult.none` → `_isOffline = true` → `setState` renders the red offline banner. On reconnect: `SyncService.syncPendingSessions()` → `loadPendingSessions()` → `loadSessions()` → `setState` moves synced bookings from *"Pending Sync"* to *"Upcoming Sessions"*. Also triggers `ProfileRepositoryImpl.syncPendingUpdate()` to flush any pending profile edit. `dispose()` always calls `_connectivitySubscription.cancel()`. |
| **Why this over alternatives** | A `Future` fires once and resolves, it cannot react to repeated network changes over time. An `Isolate` cannot listen to platform events like network changes. A `Stream` is the only correct abstraction for a continuous sequence of events that arrive at unknown intervals. |
| **Threading model** | Runs on the **main isolate**. Platform network events are delivered via a platform channel and injected into Dart's event loop as stream events. The callback executes on the main thread, `setState` is safe to call directly. |
| **Error handling** | Stream errors are caught via `.listen(onData, onError: (e) { setState(() => _isOffline = true); })`. If the subscription throws, the app defaults to offline mode rather than crashing. `cancel()` in `dispose()` prevents late callbacks from reaching a destroyed widget. |
| **Code location** | `lib/features/home/presentation/screens/home_screen.dart` → `_connectivitySubscription`, `_onConnectivityChanged()`, `dispose()` · `lib/features/profile/presentation/screens/profile_screen.dart` → `_connectivitySub`, `syncAndReload()` |

---

### Strategy 3 — Isolate via `compute()` for Course Filtering

| Field | Content |
|-------|---------|
| **Mechanism** | `compute()`, spawns a real Dart worker Isolate for CPU-bound work |
| **Problem it solves** | String matching across a full course list is CPU-bound. Running it on the main isolate blocks the event loop, every keystroke in the search bar would freeze the UI for the duration of the filter. `compute()` moves the work to a worker isolate so the main thread stays responsive. |
| **How it works** | `filterCoursesInIsolate(courses, query)` calls `compute(_filterCourses, FilterParams(courses, query))`. `compute()` spawns a worker Isolate, copies `FilterParams` by value via message passing (no shared memory), runs `_filterCourses` on the worker, and returns the result as a `Future`. Back in `search(query)`, a `_lastSearchQuery` guard discards stale results — if the user typed faster than the isolate returned, only the result matching the most recent query updates the UI, preventing out-of-order renders. |
| **Why this over alternatives** | A `Future` on the main isolate would still block the event loop during CPU work, `async/await` only helps with I/O, not computation. A `Stream` is wrong because filtering is a single input → single output operation, not a sequence of events. `compute()` is the correct tool specifically for CPU-bound work that must not block the UI thread. |
| **Threading model** | Runs on a **worker isolate** — a completely separate Dart isolate with its own memory heap. Data is passed by copy, not by reference. `_filterCourses` must be a top-level function (not a method or closure) because worker isolates cannot capture references to instance state. The result is returned to the main isolate as a message. |
| **Error handling** | `compute()` returns a `Future` — any exception thrown inside `_filterCourses` propagates as a failed Future. `search()` wraps the call in `try/catch` and falls back to the unfiltered list on error, so the user always sees results. Tests require `TestWidgetsFlutterBinding.ensureInitialized()` because `compute()` needs the Flutter engine's isolate infrastructure. |
| **Code location** | `lib/core/utils/course_filter_isolate.dart` → `filterCoursesInIsolate()`, `_filterCourses()`, `FilterParams` · `lib/features/home/presentation/controllers/home_controller.dart` → `search()` · `test/home_controller_test.dart` |
```

### Kotlin

#### Problem in Sprint 2

- Operations executed on main thread
- UI blocking
- No concurrency handling

#### Solution

Implemented using **Kotlin Coroutines**

| Operation | Dispatcher |
|-----------|------------|
| Database | `Dispatchers.IO` |
| Network | `Dispatchers.IO` (OkHttp) |
| UI updates | `Dispatchers.Main` |
| Background sync | `WorkManager` |

#### 6.1 Home Page

**Owner:** Nikol Katherin Rodriguez Ortiz

**Pipeline**

1. Memory cache (fast)
2. SQLite (IO thread)
3. API call (IO thread)
4. UI update (Main thread)

**Code Example**

```kotlin
viewModelScope.launch {
    val data = withContext(Dispatchers.IO) {
        repository.getData()
    }
    _uiState.value = data
}
```

#### 6.2 Availabilities
**Owner:** Nikol Katherin Rodriguez Ortiz

**Key Pattern: Fire-and-forget**

**Flow**

1. UI updates immediately
2. Data saved locally
3. Network request executed in background

**Advantage**
- UI response < 100ms
- Independent from network latency

#### 6.3 Controlled Synchronization
**Owner:** Nikol Katherin Rodriguez Ortiz

A `Job` is used as a lock:

```kotlin
if (syncJob?.isActive == true) return
```

Prevents concurrent sync executions.

---

## 7. Caching Strategies

### Flutter

### Kotlin

**Owner:** Nikol Katherin Rodriguez Ortiz

#### Architecture

Two-level caching system:

- **L1:** In-memory cache
- **L2:** SQLite persistent cache

#### 7.1 L1 – In-Memory Cache

- Implemented using `LinkedHashMap`
- LRU eviction policy
- Max size: 20 entries

**Advantage:**
- Extremely fast (nanoseconds)
- Ideal for UI recompositions

#### 7.2 L2 – SQLite Cache

- Persistent storage
- TTL-based validation

```kotlin
isFresh = now - timestamp < expiryMs
```

#### 7.3 Invalidation Policies

| Event | Action |
|-------|--------|
| Successful mutation | Clear cache |
| Sync completed | Reload data |
| Normal read | No invalidation |
| Offline update | Optimistic write |

#### 7.4 Home Page

- Independent cache per section
- Allows partial failures without breaking UI

#### 7.5 Availabilities

**Includes:**
- Read cache
- Optimistic write cache

**Temporary IDs:** `local-{timestamp}` — replaced after backend synchronization.

---

## Additional Info

**APK Link:**

**Ethics video:**