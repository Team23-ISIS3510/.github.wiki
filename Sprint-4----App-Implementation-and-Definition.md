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
| BQ16 | What is the weekly percentage of tutors who use the history view feature? | Helps measure adoption and engagement of the history analytics feature among tutors |

---

### 1.6 Revenue Model

| Stream | Description |
|--------|-------------|
|  |  |
| |  |
|  |  |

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

# 2.1 Flutter 

## 2.1.1 Optimization Overview

| Optimization ID | Feature | Objective | Status | Owner
|---|---|---|---|---|
|  |  |  |  |  |
|  |  |  |  |  |

---

## 2.1.2 Optimization Details

## Micro-optimization Strategies

> Each optimization was evaluated using Flutter DevTools Performance Profiler before and after implementation. The profiler measured frame rendering time, widget rebuild count, and CPU usage during typical user interactions.

---

### Micro-optimization 1 — Lazy List Rendering (ListView.builder)
> Implemented by Maria Lucia Benavides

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
> Implemented by Maria Lucia Benavides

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


---

### Micro-optimization 3 — Scoped Rebuilds (Avoid Full Hierarchy Redraws)
> Implemented by Maria Lucia Benavides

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

---

### Micro-optimization 4 — const Constructors on Static Widgets
> Implemented by Paola Catherine Jimenez Jaque

#### Problem Identified
Flutter's profiler showed that static widgets with no dynamic data — such as `_HomeHeader`, section titles, empty state views, and icon widgets — were being **reinstantiated on every rebuild** even though their content never changes. Without `const`, Flutter cannot short-circuit the widget instantiation and must allocate new objects on every frame.

**Before profiling result:**
- Static widgets rebuilt on every `notifyListeners()` call
- Object allocation visible in DevTools Memory tab on each rebuild
- Widgets like `AppLogo`, `SectionHeader`, `EmptyStateView` created fresh each frame

#### Optimization Implemented
Added `const` keyword to all widget constructors and their call sites where the widget has no dynamic parameters.

```dart
// Before — new object created on every rebuild
_HomeHeader()
SectionHeader('Courses')
EmptyStateView('No courses found')
Icon(Icons.search, color: AppColors.brown, size: 24)

// After — Flutter reuses the same object, zero allocation
const _HomeHeader()
const SectionHeader('Courses')
const EmptyStateView('No courses found')
const Icon(Icons.search, color: AppColors.brown, size: 24)
```

#### Justification
When a widget is marked `const`, Dart canonicalizes it at compile time — the same instance is reused across rebuilds. Flutter's element reconciliation detects that the widget reference is identical and skips the build entirely. This is the lowest-effort, highest-impact optimization available in Flutter — zero runtime cost, zero logic change.


---

### Micro-optimization 5 — Debounced Search Input
> Implemented by Paola Catherine Jimenez Jaque

#### Problem Identified
The tutor search screen triggered a new API call and cache lookup on **every keystroke** in the search text field. Flutter's profiler showed that typing "Cálculo" (7 characters) fired 7 consecutive search calls — 6 of which were immediately discarded when the next character arrived. This caused redundant network requests, unnecessary cache writes, and visible loading flicker on each keystroke.

**Before profiling result:**
- 1 API call fired per keystroke
- Typing a 7-character query = 7 network requests
- Loading spinner flickered on every character typed
- Cache filled with partial query results that were never used again

#### Optimization Implemented
Added a `Timer`-based debounce in `TutorSearchController` that delays the search execution by 400ms after the last keystroke. If a new character arrives before the timer fires, the previous timer is cancelled and reset.

```dart
// Before — fires search on every keystroke
TextField(
  onChanged: (query) => _controller.search(query),
)

// After — debounced, fires only after 400ms of inactivity
Timer? _debounceTimer;

void _onSearchChanged(String query) {
  _debounceTimer?.cancel();
  _debounceTimer = Timer(const Duration(milliseconds: 400), () {
    _controller.search(query);
  });
}

@override
void dispose() {
  _debounceTimer?.cancel(); // prevent timer fire after widget disposal
  super.dispose();
}
```

