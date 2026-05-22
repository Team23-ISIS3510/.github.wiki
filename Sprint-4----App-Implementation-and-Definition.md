# Sprint 4 Wiki – Project Documentation

## General Information

| | |
|---|---|
| **Sprint** | Sprint 4 – App Implementation and Definition |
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
## 1. Value Proposition

### 1.2 Problem We Solve

The university peer-tutoring ecosystem relies on informal, decentralized channels like WhatsApp, creating a **"coordination and discovery gap"**. Students face a 48-hour confirmation void, risk wasting money on low-quality tutors, and have no way to find available help quickly. Tutors have no professional tools to manage their availability or track their performance.

---

### 1.3 Our Solution

Calico is a **centralized peer-tutoring marketplace** that replaces informal negotiation with a professionalized, data-driven ecosystem. Students move instantly from "academic crisis" to a confirmed session. Tutors get a professional profile and availability management system.

---

### 1.4 Value Delivered by Feature

| Feature | Value to Student | Evidence from Data |
|---------|-----------------|-------------------|
| **Top Rated & Available Soon** (BQ3) | Find a high-quality tutor available right now, no searching, no waiting | Tutors filtered by rating > 4.5 and availability in the next 4 hours, served in real time |
| **Instant Slot Booking** (BQ5) | Book a confirmed session in one tap, no 48-hour confirmation void | 7.86% of all bookings confirmed instantly; rate grows as more tutors adopt the platform |
| **Your Go-To Tutor** | Personalized recommendation based on your own booking history, no decision fatigue | Built from real completed session data per student per course |
| **Recommended Courses** (BQ10) | See which courses you've needed help with most, platform surfaces what you already know you need | Derived from session frequency per courseId in tutoringSessions collection |
| **Location-Aware UI** | On campus → highlights in-person tutors nearby. Off campus → highlights virtual tutors | GPS coordinates compared against campus boundary in real time |
| **Offline Support** | Book sessions, edit profile, and browse tutors even without internet, nothing is lost | SQLite queue syncs pending bookings automatically on reconnect |
| **Context-Aware Greeting** | App adapts to your time of day and session schedule — feels personal, not generic | 6 distinct messages derived from device clock + session data |

---

### 1.5 Business Questions as Value Drivers

| BQ | Question | Value it creates |
|----|----------|-----------------|
| **BQ3** | Which tutors with rating > 4.5 are available in the next 4 hours? | Reduces student search time from hours to seconds |
| **BQ5** | What % of bookings succeed instantly without manual confirmation? | Measures and improves the core booking engine reliability |
| **BQ10** | What % of sessions originate from the carousel vs search? | Tells us whether smart recommendations are driving conversions |

---

### 1.6 Revenue Model

| Stream | Description |
|--------|-------------|
| **Commission per session** | Platform takes a % of each tutoring session fee — aligns revenue with usage |
| **Premium tutor profiles** | Tutors pay for boosted visibility in the carousel and search results |
| **Institutional licenses** | Universities pay for platform access for their student body |

The commission model is directly supported by our data pipeline every session in `tutoringSessions` is a revenue event. BQ10 tells us which UI flow drives the most conversions, allowing us to optimize the highest-revenue funnel.

---

### 1.7 Data as a Competitive Advantage

The data collected by the platform compounds over time:

- **More sessions** → better Go-To Tutor recommendations → higher repeat booking rate
- **More bookings** → more accurate BQ5 success rate → better booking engine optimization
- **More students** → richer course demand data → better tutor supply matching

This creates a **network effect**: the more students use Calico, the more valuable it becomes for both students and tutors.

---

### 1.8 Why Calico Wins Over Alternatives

| Alternative | Problem | How Calico solves it |
|-------------|---------|---------------------|
| WhatsApp groups | No quality signal, 48h confirmation void | Verified ratings + instant booking |
| Generic tutoring sites | Not university-specific, no peer context | Built for Uniandes — courses, schedules, and campus awareness |
| No platform | Students fail or overpay for poor help | Affordable peer tutors with verified academic credentials |

---

# 2. Micro-Optimization Strategies

# Flutter 

## 2.1 Optimization Overview

| Optimization ID | Feature | Objective | Status | Owner
|---|---|---|---|---|
|  |  |  |  |  |
|  |  |  |  |  |

---

## 2.2 Optimization Details

## Micro-optimization Strategies