#### Justification
A 400ms debounce window matches typical human typing speed — most users pause naturally between words or after completing a name. This converts O(n) API calls per query (where n = characters typed) into O(1) — exactly one call per completed search intent. The timer is cancelled in `dispose()` to prevent a call firing after the widget is removed from the tree.


---

### Micro-optimization 6 — RepaintBoundary on Heavy Animated Widgets
> Implemented by Paola Catherine Jimenez Jaque

#### Problem Identified
The `_ContextAwareBanner` uses `AnimatedContainer` to transition colors based on time of day. Flutter's profiler showed that every time the banner's animation ticked, it **triggered a repaint of the entire home screen** — including the course list and session cards below it — because they shared the same render layer.

**Before profiling result:**
- Banner animation caused full-screen repaint on every tick
- Repaint regions visible in DevTools (Highlight Repaints enabled)
- Course list and session cards repainted unnecessarily during banner transition

#### Optimization Implemented
Wrapped `_ContextAwareBanner` in a `RepaintBoundary` widget, isolating it into its own render layer so its animation repaints only its own subtree.

```dart
// Before — banner animation repaints entire screen
_ContextAwareBanner(
  title: ContextAwareHelper.getTitle(),
  message: ContextAwareHelper.getMessage(...),
  icon: ContextAwareHelper.getIcon(),
  backgroundColor: ContextAwareHelper.getBackgroundColor(),
  accentColor: ContextAwareHelper.getAccentColor(),
),

// After — banner repaint isolated to its own layer
RepaintBoundary(
  child: _ContextAwareBanner(
    title: ContextAwareHelper.getTitle(),
    message: ContextAwareHelper.getMessage(...),
    icon: ContextAwareHelper.getIcon(),
    backgroundColor: ContextAwareHelper.getBackgroundColor(),
    accentColor: ContextAwareHelper.getAccentColor(),
  ),
),
```

#### Justification
`RepaintBoundary` promotes its child to a separate compositing layer in Skia/Impeller. When the banner animates, only that layer is repainted and re-composited — the course list and session cards below it are untouched. This is especially impactful for animations that run continuously or frequently, since every saved repaint directly reduces GPU work.

---

# 2.2 Kotlin Version

## 2.2.1 Optimization Overview

| Optimization ID | Feature | Objective | Status |
| --------------- | ------- | --------- | ------ |
|                 |         |           |        |
|                 |         |           |        |

---

## 2.2.2 Optimization Details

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

# 3.1 Flutter Version

## 3.1.1 Features Summary

| Feature ID | Feature Name | Team Member | Sprint | Category | Owner
| ---------- | ------------ | ----------- | ------ | -------- |--------|
|            |              |             |        |          |        |
|            |              |             |        |          |        |

---
## New Feature: 
### Feature Description

---

### 3.1.2 Multi-threading

---

### 3.1.3 Local Storage

---

### Business Value

---

## New Feature: Tutor Search with Filters
> Implemented by Paola Catherine Jimenez Jaque

### Feature Description

A new dedicated search screen that allows students to search for tutors by course, filter by rating, location (virtual/in-person), and price. The screen is accessible from the home screen and provides a richer discovery experience than the carousel.

---

### 3.1.4 Caching Strategy

#### What it does
When a student searches for tutors for a given course, the result is stored in an LRU Cache keyed by the search parameters. If the same search is performed again within 5 minutes, the cached result is returned instantly without a network call. This avoids redundant API calls for repeated or back-navigated searches.

#### Implementation

| Field | Detail |
|-------|--------|
| **Cache structure** | `LRUCache<String, List<AvailableTutorModel>>` — reuses the existing LRU implementation from `lib/core/cache/lru_cache.dart` |
| **Cache key** | Composite key: `"search_${courseId}_${minRating}_${locationType}"` — unique per search parameter combination |
| **maxSize** | 10 entries — covers the typical number of distinct searches in a session |
| **TTL** | 5 minutes — tutor availability changes frequently; longer TTL would show stale slots |
| **Cache hit** | Result returned instantly with no network call. A subtle `'Showing cached results'` label is hidden from the user unless they tap a refresh button |
| **Cache miss** | API called, result cached, returned to UI |
| **Invalidation** | Cache cleared after a successful booking so the next search reflects the updated availability |