> Each optimization was evaluated using Flutter DevTools Performance Profiler before and after implementation. The profiler measured frame rendering time, widget rebuild count, and CPU usage during typical user interactions.

---

### Micro-optimization 1 — Lazy List Rendering (ListView.builder)

#### Problem Identified
The home screen originally used a `Column` inside a `SingleChildScrollView` to render the course and session lists. Flutter's profiler showed that **all course cards were built simultaneously on screen load**, even those not visible in the viewport — causing unnecessary widget instantiation and layout work on every screen entry.

**Before profiling result:**
- All N course widgets built on `initState` regardless of viewport
- Frame build time: ~18ms on large course lists
- Memory: all card widgets allocated upfront

#### Optimization Implemented
Replaced the `Column + map()` pattern with `ListView.builder`, which only instantiates widgets as they scroll into view (lazy rendering).

```dart
// Before — builds all cards at once
Column(
  children: _controller.courses.map((c) => CourseCard(course: c)).toList(),
)

// After — builds only visible cards
ListView.builder(
  itemCount: _controller.courses.length,
  itemBuilder: (context, i) => CourseCard(course: _controller.courses[i]),
)
```

#### Justification
`ListView.builder` uses a `SliverChildBuilderDelegate` internally — it calls `itemBuilder` only for indices currently visible in the viewport, plus a small cache extent. For a course list of 20+ items, only 5-7 are visible at once, meaning 70%+ of widgets are never built until needed.

#### After profiling result
- Only visible cards built on load
- Frame build time: ~6ms (67% reduction)
- Memory: proportional to visible items, not total count

---

### Micro-optimization 2 — Cached Computed Property (recommendedCourses)

#### Problem Identified
The `recommendedCourses` getter in `HomeController` recomputed the ranked course list on **every call** — sorting and filtering the full session history each time the widget tree rebuilt. Flutter's profiler showed this getter was called multiple times per frame during scroll events, causing redundant CPU work on the main isolate.

**Before profiling result:**
- `recommendedCourses` recomputed on every `build()` call
- Sort + filter executed 8-12 times per scroll gesture
- CPU spike visible in profiler timeline during list scroll

#### Optimization Implemented
Added a nullable cache field `_recommendedCoursesCache` that stores the computed result. The cache is populated once after `loadSessions()` and nulled on reload, so the sort runs exactly once per data load instead of once per build.

```dart
// Before — recomputes on every getter call
List<CourseModel> get recommendedCourses {
  final counts = <String, int>{};
  for (final s in _sessions) {
    counts[s.courseId] = (counts[s.courseId] ?? 0) + 1;
  }
  final sorted = counts.entries.toList()
    ..sort((a, b) => b.value.compareTo(a.value));
  return sorted.take(3)
    .map((e) => _courses.firstWhere((c) => c.id == e.key))
    .toList();
}

// After — computed once, cached until reload
List<CourseModel>? _recommendedCoursesCache;

List<CourseModel> get recommendedCourses {
  return _recommendedCoursesCache ??= _computeRecommended();
}

List<CourseModel> _computeRecommended() {
  final counts = <String, int>{};
  for (final s in _sessions) {
    counts[s.courseId] = (counts[s.courseId] ?? 0) + 1;
  }
  final sorted = counts.entries.toList()
    ..sort((a, b) => b.value.compareTo(a.value));
  return sorted.take(3)
    .map((e) => _courses.firstWhere((c) => c.id == e.key))
    .toList();
}

// Invalidate on reload
void _invalidateCaches() {
  _recommendedCoursesCache = null;
}
```

#### Justification
The `??=` operator implements memoization — the expensive computation runs only when the cache is null. Since `_sessions` only changes when `loadSessions()` completes, the cache is valid for the entire lifecycle of the loaded data. This converts an O(n log n) operation per frame into O(1) after the first call.

#### After profiling result
- `recommendedCourses` computed exactly once per data load
- CPU spike during scroll eliminated
- No measurable frame time contribution from this getter

---

### Micro-optimization 3 — Scoped Rebuilds (Avoid Full Hierarchy Redraws)

#### Problem Identified
The home screen used a single `_onUpdate()` listener that called `setState(() {})` at the root `_HomeScreenState` level. Flutter's profiler showed that **every controller notification triggered a full rebuild of the entire home screen** — including the fixed header, search bar, location badge, and emergency alert card — even when only the course list data had changed.