#### Why LRU over alternatives
A simple `HashMap` would grow unbounded. A TTL-only cache without LRU would keep rarely used entries while evicting nothing. LRU ensures the most recently used searches stay in memory while old ones are evicted automatically when `maxSize` is reached.

```dart
// Cache key construction
String _cacheKey(String courseId, double minRating, String locationType) =>
  'search_${courseId}_${minRating}_$locationType';

// In TutorSearchRepositoryImpl
Future<List<AvailableTutorModel>> searchTutors({
  required String courseId,
  double minRating = 4.0,
  String locationType = 'all',
}) async {
  final key = _cacheKey(courseId, minRating, locationType);

  // Check cache first
  final cached = _cache.get(key);
  if (cached != null) return cached;

  // Cache miss — fetch from API
  final results = await _apiClient.get(
    '/analytics/bookable-tutors',
    query: {
      'course': courseId,
      'minRating': minRating.toString(),
    },
  );

  final tutors = (results['tutors'] as List)
    .map((t) => AvailableTutorModel.fromJson(t))
    .where((t) => locationType == 'all' ||
      (locationType == 'virtual' && t.location.toLowerCase() == 'virtual') ||
      (locationType == 'inperson' && t.location.toLowerCase() != 'virtual'))
    .toList();

  _cache.put(key, tutors);
  return tutors;
}
```

---

### 3.1.5 Eventual Connectivity Strategy

#### What it does
When a student opens the tutor search screen without internet, the app serves the last cached search results instead of an error screen. A connectivity banner notifies the user they are offline. When internet returns, the screen automatically refreshes with fresh data.

#### Implementation

| Field | Detail |
|-------|--------|
| **Connectivity detection** | `StreamSubscription<List<ConnectivityResult>>` on `Connectivity().onConnectivityChanged` |
| **Offline behavior** | Serves last cached search result from LRU Cache. Shows orange `'Offline — showing saved results'` banner. Search filters are disabled while offline. |
| **Online behavior** | Normal API call, result cached, banner hidden |
| **On reconnect** | `StreamSubscription` detects reconnect → auto-triggers `searchTutors()` with last used parameters → refreshes results silently |
| **No cache available** | If the student opens the screen offline with no prior search cached, shows `'No internet connection — search unavailable offline'` with a retry button |
| **Anti-patterns avoided** | No polling · No blocking UI · StreamSubscription cancelled in `dispose()` to prevent memory leaks |

```dart
// TutorSearchScreen
late StreamSubscription _connectivitySub;
bool _isOffline = false;
Map<String, dynamic>? _lastSearchParams;

@override
void initState() {
  super.initState();
  _connectivitySub = Connectivity()
    .onConnectivityChanged
    .listen((results) {
      final offline = results.every(
        (r) => r == ConnectivityResult.none);
      setState(() => _isOffline = offline);

      // Auto-refresh on reconnect with last used params
      if (!offline && _lastSearchParams != null) {
        _search(_lastSearchParams!);
      }
    });
}

@override
void dispose() {
  _connectivitySub.cancel(); // prevent setState-after-dispose
  super.dispose();
}

Future<void> _search(Map<String, dynamic> params) async {
  _lastSearchParams = params;
  setState(() => _isLoading = true);

  try {
    final results = await _repository.searchTutors(
      courseId: params['courseId'],
      minRating: params['minRating'],
      locationType: params['locationType'],
    );
    setState(() {
      _results = results;
      _isLoading = false;
    });
  } catch (_) {
    // Offline — LRU cache fallback handled in repository
    setState(() => _isLoading = false);
  }
}
```

#### Behavior by network state

| Online | Offline | On Reconnect |
|--------|---------|-------------|
| Normal API call. Result cached in LRU. Results shown. | Last LRU cache entry served. Orange offline banner shown. Filters disabled. | StreamSubscription fires → auto re-search with last params → fresh results loaded silently. |

---

### Business Value