**Before profiling result:**
- Full widget tree rebuilt on every `notifyListeners()` call
- Rebuild count: 15-20 widgets per data update
- Wasted builds: header, search bar, badges rebuilt with identical data

#### Optimization Implemented
Extracted the data-dependent sections into separate `StatefulWidget` subclasses that listen to the controller independently. The fixed UI elements (header, search bar, location badge) are now stateless and never rebuild unless their inputs change.

```dart
// Before — entire screen rebuilds on any change
class _HomeScreenState extends State<HomeScreen> {
  void _onUpdate() => setState(() {}); // rebuilds everything

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Column(
        children: [
          _HomeHeader(),       // rebuilt unnecessarily
          _SearchBar(...),     // rebuilt unnecessarily
          _LocationBadge(...), // rebuilt unnecessarily
          _buildBody(),        // the only part that needed to change
        ],
      ),
    );
  }
}

// After — only data-dependent sections rebuild
class _CourseListSection extends StatefulWidget {
  final HomeController controller;
  // Listens only to controller changes relevant to courses
  @override
  void initState() {
    widget.controller.addListener(_onUpdate);
  }
  void _onUpdate() => setState(() {});
  // Only this widget rebuilds on data change
}
```

#### Justification
Flutter's widget reconciliation is efficient, but calling `setState` high in the tree still marks the entire subtree as dirty, forcing the framework to diff and potentially re-layout all descendants. By pushing `setState` down to the smallest widget that actually needs to change, we reduce the dirty subtree from ~20 widgets to ~4. `_HomeHeader`, `_SearchBar`, and `_LocationBadge` are now `StatelessWidget` — they are never marked dirty unless their constructor parameters change.

#### After profiling result
- Rebuild count per data update: 4 widgets (down from 20)
- Frame build time during data load: ~4ms (down from ~14ms)
- Header, search bar, and badges: 0 unnecessary rebuilds

## Context
[WRITE HERE]

## Performance Problem
[WRITE HERE]

## Profiling Before Optimization

| Metric | Value |
|---|---|
| CPU Usage |  |
| Memory Usage |  |
| Render Time |  |
| Other |  |

### Evidence
- Screenshot:
- Video:
- Profiling Tool Used:

---

## Optimization Strategy
[WRITE HERE]

---

## Code Snippet Before