- Students can discover tutors beyond the 4-hour carousel window
- Repeated searches are served instantly from cache — better UX on slow campus WiFi
- Offline support ensures students on weak connections can still browse previously loaded results
- Filter by location enables the location-aware context feature to extend into explicit search

---

# 3.2 Kotlin Version

## 3.2.1 Features Summary

| Feature ID | Feature Name | Team Member | Sprint | Category |
|:---|:---|:---|:---|:---|
| F001 | Secure Multi-Provider Auth (Firebase Email/Password + Google Login) | Daniel Camilo Quimbay Velazquez | 1 | Authentication |
| F002 | Profile Management (Triple-Layer Cache: LRU, Disk, Network) | Daniel Camilo Quimbay Velazquez | 1 | User Profile |
| F003 | Course Catalog & Application (Offline support with SQLite) | Daniel Camilo Quimbay Velazquez | 3 | Courses |
| F004 | Availability Management (CRUD for time slots) | Daniel Camilo Quimbay Velazquez | 3 | Availability |
| F005 | Shake-to-Report Bug (Accelerometer + email intent) | Daniel Camilo Quimbay Velazquez | 4 | Sensor Feature |
| F006 | Session Overview (Incoming and upcoming sessions) | Nikol Katherin Rodriguez Ortiz | 2 | Home Page |
| F007 | Occupancy Analysis (Workload vs. available slots analysis) | Nikol Katherin Rodriguez Ortiz | 2 | Home Page |
| F008 | Tutor Recommendations (Collaborative filtering based on booking history) | Daniel Camilo Quimbay Velazquez | 3 | Home Page |
| F009 | Stability Dashboard (Telemetry: crash-free sessions, API latency) | Daniel Camilo Quimbay Velazquez | 4 | Analytics |
| F010 | Session History (Last 2 and next 2 tutoring sessions) | Daniel Camilo Quimbay Velazquez | 4 | External Service |
| F011 | Google Authentication (Sign-up and login with Google) | Nikol Katherin Rodriguez Ortiz | 2 | Authentication |
| F012 | Past Tutoring History (Complete history of past tutoring sessions) | Nikol Katherin Rodriguez Ortiz | 4 | Tutor History |

---

## 3.2.2 Feature Detail Template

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

# 4.1 Flutter Version

## 4.1.1 Views Summary

| View ID | View Name | Team Member | Related Feature | Owner         |
| ------- | --------- | ----------- | --------------- |---------------|
|         |           |             |                 |               |
|         |           |             |                 |               |

---
### 4.1.2 Tutor Search Screen

#### View Description

A dedicated tutor discovery screen accessible from the bottom navigation bar (Search tab). Students can search tutors by name, filter by Price, Location, Course, and Rating, and browse a ranked list of available tutors. An Auto-Assign option is available for students who want the best match selected automatically.

---

#### UI Components

| Component | Description |
|-----------|-------------|
| **Search bar** | Text field to search tutors by name in real time |
| **Filter chips** | Four tappable pills: Price, Location, Course, Rating — each opens a filter selector |
| **Auto-Assign row** | Quick action that automatically selects the best available tutor based on active filters |
| **Tutor list** | Vertical scrollable list showing tutor avatar, name, and rating |
| **Bottom navigation** | Search tab (index 1) highlighted when on this screen |

---

#### Screen Behavior

| State | Behavior |
|-------|---------|
| **Default** | Shows all available tutors sorted by rating DESC |
| **Searching** | Filters list in real time by tutor name using `compute()` (Isolate) |
| **Filter applied** | List updates to show only tutors matching the selected filter combination |
| **Auto-Assign tapped** | Selects the top-rated tutor with the earliest available slot|
| **Offline** | Orange banner shown. Last cached results served. Filters and search disabled. |
| **No results** | Empty state with message and suggestion to clear filters |
| **Tutor tapped** | Opens `BookingBottomSheet` with tutor, studentId, and courseId |

---

<img width="30%" alt="image" src="https://github.com/user-attachments/assets/902ef37a-e29f-457e-95ee-c08e0a00eb25" />

---

# Kotlin Version

## 4.1.3 Views Summary