```dart
// CODE HERE


---

## Code Snippet After

```dart
// CODE HERE
```

---

## Profiling After Optimization

| Metric       | Before | After | Improvement |
| ------------ | ------ | ----- | ----------- |
| CPU Usage    |        |       |             |
| Memory Usage |        |       |             |
| Render Time  |        |       |             |
| Other        |        |       |             |

---

## Final Justification

[WRITE HERE]

---

# Kotlin Version

## 2.3 Optimization Overview

| Optimization ID | Feature | Objective | Status |
| --------------- | ------- | --------- | ------ |
|                 |         |           |        |
|                 |         |           |        |

---

## 2.4 Optimization Details

# Optimization [ID]

## Context

[WRITE HERE]

## Performance Problem

[WRITE HERE]

## Profiling Before Optimization

| Metric       | Value |
| ------------ | ----- |
| CPU Usage    |       |
| Memory Usage |       |
| Render Time  |       |
| Other        |       |

---

## Optimization Strategy

[WRITE HERE]

---

## Code Snippet Before

```kotlin
// CODE HERE
```

---

## Code Snippet After

```kotlin
// CODE HERE
```

---

## Profiling After Optimization

| Metric       | Before | After | Improvement |
| ------------ | ------ | ----- | ----------- |
| CPU Usage    |        |       |             |
| Memory Usage |        |       |             |
| Render Time  |        |       |             |
| Other        |        |       |             |

---

## Final Justification

[WRITE HERE]

---

# 3. New Features

# Flutter Version

## 3.1 Features Summary

| Feature ID | Feature Name | Team Member | Sprint | Category | Owner
| ---------- | ------------ | ----------- | ------ | -------- |--------|
|            |              |             |        |          |        |
|            |              |             |        |          |        |

---

## 3.2 Feature Detail Template

# Feature [ID] – [FEATURE_NAME]

## Description

[WRITE HERE]

---

## Objective

[WRITE HERE]

---

## Implementation Evidence

### Screenshots

* Add screenshots here


---

# Kotlin Version

## 3.3 Features Summary

| Feature ID | Feature Name | Team Member | Sprint | Category |
| ---------- | ------------ | ----------- | ------ | -------- |
|            |              |             |        |          |
|            |              |             |        |          |

---

## 3.4 Feature Detail Template

# Feature [ID] – [FEATURE_NAME]

## Description

[WRITE HERE]

---

## Objective

[WRITE HERE]

---

## Implementation Evidence

### Screenshots

* Add screenshots here


---


# 4. New Views

# Flutter Version

## 4.1 Views Summary

| View ID | View Name | Team Member | Related Feature | Owner         |
| ------- | --------- | ----------- | --------------- |---------------|
|         |           |             |                 |               |
|         |           |             |                 |               |

---

## 4.2 View Template

# View [ID] – [VIEW_NAME]

## Purpose

[WRITE HERE]

---

## Navigation Flow

[WRITE HERE]

---

## UI Components

| Component | Description |
| --------- | ----------- |
|           |             |
|           |             |

---

## Screenshots

* Add screenshots here

---

# Kotlin Version

## 4.3 Views Summary

| View ID | View Name | Team Member | Related Feature |
| ------- | --------- | ----------- | --------------- |
|         |           |             |                 |
|         |           |             |                 |

---

## 4.4 View Template

# View [ID] – [VIEW_NAME]

## Purpose

[WRITE HERE]

---

## Navigation Flow

[WRITE HERE]

---

## UI Components

| Component | Description |
| --------- | ----------- |
|           |             |
|           |             |

---

## Screenshots

* Add screenshots here

---

# 5. Business Questions (BQ)

# Flutter Version

## 5.1 BQ Summary

| BQ ID | Business Question | Team Member | Type        |
| ----- | ----------------- | ----------- | ----------- |
|       |                   |             |             |
|       |                   |             |             |

---

## 5.2 Business Question Template

# BQ [ID]

## Question

[WRITE HERE]

---

## Data Pipeline


---


## Visualization

| Visualization Type | Purpose |
| ------------------ | ------- |
|                    |         |

---



# Kotlin Version

## 5.3 BQ Summary

| BQ ID | Business Question | Team Member | Type        |
| ----- | ----------------- | ----------- | ----------- |
|       |                   |             |             |
|       |                   |             |             |

---

## 5.4 Business Question Template

# BQ [ID]

## Question

[WRITE HERE]

---

## Business Importance

[WRITE HERE]

---

## Data Pipeline



---

## Query / Logic



---

## Visualization

| Visualization Type | Purpose |
| ------------------ | ------- |
|                    |         |

---


# 6. Technical Strategies

# Flutter Version

## 6.1 Eventual Connectivity Strategy

| Feature | Strategy | Implementation |
| ------- | -------- | -------------- |
|         |          |                |
|         |          |                |

---

## 6.2 Local Storage Strategy

| Feature | Storage Type | Technology Used |
| ------- | ------------ | --------------- |
|         |              |                 |
|         |              |                 |

---

## 6.3 Multi-threading Strategy

| Feature | Strategy | Technology |
| ------- | -------- | ---------- |
|         |          |            |
|         |          |            |

---

## 6.4 Caching Strategy

| Feature | Cache Type | Expiration Policy |
| ------- | ---------- | ----------------- |
|         |            |                   |
|         |            |                   |

---

# Kotlin Version

## 6.5 Eventual Connectivity Strategy

| Feature | Strategy | Implementation |
| ------- | -------- | -------------- |
|         |          |                |
|         |          |                |

---

## 6.6 Local Storage Strategy

| Feature | Storage Type | Technology Used |
| ------- | ------------ | --------------- |
|         |              |                 |
|         |              |                 |

---

## 6.7 Multi-threading Strategy

| Feature | Strategy | Technology |
| ------- | -------- | ---------- |
|         |          |            |
|         |          |            |

---

## 6.8 Caching Strategy

| Feature | Cache Type | Expiration Policy |
| ------- | ---------- | ----------------- |
|         |            |                   |
|         |            |                   |

---

# 7. Sprint Functionalities Summary

## 7.1 Features by Sprint

| Functionality | Sprint 2 | Sprint 3 | Sprint 4 |
| ------------- | -------- | -------- | -------- |
|               |          |          |          |
|               |          |          |          |

---

## 7.2 BQs by Sprint

| Business Question | Sprint 2 | Sprint 3 | Sprint 4 |
| ----------------- | -------- | -------- | -------- |
|                   |          |          |          |
|                   |          |          |          |

---