| View ID | View Name | Team Member | Related Feature |
| ------- | --------- | ----------- | --------------- |
|         |           |             |                 |
|         |           |             |                 |

---

## 4.1.4 View Template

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

# 5.1 Flutter Version

## 5.1 BQ Summary

| BQ ID | Business Question | Team Member | Type        |
| ----- | ----------------- | ----------- | ----------- |
|       |                   |             |             |
|       |                   |             |             |

---

### 5.2 BQ9 – Tutor Profile Optimization Usage
**Question:** How often do tutors use profile optimization tools, and which elements are most frequently updated?
> Implemented by Paola Catherine Jimenez Jaque

#### Type of BQ
This is a **Type 3 Business Question (Monitoring & Retention)** because it:
- Tracks tutor engagement with the platform over time
- Identifies which profile fields tutors consider most important
- Helps the platform understand which optimization tools drive tutor retention

#### How the Question is Answered

**Core Logic**
- Every time a tutor updates their profile via `PATCH /users/:id`, the updated fields are logged to a `profile_updates` collection in Firestore
- Each document stores which fields were changed, the tutorId, and a timestamp
- The analytics endpoint aggregates these logs to count update frequency per field

**Processing Steps**

| Step | Layer | Description |
|------|-------|-------------|
| 1. Event capture | Bronze | Every `PATCH /users/:id` request logs the updated field names to `profile_updates` collection |
| 2. Aggregation | Silver | `GET /analytics/profile-update-stats` queries `profile_updates`, groups by field name, counts occurrences |
| 3. Ranking | Silver | Fields sorted by update frequency DESC |
| 4. Visualization | Gold | Dashboard bar chart showing update count per field |

#### Derived Metrics

| Metric | Formula |
|--------|---------|
| **Updates per field** | COUNT(profile_updates where field = X) |
| **Most updated field** | field with MAX(count) |
| **Total profile updates** | COUNT(all profile_updates documents) |
| **Active tutors** | COUNT(DISTINCT tutorId in profile_updates) |

#### Pipeline Architecture

| Layer | Contents |
|-------|----------|
| **Bronze** | `profile_updates` collection — raw log documents with `tutorId`, `fields[]`, `timestamp` |
| **Silver** | Group by field name → COUNT per field → sort DESC |
| **Gold** | AGGREGATE → SHAPE → WRAP → SERVE `GET /analytics/profile-update-stats` → Dashboard bar chart |

#### Architectural Location

```
analytics → profileUpdateStats (BQ9)
users → user.service → updateUser() → logs to profile_updates
```

#### Data Logged per Update

```typescript
// Logged on every PATCH /users/:id
await db.collection('profile_updates').add({
  tutorId: userId,
  fields: Object.keys(updateDto), // e.g. ['bio', 'hourlyRate']
  timestamp: new Date(),
});
```

#### Visualization Justification
- Included in the existing dashboard alongside other system metrics
- Bar chart clearly shows which fields tutors update most — actionable for product decisions
- Connects directly to the backend via `GET /analytics/profile-update-stats` — realtime, no files

#### Business Value
- Identifies which profile features tutors value most
- Informs which optimization tools to improve or promote
- Tracks tutor engagement with the platform over time
- Higher profile update frequency correlates with more active tutors

#### Rationale
The pipeline follows a **Bronze → Silver → Gold architecture**:

- **Bronze Layer**
  - Raw collection: `profile_updates`
  - Each document logged at the moment of a PATCH request
  - No hardcoded data — every log is a real tutor action

- **Silver Layer**
  - Firestore query groups documents by field name
  - In-memory aggregation counts occurrences per field
  - Sorts by frequency DESC

- **Gold Layer**
  - **AGGREGATE**: COUNT per field + DISTINCT tutor count
  - **SHAPE**: ranked array of `{ field, count }` objects
  - **WRAP**: API response with metadata
  - **SERVE**: `GET /analytics/profile-update-stats` → Dashboard

#### Analytics Pipeline Diagram

<img width="35%" alt="image" src="https://github.com/user-attachments/assets/93d03cc4-62f5-43ae-9069-af52a48d4083" />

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

