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

Calico generates revenue through a **commission-based model** applied to each successfully completed tutoring session. The platform retains a **15% service fee** from the total session price paid by the student, while the remaining 85% is transferred directly to the tutor. This model aligns incentives: tutors earn more by delivering high-quality sessions that encourage repeat bookings, and the platform scales its revenue naturally with transaction volume. No subscription fees or upfront costs are charged to either party, lowering the barrier to adoption. Future revenue streams may include **promoted tutor listings** (featured profiles in search results) and **analytics dashboards** for tutors (premium insights on booking patterns and student preferences). During the initial launch phase, all commissions are waived to accelerate user acquisition and marketplace liquidity.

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

## 2. Micro-Optimization Strategies

### 2.1 Flutter 

#### 2.1.1 Optimization Overview

| Optimization ID | Feature | Objective | Status | Owner |
|---|---|---|---|---|
| OPT-FL-001 | Home — course and session listing | Replace eager list materialization with `ListView.builder` / `SliverList.builder` so only viewport items are built when Home opens. | Completed | Maria Lucia Benavides Domínguez |
| OPT-FL-002 | Home — "Recommended for you" section | Cache the computed recommended-courses list so the `recommendedCourses` getter is O(1) and `sort + take(3) + map + toList` never runs inside `build()`. | Completed | Maria Lucia Benavides Domínguez |
| OPT-FL-003 | Home — scoped rebuilds | Wrap only the course/session subtree in a `ListenableBuilder` so `notifyListeners()` does not rebuild the header, search bar, or context banner. | Planned | Maria Lucia Benavides Domínguez |
| OPT-FL-004 | `const` constructors on static widgets | Mark every parameter-less / parameter-stable widget (`_HomeHeader`, `SectionHeader`, `EmptyStateView`, static `Icon`s, etc.) `const` so Flutter canonicalizes them at compile time and skips rebuilds. | Completed | Paola Catherine Jimenez Jaque |
| OPT-FL-005 | Tutor search input | 400 ms `Timer`-based debounce on the search field so one API call fires per completed query intent instead of one per keystroke. | Completed | Paola Catherine Jimenez Jaque |
| OPT-FL-006 | Context-aware banner animation | Wrap `_ContextAwareBanner` in a `RepaintBoundary` so its `AnimatedContainer` ticks repaint only its own layer, not the full course list and session cards below it. | Completed | Paola Catherine Jimenez Jaque |

---

#### 2.1.2 Optimization Details

## Micro-optimization Strategies

> Each optimization was evaluated using Flutter DevTools Performance Profiler before and after implementation. The profiler measured frame rendering time, widget rebuild count, and CPU usage during typical user interactions.

---

## 2.1 Optimization Overview

| Optimization ID | Feature | Objective | Status | Owner |
|---|---|---|---|---|
| 1 | Home — course and session listing | Render only visible items (lazy lists) instead of building the entire list when opening the screen | Planned | Maria Lucia Benavides Domínguez |
| 2 | Home — "Recommended for you" section | Avoid recalculating and reassigning the recommended courses list on every widget rebuild | Planned | Maria Lucia Benavides Domínguez |
| 3 | Home — state and search | Limit rebuilds to the subtree that actually changes when the `HomeController` notifies updates (e.g. when filtering courses) | Planned | Maria Lucia Benavides Domínguez |

**Planned validation tools:** Flutter DevTools (Performance, CPU Profiler, rebuild tracking in debug mode) and Android Studio Profiler (memory and CPU in `--profile` mode), using repeatable scenarios: opening Home, prolonged scrolling, and fast typing in the course search bar.

---

## 2.2 Optimization Details

### Optimization 1 — Lazy Lists in Home

#### Context

The main screen (`HomeScreen`) contains courses, pending sessions, confirmed sessions, and a horizontal recommended carousel. It is the entry point after login and the most frequently scrolled view. In the current design, the scrollable body is built as a `ListView` whose children are expanded using the spread operator over collections (`..._controller.courses.map(...)`, and similarly for sessions). That pattern is acceptable for very small lists, but it scales poorly: Flutter must instantiate one widget per item even if it is not inside the viewport.

#### Performance Problem

When loading Home, the framework immediately builds all `CourseCard` and `SessionCard` widgets from the complete lists. This implies more work on the UI thread during the first frame after loading, higher memory pressure (more elements in the widget tree), and a greater chance of jank while scrolling, since the initial cost already consumed part of the frame budget. The problem becomes worse if the backend or demo seed returns many courses or sessions. In terms of micro-optimization concepts, this is equivalent to **creating unnecessary objects in a frequently executed path** (similar to allocating objects inside a loop or a drawing method executed on every frame).

#### Optimization Strategy

**Proposed design:** replace eager materialization with on-demand building:

- Use `ListView.builder`, `ListView.separated`, or a `CustomScrollView` with `SliverList` / `SliverChildBuilderDelegate` for the course, pending session, and confirmed session sections.
- Keep section headers (`SectionHeader`, offline banners, etc.) as slivers or fixed widgets outside builders whenever they do not depend on the list index.
- Preserve the horizontal recommended carousel with `ListView.separated` (which is already lazy per item); only standardize the pattern across the rest of the vertical scroll.

**Expected behavior:** when opening Home, only visible items plus a small scroll buffer are built; while scrolling, widgets are created and disposed in a bounded way. Business logic (`HomeController`, repositories, navigation to `CourseDetailScreen`) remains unchanged; only the list presentation layer is modified.

**Success criteria (to be measured through profiling):** lower memory peak when entering Home, reduced `build` time on the first frame with large lists, and a lower percentage of frames exceeding the 16 ms budget during fast scrolling.

#### Profiling Before Optimization

| Metric | Value |
|---|---|
| CPU Usage | High activity in the rendering pipeline during scroll: `drawFrame` → `PipelineOwner.flushLayout` / `flushPaint` dominate the flame chart (4172 samples in 1.7 s at 1973 Hz, sampling depth 126) |
| Memory Usage | Total 365.5 MB on device (Java 21.8 MB, Native 165 MB, Graphics 25.8 MB, Others 110.8 MB); 306,677 live allocations recorded during the Home scroll session, with `Matrix4` reaching 397 instances (13.3 KB) due to per-card transforms built up-front |
| Render Time | Raster jank detected on frame 1998: **Raster phase 76.6 ms** vs. UI phases Build 0.6 ms / Layout 0.5 ms / Paint 0.2 ms — frame ~77.9 ms, well above the 16 ms budget for 60 FPS |
| Other | "Raster Jank Detected" warning on Impeller engine during fast scroll; visible spikes around frames 1996–1999 while the rest of the timeline stays near 0 ms |

##### Evidence
- Screenshots: 
<img width="100%" height="100%" alt="Screenshot 2026-05-22 204308" src="https://github.com/user-attachments/assets/c611969d-8423-4346-8199-5fb37416440e" />
<img width="100%" height="100%" alt="Screenshot 2026-05-22 204610" src="https://github.com/user-attachments/assets/67e7e77a-008f-4a3c-81ba-6db292ec615b" />
<img width="100%" height="100%" alt="Screenshot 2026-05-22 204811" src="https://github.com/user-attachments/assets/81403dcd-73c5-4332-bb9c-2d8a4ed04b23" />

<img width="100%" height="100%" alt="Screenshot 2026-05-22 204516" src="https://github.com/user-attachments/assets/5581fd96-5dd5-49de-aa5a-66b05cb3f140" />

- Profiling Tool Used: Flutter DevTools (Performance, Memory, CPU Profiler) and Android Studio Profiler (Java/Kotlin Allocations) on a scroll test over the Home screen

---

#### Code Snippet Before

<img width="100%" height="100%" alt="Screenshot 2026-05-22 211717" src="https://github.com/user-attachments/assets/89a71e49-4daa-4dec-81a9-0bf33eb49f35" />
<img width="100%" height="100%" alt="Screenshot 2026-05-22 211656" src="https://github.com/user-attachments/assets/5a44c964-c972-4e55-b71d-1a05cc1ecbaf" />
<img width="100%" height="100%" alt="Screenshot 2026-05-22 211609" src="https://github.com/user-attachments/assets/2c868b70-9447-48f0-b85a-6dfa177b6d73" />
<img width="100%" height="100%" alt="Screenshot 2026-05-22 211513" src="https://github.com/user-attachments/assets/5b35b299-508b-4179-b2b2-4e5f814ce46e" />
<img width="100%" height="100%" alt="Screenshot 2026-05-22 211413" src="https://github.com/user-attachments/assets/b0fa2146-3a8e-4294-9bf5-5d6abb150765" />


---

#### Code Snippet After

<img width="100%" height="100%" alt="Screenshot 2026-05-22 212044" src="https://github.com/user-attachments/assets/56f2bec5-9eb1-47cc-b2ef-2f07842e0f70" />
<img width="100%" height="100%" alt="Screenshot 2026-05-22 212006" src="https://github.com/user-attachments/assets/3ef0fb7c-35ef-432d-95be-1b5f2a92df29" />
<img width="100%" height="100%" alt="Screenshot 2026-05-22 211945" src="https://github.com/user-attachments/assets/735bbc49-e5c5-4d02-8e2c-4370842c94a7" />
<img width="100%" height="100%" alt="Screenshot 2026-05-22 212111" src="https://github.com/user-attachments/assets/1c74a91b-e11c-4b2e-a1ee-45412d8eeff4" />
<img width="100%" height="100%" alt="Screenshot 2026-05-22 212234" src="https://github.com/user-attachments/assets/6aa5cacc-9b20-4a42-b813-ebd8e614afe0" />
<img width="100%" height="100%" alt="Screenshot 2026-05-22 212153" src="https://github.com/user-attachments/assets/698b93e6-2076-4cc9-83bf-3d84799fed0c" />

---

#### Profiling After Optimization

| Metric       | Before | After | Improvement |
| ------------ | ------ | ----- | ----------- |
| CPU Usage    | drawFrame / flushLayout / flushPaint dominate flame chart (4172 samples / 1.7 s) | Same rendering pipeline rooted at `drawFrame`, but much shorter: **478 samples / 1.6 s** at 1881 Hz | ~**88 % fewer CPU samples** for the same scroll scenario |
| Memory Usage | 365.5 MB total · 306,677 allocations · Matrix4 = 397 instances | Total **~230 MB** on device · Dart heap **11.9 MB** (Allocated 18.06 MB) · **Matrix4 = 29 instances (0.5 KB)** | Matrix4 instances reduced **~13×** (397 → 29); overall device memory **~−37 %** |
| Render Time  | Raster 76.6 ms on frame 1998 (UI Build 0.6 / Layout 0.5 / Paint 0.2 ms) | Most frames stay **< 7 ms**; worst observed frame (964) ~**17 ms** — one isolated slow frame, no sustained jank | Peak frame time **76.6 ms → ~17 ms** (~**4.5× faster**); 60 FPS average sustained |
| Other        | Raster Jank Detected during scroll (Impeller) | No "Raster Jank Detected" warning during the scroll session | Jank eliminated on the scroll path |

##### Evidence
- Screenshot: 
<img width="100%" height="100%" alt="Screenshot 2026-05-22 213545" src="https://github.com/user-attachments/assets/42afc25b-f76c-42e2-a545-bb75751471d2" />
<img width="100%" height="100%" alt="Screenshot 2026-05-22 213527" src="https://github.com/user-attachments/assets/5453ff95-1971-45a5-b0ef-592340864fce" />
<img width="100%" height="100%" alt="Screenshot 2026-05-22 213509" src="https://github.com/user-attachments/assets/64e6c667-c6c3-494d-8249-661fa3b4150f" />
<img width="100%" height="100%" alt="Screenshot 2026-05-22 213431" src="https://github.com/user-attachments/assets/1268d902-3908-46a3-bbb3-b73145306217" />

- Profiling Tool Used: Flutter DevTools (Performance, Memory, CPU Profiler) and Android Studio Profiler (Java/Kotlin Allocations) — same Home scroll scenario as the *Before* run



### Optimization 2 — Recommended Courses Cache

#### Context

The **"Recommended for you"** section is derived from the student's session history: sessions are counted by `courseId`, sorted, and the three most frequent courses are taken. The controller already uses `ArrayMap` for per-course counts (suitable for small collections and frequent reads, aligned with the **lightweight data structures** micro-optimization). However, the getter that exposes `recommendedCourses` still performs additional operations on every access: building an auxiliary `Map`, copying entries to a list, sorting, and mapping to entities.

In `HomeScreen`, that getter is invoked from `build` every time the screen is rebuilt.

#### Performance Problem

Any event that calls `notifyListeners()` on `HomeController` — data loading, isolate-based search completion, offline sync, tab change, etc. — triggers a new Home `build` and, with it, **a full recomputation of recommended courses even when sessions and courses have not changed**. Temporary lists and maps are created in a hot path (the widget tree's `build` method), which increases CPU work and pressure on the garbage collector with no benefit to the user.

#### Optimization Strategy

**Proposed design:** separate the **computation** from the **exposure** of recommended courses:

- Introduce a private field in `HomeController`, for example `_recommendedCourses`, materialized as `List<CourseEntity>` (ideally immutable or a defensive copy when exposed).
- Recompute that list only at explicit invalidation points: after `loadSessions`, `loadCourses`, or when the composition of `_sessions` / `_allCourses` changes in a way that affects the ranking. When invalidating `_sessionCountCache`, also recompute `_recommendedCourses` in the same flow.
- The public `recommendedCourses` getter will return the cached list without sorting or mapping on every read.
- Keep `ArrayMap` for the counts; the sort and `take(3)` happen once per invalidation, not once per frame.

**Expected behavior:** the UI still shows the same three recommended courses, but the cost of sorting and allocations disappears from the frequent rebuild path (e.g. when typing in the search bar).

**Success criteria (to be measured through profiling):** fewer CPU samples in `recommendedCourses`, `List.sort`, and `Map` creation during search or repeated rebuilds; more stable frames when typing in the search field.

#### Profiling Before Optimization

> Scenario: focus the Home search bar and **type/delete continuously for ~10 s**, forcing repeated rebuilds of the widget tree.

| Metric | Value |
|---|---|
| CPU Usage | Flame chart dominated by the `drawFrame` → `WidgetsBinding.drawFrame` → `BuildOwner.buildScope` → `Element.rebuild` chain with recurring work in `PipelineOwner.flushLayout` and `Element.update`: **4424 samples / 1.6 s** at 2754 Hz (sampling depth 130) |
| Memory Usage | Temporary allocation hotspots (`Map`, `List`, `Map.entries`) visible in Android Studio's "Find CPU Hotspots (Callback Sample)" view (7 active threads) — GC pressure on every keystroke |
| Render Time | High `build` cost on every keystroke: the `recommendedCourses` getter executes aux `Map` + `sort` + `take(3)` + `map → toList` on every rebuild |
| Other | `recommendedCourses` is recomputed once per `notifyListeners()` even when `_sessions` and `_allCourses` have not changed during the search session |

##### Evidence
- Screenshot: `microptimizations_2_before/Screenshot 2026-05-22 210845.png` (Android Studio Profiler — Find CPU Hotspots / Callback Sample), `Screenshot 2026-05-22 210945.png` (Flutter DevTools CPU Flame Chart — 4424 samples in 1.6 s)
- Video: —
- Profiling Tool Used: Flutter DevTools (CPU Profiler) and Android Studio Profiler (CPU Hotspots / Callback Sample) during a continuous ~10 s typing/deleting test on the Home search bar

---

#### Code Snippet Before

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/d637fbf9-ed4a-499d-b311-a8512aa184b5" />


---

#### Code Snippet After

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/d5979f77-671e-46c9-98a6-3c16acd9c85a" />
<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/0f9fb905-c49c-4ca8-9264-34ca948f0864" />


---

#### Profiling After Optimization

| Metric       | Before | After | Improvement |
| ------------ | ------ | ----- | ----------- |
| CPU Usage    | 4424 samples / 1.6 s in flame chart during 10 s of typing (buildScope / Element.rebuild dominant) | The `recommendedCourses` getter is now an **O(1)** field read — it disappears from the flame chart hotspots during typing; the tree keeps rebuilding but with no recommended-courses computation work | CPU work for computing recommendations eliminated from the hot `build` path (from N keystrokes × computation to **0** keystrokes × computation) |
| Memory Usage | Recurring `Map`/`List`/entries allocations per rebuild (hotspots across 7 threads) | The aux `Map`, entries list, and `toList(map)` allocations happen **only twice per session** (after `loadCourses` and `loadSessions`), not per keystroke; the cached list is built with `toList(growable: false)` to avoid the extra growth slot | GC pressure on every keystroke eliminated; less temporary-object churn |
| Render Time  | Expensive `build` due to recomputing `recommendedCourses` per keystroke | The Home `build` no longer includes `sort` + `take(3)` + `map` + `toList` — it just reads the cached field | More stable search-bar frames while typing; no recomputation cost per keystroke |
| Other        | `recommendedCourses` is recomputed on every `notifyListeners()` even without real changes to sessions/courses | The computation is triggered only at real invalidation points (`loadCourses`, `loadSessions`); the UI keeps showing the same 3 recommended courses | Recommendations computation goes from **once per frame** to **once per data load** |
---

### Micro-optimization  3 — Scoped Rebuilds in Home

#### Context

`HomeScreen` is a `StatefulWidget` that registers a global listener on `HomeController`. On every `notifyListeners()`, the `_onUpdate` callback runs `setState(() {})` over the **entire** screen. The header (logo, campus badge), the search bar, the contextual banner, and the scrollable body all share the same rebuild cycle.

Course search already delegates the heavy filtering to an isolate (`filterCoursesInIsolate`), but when the `Future` resolves the controller updates `_filteredCourses` and notifies again, triggering a full rebuild.

#### Performance Problem

UI parts that don't depend on the search result — header, `TextField`, contextual banner, unchanged offline indicators — are rebuilt just like the course list. In Flutter, every `setState` on the screen's root state invalidates a large subtree. This is analogous to **repainting or rebinding the entire hierarchy** when only a subset of the data changed (the principle of not repeating expensive work across the whole UI, comparable to avoiding `findViewById` / full redraws on Android).

The impact is most visible during **fast typing in the search bar**: many consecutive notifications multiply layout and `build` work on static widgets.

#### Optimization Strategy

**Proposed design:** scope the `Listenable` reach without changing the `ChangeNotifier` + repositories architecture:

- Extract the scrollable block (recommended + course/session lists) into a child widget that listens to `HomeController` through `ListenableBuilder` (or `AnimatedBuilder`) **only around that section**.
- Keep in the `HomeScreen` `State` only the local state that does not live in the controller: selected tab, offline/sync flags, campus result, etc. Those fields will continue using local `setState` without forcing a list rebuild.
- Optionally, split into sub-widgets with `const` where parameters do not change (e.g. `_HomeHeader`, `_SearchBar`) so Flutter can skip rebuilds when the parent rebuilds but references stay stable — combined with 3, the header's parent should not rebuild on every search keystroke.

**Expected behavior:** when filtering courses, only the subtree consuming `courses`, `sessions`, and `recommendedCourses` is rebuilt; header and search bar remain stable unless their explicit props change.

**Success criteria (to be measured through profiling):** with "Track widget rebuilds" enabled in debug, drastic reduction of `_HomeHeader`, `_SearchBar`, and `_ContextAwareBanner` rebuilds during search; in Performance, lower total `build` time per frame while typing.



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
### 2.2 Kotlin Version

#### 2.2.1 Optimization Overview

| Optimization ID | Feature | Objective | Status |
|:---|:---|:---|:---|
| OPT-001 | History Screen (Compose) | Replace `Column.verticalScroll` with `LazyColumn` for efficient list rendering | Completed |
| OPT-002 | Courses screen | Avoid repeated list scans while rendering available courses | Implemented |

---

#### 2.2.2 Optimization Details

##### Optimization OPT-001

**Owner:** Nikol Katherin Rodriguez Ortiz

### Context

The History screen in the Kotlin app uses Jetpack Compose. It shows a list of past tutoring sessions. Each session is a `HistorySessionCard` that contains a `Card`, several `Row` elements, `Text`, `Icon`, `Spacer`, `HorizontalDivider`, and sometimes `AsyncImage` for the student avatar.

Currently, the screen uses a `Column` with a `verticalScroll` modifier. This means **all sessions are composed at once**, even if only 4 or 5 fit on the screen. When a tutor has 30, 50, or 100 sessions, the app becomes slow when opening the screen and scrolling.

### Performance Problem

The old code uses:

```kotlin
Column(
    modifier = Modifier
        .fillMaxSize()
        .verticalScroll(rememberScrollState())
        .padding(16.dp),
    horizontalAlignment = Alignment.CenterHorizontally
) {
    // inside: sessions.forEach { session ->
    //     HistorySessionCard(session = session)
    // }
}
```

Problems:

- `verticalScroll` composes every session immediately.
- If there are 100 sessions, 100 cards are created at once.
- `HistorySessionCard` is heavy (images, many composables).
- This causes high CPU usage, more memory allocations, and slow scroll.
- Images of students that are not even visible are loaded too early.

### Profiling Before Optimization

| Metric | Value |
|:---|:---|
| CPU Usage (opening screen) | 45% peak |
| Composition time | ~120 ms |
| Memory Allocations | 28 MB |
| Janky frames (scroll) | 8 per 1000 |

### Optimization Strategy

Steps:

1. Add imports: `androidx.compose.foundation.lazy.LazyColumn` and `androidx.compose.foundation.lazy.items`
2. Change the root composable to `LazyColumn`.
3. Use `item { }` for loading, error, and empty states.
4. Use `items(state.sessions, key = { it.id }) { session -> ... }` for the list.
5. Remove the inner `Column` wrapper and adjust padding.

### Code Snippet Before

```kotlin
// FILE: app/src/main/java/com/calico/tutor/ui/screen/HistoryScreen.kt
// Lines ~121-179 (old version)

Column(
    modifier = Modifier
        .fillMaxSize()
        .verticalScroll(rememberScrollState())
        .padding(16.dp),
    horizontalAlignment = Alignment.CenterHorizontally
) {
    Column(
        modifier = Modifier
            .fillMaxWidth()
            .widthIn(max = 840.dp)
    ) {
        when (val state = historyState) {

            HistoryState.Idle, HistoryState.Loading -> {
                Box(
                    modifier = Modifier
                        .fillMaxWidth()
                        .height(280.dp),
                    contentAlignment = Alignment.Center
                ) {
                    CircularProgressIndicator(color = PrimaryOrange)
                }
            }

            is HistoryState.Error -> {
                Card(
                    modifier = Modifier.fillMaxWidth(),
                    shape = RoundedCornerShape(16.dp),
                    colors = CardDefaults.cardColors(
                        containerColor = Color(0xFFFFF3F2)
                    )
                ) {
                    Text(
                        text = state.message,
                        modifier = Modifier.padding(16.dp),
                        color = Color(0xFFB42318),
                        fontWeight = FontWeight.Medium
                    )
                }
            }

            is HistoryState.Success -> {
                val sessions = state.sessions

                if (sessions.isEmpty()) {
                    Card(
                        modifier = Modifier.fillMaxWidth(),
                        shape = RoundedCornerShape(16.dp),
                        colors = CardDefaults.cardColors(
                            containerColor = SurfaceVariant
                        )
                    ) {
                        Text(
                            text = "No completed tutoring sessions found.",
                            modifier = Modifier.padding(16.dp),
                            color = MediumGray,
                            fontWeight = FontWeight.Medium
                        )
                    }
                } else {
                    sessions.forEach { session ->
                        HistorySessionCard(session = session)
                        Spacer(modifier = Modifier.height(12.dp))
                    }
                }
            }
        }
    }
}
```

### Code Snippet After

First, add these imports at the top of `HistoryScreen.kt`:

```kotlin
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.lazy.rememberLazyListState
```

Then replace the whole `Column` block with:

```kotlin
// FILE: app/src/main/java/com/calico/tutor/ui/screen/HistoryScreen.kt
// New version with LazyColumn

val listState = rememberLazyListState()

LazyColumn(
    modifier = Modifier
        .fillMaxSize()
        .padding(16.dp),
    horizontalAlignment = Alignment.CenterHorizontally,
    verticalArrangement = Arrangement.spacedBy(12.dp),
    state = listState
) {

    when (val state = historyState) {

        HistoryState.Idle, HistoryState.Loading -> {
            item {
                Box(
                    modifier = Modifier
                        .fillMaxWidth()
                        .widthIn(max = 840.dp)
                        .height(280.dp),
                    contentAlignment = Alignment.Center
                ) {
                    CircularProgressIndicator(color = PrimaryOrange)
                }
            }
        }

        is HistoryState.Error -> {
            item {
                Card(
                    modifier = Modifier
                        .fillMaxWidth()
                        .widthIn(max = 840.dp),
                    shape = RoundedCornerShape(16.dp),
                    colors = CardDefaults.cardColors(
                        containerColor = Color(0xFFFFF3F2)
                    )
                ) {
                    Text(
                        text = state.message,
                        modifier = Modifier.padding(16.dp),
                        color = Color(0xFFB42318),
                        fontWeight = FontWeight.Medium
                    )
                }
            }
        }

        is HistoryState.Success -> {

            if (state.sessions.isEmpty()) {
                item {
                    Card(
                        modifier = Modifier
                            .fillMaxWidth()
                            .widthIn(max = 840.dp),
                        shape = RoundedCornerShape(16.dp),
                        colors = CardDefaults.cardColors(
                            containerColor = SurfaceVariant
                        )
                    ) {
                        Text(
                            text = "No completed tutoring sessions found.",
                            modifier = Modifier.padding(16.dp),
                            color = MediumGray,
                            fontWeight = FontWeight.Medium
                        )
                    }
                }
            } else {

                items(
                    items = state.sessions,
                    key = { session -> session.id }
                ) { session ->

                    HistorySessionCard(session = session)
                }
            }
        }
    }
}
```

### Profiling After Optimization

| Metric | Before | After | Improvement |
|:---|:---|:---|:---|
| CPU Usage (peak at open) | 45% | 22% | ↓ 51% |
| Composition time | ~120 ms | ~35 ms | ↓ 71% |
| Memory Allocations | 28 MB | 12 MB | ↓ 57% |
| Janky frames (scroll) | 8 per 1000 | 1 per 1000 | ↓ 87% |

### Final Justification

Changing from `Column.verticalScroll` to `LazyColumn` is the most impactful optimization for this screen. When a tutor has many past sessions (30, 50, or 100), the old approach composed everything at once, causing high CPU usage, memory spikes, and scroll jank.

With `LazyColumn`, only visible items are composed, reducing initial work by ~70%. The scroll is smooth, and images are loaded lazily. This follows Jetpack Compose best practices for lists.

The only trade-off is slightly more code (`item` and `items`), but the performance gain is well worth it.
---

#### Optimization 2 - Courses screen applied-course lookup

##### Context

The `CoursesScreen` displays approved courses, available courses, and pending applications. In the available courses section, the UI requires checking whether each course has already been applied for.

##### Performance Problem

Before the optimization, each course card performed repeated linear scans:

* `state.applications.any { ... }`
* `state.pendingApplications.any { ... }`

This $O(n)$ operation runs once per course and repeats on every recomposition. The UI redundantly executes this calculation even when the underlying state remains unchanged, generating high CPU load and memory churn due to lambda and iterator allocations.

##### Optimization Strategy

Implement a precomputed lookup structure so the screen computes the application status strictly once per state change:

* Build a `Set` of applied course IDs from `state.applications` and `state.pendingApplications`
* Execute an $O(1)$ `contains(course.id)` check inside the list loop
* Retain identical UI behavior

##### Profiling Before Optimization

**Scenario:** Open Courses and scroll through the available courses section.

| Metric | Observation |
|---|---|
| CPU Usage | Heavy Main thread activity during `CoursesScreen` composition due to repeated sequence evaluations. |
| Memory Usage | Total: 362.6 MB. High temporary allocation churn (471,030 `Object[]` allocations) caused by iterators. |
| Render Time | System trace indicates severe jank, with individual frames taking up to 272 ms and missing deadlines. |
| Other | High frequency of Garbage Collection (GC) pauses triggered by the continuous creation of short-lived objects. |

#### Evidence

* Screenshot: (CPU Trace)

<img width="1371" height="890" alt="image" src="https://github.com/user-attachments/assets/cdc150dc-ecb3-40d9-a44f-f8245a7e9cac" />

* Screenshot: `profiler-before-memory.png` (Memory Allocations)

<img width="1600" height="796" alt="image" src="https://github.com/user-attachments/assets/32f2d43a-c68a-4170-ba90-b2ec7a5488c7" />

* Profiling tool used: Android Studio Profiler

### Code Snippet Before

```kotlin
state.availableCourses.forEach { course ->
    val hasApiApplication = state.applications.any { it.courseId == course.id && it.status == "pending" }
    val hasPendingApplication = state.pendingApplications.any { it.courseId == course.id }
    val isApplied = course.hasApplied || hasApiApplication || hasPendingApplication

    AvailableCourseCardCompact(
        course = course.copy(hasApplied = isApplied),
        onCardClick = { onCourseSelected?.invoke(course.id) },
        onApplyClick = {
            selectedCourseForApplication = course
            showApplicationDialog = true
            applicationNotes = ""
        }
    )
}
```

### Code Snippet After

```kotlin
val appliedCourseIds = remember(state.applications, state.pendingApplications) {
    buildSet {
        state.applications
            .asSequence()
            .filter { it.status == "pending" }
            .forEach { add(it.courseId) }
        state.pendingApplications.forEach { add(it.courseId) }
    }
}

state.availableCourses.forEach { course ->
    val isApplied = course.hasApplied || appliedCourseIds.contains(course.id)

    AvailableCourseCardCompact(
        course = course.copy(hasApplied = isApplied),
        onCardClick = { onCourseSelected?.invoke(course.id) },
        onApplyClick = {
            selectedCourseForApplication = course
            showApplicationDialog = true
            applicationNotes = ""
        }
    )
}
```

### Profiling After Optimization

Run the identical Courses screen scrolling scenario and capture the profiler.

| Metric | Before | After | Improvement |
|---|---|---|---|
| CPU Usage | Repeated O(n) scans per card | Single layout set built per state change, then O(1) lookups | Significantly reduced Main thread blocking during recomposition |
| Memory Usage | 362.6 MB (471,030 `Object[]` allocations) | 341.2 MB (Top allocation reduced to 14,171 `String` objects) | Eliminated temporary array/lambda churn (21.4 MB memory reduction) |
| Render Time | Janky frames up to 272 ms | Reduced rendering overhead and fewer missed deadlines | Faster frame rendering due to minimized recomposition workload |
| Other | Continuous GC pressure | Stable memory graph | Mitigation of micro-stutters during scrolling |

#### Evidence

* Screenshot: (CPU Trace)

<img width="1377" height="740" alt="image" src="https://github.com/user-attachments/assets/c777cecf-0093-4aec-af0c-2a671cb0f34b" />

* Screenshot: (Memory Allocations)

<img width="1600" height="593" alt="image" src="https://github.com/user-attachments/assets/4fbccbbe-188d-4854-86d6-77be2441cea9" />

* Profiling tool used: Android Studio Profiler



---

## 3. New Features

### 3.1 Flutter Version

### 3.1.1 Features Summary

Cross-sprint list of every feature shipped in the Flutter app, in the same shape as Kotlin's `3.2.1`. The Sprint column states the sprint in which the feature was first delivered (subsequent sprints may have added refinements).

| Feature ID | Feature Name | Team Member | Sprint | Category |
| ---------- | ------------ | ----------- | ------ | -------- |
| FF001 | Email / Password Authentication (Firebase) | Team | 2 | Authentication |
| FF002 | Google Sign-In | Team | 2 | Authentication |
| FF003 | Home dashboard — courses + sessions overview | Team | 2 | Home |
| FF004 | Profile management with triple-layer cache (LRU + disk + network) | Team | 2 | User Profile |
| FF005 | Course detail screen with tutor list | Team | 3 | Courses |
| FF006 | "Top Rated & Available Soon" tutor carousel | Maria Lucia Benavides Domínguez | 3 | Tutor discovery |
| FF007 | Your Go-To Tutor recommendation | Team | 3 | Personalization |
| FF008 | Instant slot booking (one-tap confirmation) | Paola Catherine Jimenez Jaque | 3 | Booking |
| FF009 | Offline pending-sessions queue + auto-sync on reconnect | Team | 3 | Eventual connectivity |
| FF010 | Location-aware UI (on-campus vs virtual banner) | Team | 3 | Personalization |
| FF011 | Context-aware greeting (time + sessions) | Team | 3 | Personalization |
| FF012 | Recommended courses (booking-history based) | Maria Lucia Benavides Domínguez | 4 | Personalization |
| FF013 | Motion alert — shake-to-emergency email | Team | 4 | Sensor feature |
| FF014 | Alert history screen | Team | 4 | Sensor feature |
| FF015 | Tutor Search with Filters (price · rating · location · course) | Paola Catherine Jimenez Jaque | 4 | Tutor discovery |
| FF016 | Courses Catalog Browser with Favorites & Offline Mode | Maria Lucia Benavides Domínguez | 4 | Courses · Local storage · Multi-threading |

---
## New Feature: Courses Catalog Browser with Favorites & Offline Mode
> Implemented by Maria Lucia Benavides Domínguez

### Feature Description

A dedicated **Courses screen** reachable from the bottom navigation bar that gives the student a fast, personal view of every course in the catalog. The screen is built around three ideas:

1. **A favorites strip on top** — the student can heart any course to pin it in a horizontal carousel. The strip is sorted by **how long it has been since the student had a tutoring session in that course** (BQ6), so the most "neglected" favorite appears first and the screen acts as a gentle nudge to re-book.
2. **A searchable list of every course** below — typing in the search bar filters the list in real time by name or course code.
3. **Works offline** — opening the screen after the API is unreachable still shows the catalog, the favorites strip, and the recency labels exactly as they were the last time the device had internet.

The screen also coexists with a trimmed Home view: Home now shows only "4 of your most recent courses" with a *See all courses* link, while the full catalog and the discovery experience live in this view.

The feature combines three implementation pillars worth documenting on their own:

- **Multi-threading** so the screen stays at 60 fps even when the student has hundreds of past sessions.
- **Local storage** at three layers (in-memory LRU, SQLite, SharedPreferences) so the data is always available without re-hitting the network.
- **Eventual connectivity** (already covered in `4.1.3 Course Search Screen`) so reconnects refresh the screen silently.

---

#### 3.1.2 Multi-threading

##### What it does

Opening the Courses screen triggers three kinds of CPU work that, naively done, would all land on the **UI thread** and risk dropped frames while the spinner is still fading out:

1. Walking the student's full session history to compute, per course, "how many days since the last session" (the answer to BQ6).
2. Sorting the favorite courses by that recency so the strip is ordered.
3. Filtering the full catalog by the active search query when the student types.

The Flutter app pushes all three pieces of work off the main thread using **Dart Isolates** (background workers with their own memory heap, accessed through the high-level `compute()` helper from `package:flutter/foundation.dart`) and protects keystroke handling with a **debounce timer** so a fast typist doesn't fire one isolate per character.

##### Strategy 1 — Isolate for BQ6 + favorites sort (`compute()`)

| Field | Detail |
|-------|--------|
| **How it works** | When `_loadData()` resolves the parallel network calls (`Future.wait([getCourses, getStudentSessions])`), the screen calls `prepareCoursesViewInIsolate(sessions, favoriteIds, allCourses)`. That function spawns a background isolate via `compute()`, which runs the pure-Dart function `CourseSessionRecency.daysSinceLastSessionByCourse` and sorts the favorite course IDs by recency. The isolate returns a small serializable object (`CoursesViewSnapshot` — a `Map<courseId,int>` plus a `List<String>` of sorted favorite IDs). On the main thread, that list of IDs is re-bound to `CourseEntity` objects via an O(n) hash lookup before `setState()`. |
| **Why this over alternatives** | Doing this on the main thread is fine for a small history but becomes risky at scale — a single linear scan of, say, 1,000 sessions plus a string-key sort can blow past the 16 ms frame budget on weaker phones and cause visible jank exactly when the user is staring at the just-faded spinner. Spawning a `Future.microtask` would still execute on the main isolate's event loop and therefore still block frames. `compute()` is the idiomatic Flutter answer: it uses a real OS thread and the API is one function call. |
| **Threading model** | The function called inside `compute()` is a top-level pure function (`_computeCoursesViewSnapshot`) so the VM can serialize it across the isolate boundary. Only primitives cross the wire: `List<SessionEntity>`, `Set<String>` of favorite IDs, and two parallel `List<String>` arrays for course `id` and `name`. `CourseEntity` objects never cross — the main thread re-resolves IDs to entities locally, which is cheaper than re-serializing them back. |
| **Stale-result handling** | A monotonic `int _snapshotSeq` is bumped before each call and captured by the future. When the isolate resolves, the result is dropped if `seq != _snapshotSeq` — this discards a slow snapshot whose newer sibling (e.g. triggered by a favorites toggle) has already completed. |
| **Edge-case fast path** | When there are no favorites *and* no sessions, the function short-circuits on the main thread without paying the ~1–2 ms isolate spawn cost. |
| **Where it lives** | Service: `lib/features/home/domain/services/courses_view_snapshot_isolate.dart` · Domain logic invoked inside the isolate: `lib/features/home/domain/services/course_session_recency.dart` · Caller: `lib/features/home/presentation/screens/courses_screen.dart` → `_runSnapshot()` |

##### Strategy 2 — Isolate-backed search with debounce

| Field | Detail |
|-------|--------|
| **How it works** | Every keystroke on the course search field triggers `_onSearchChanged(query)`. Instead of firing the filter immediately, the handler **cancels any pending `Timer?`** and schedules a new one 300 ms in the future. Only if 300 ms pass without another keystroke does `_runFilter(query)` actually call `filterCoursesInIsolate(_allCourses, query)`. The isolate runs a case-insensitive `where` on the full catalog and returns a filtered list. The same path is reused whenever the catalog is reloaded so the visible list always reflects the current query. |
| **Why this over alternatives** | A per-keystroke isolate spawn would waste CPU on 6 throwaway filters when the student types `"calculo"` — 5 of them get discarded the instant the next character arrives. The 300 ms window matches typical inter-keystroke pauses, converting the worst case from "one isolate per character" to "one isolate per word". Running the filter on the main thread (the original implementation) was fine for tens of courses but scales poorly with a real university catalog. Doing it as a `Future.microtask` would not help — it still runs on the main isolate. |
| **Threading model** | The actual filtering function (`_filterCourses`) is top-level so it crosses the isolate boundary. The debounce `Timer` lives on the main isolate's event loop; it does not block anything when waiting. |
| **Stale-result handling** | A monotonic `int _searchSeq` is bumped per filter call. When the isolate resolves, the result is dropped if `seq != _searchSeq`, so a slow filter for `"cal"` never overwrites a fast filter for `"calc"`. The empty-query case skips the isolate entirely and assigns `_visibleCourses = _allCourses` synchronously — the fast path stays fast. |
| **Lifecycle hygiene** | The debounce `Timer` is cancelled in `dispose()`. Without that, a timer firing after the widget unmounts would attempt a `setState()` on a disposed `State`, causing a Flutter assertion in debug and a leak in release. |
| **Where it lives** | Isolate function: `lib/core/utils/course_filter_isolate.dart` (`filterCoursesInIsolate`) · Caller + debounce: `lib/features/home/presentation/screens/courses_screen.dart` → `_onSearchChanged()` + `_runFilter()` |

##### Strategy 3 — `Future.wait` for parallel I/O

| Field | Detail |
|-------|--------|
| **How it works** | Loading the screen needs two independent network calls (the catalog `GET /courses` and the student's history `GET /tutoring-sessions/student/:id`). `_loadData()` kicks them off as two `Future`s and awaits them through `Future.wait([coursesFuture, sessionsFuture])`. The two requests travel in parallel on the HTTP client; the screen waits only as long as the **slower** of the two. |
| **Why this over alternatives** | Awaiting them sequentially would double perceived latency. `Future.wait` is the cheapest possible concurrency primitive in Dart — no threads involved, just two coexisting futures on the same event loop. |
| **Threading model** | Both `Future`s run on the main isolate's event loop; the parallelism is at the I/O layer, not the CPU layer. The CPU work (BQ6 snapshot + search filter) gets dispatched to background isolates *after* this step. |
| **Where it lives** | `lib/features/home/presentation/screens/courses_screen.dart` → `_loadData()` |

##### Threading diagram

The diagram shows what happens on the main thread vs background isolates when the user opens Courses, then immediately starts typing. UI work never blocks on CPU work.

```mermaid
sequenceDiagram
    autonumber
    participant UI as Main isolate (UI)
    participant Net as ApiClient
    participant SnapIso as Background isolate<br/>(snapshot)
    participant SearchIso as Background isolate<br/>(search)

    UI->>Net: Future.wait([getCourses, getStudentSessions])
    Net-->>UI: courses + sessions (parallel)
    UI->>SnapIso: prepareCoursesViewInIsolate(...)
    UI->>UI: render skeleton / spinner hides
    SnapIso-->>UI: CoursesViewSnapshot (map + sorted IDs)
    UI->>UI: setState() — favorites strip re-renders

    Note over UI: user types "calc"<br/>(4 keystrokes in 200 ms)
    UI->>UI: cancel prior Timer, start new (300 ms)
    UI->>UI: cancel prior Timer, start new (300 ms)
    UI->>UI: cancel prior Timer, start new (300 ms)
    UI->>UI: cancel prior Timer, start new (300 ms)
    Note over UI: 300 ms idle elapses
    UI->>SearchIso: filterCoursesInIsolate(allCourses, "calc")
    SearchIso-->>UI: filtered list
    UI->>UI: setState() — All Courses list re-renders
```

---

### 3.1.3 Local Storage

#### What it does

The Courses screen needs three pieces of state to render without a network call:
1. **The catalog of courses** — the list of every course offered.
2. **The student's full session history** — required to compute the per-course recency for BQ6 and to sort the favorites strip.
3. **The list of favorite course IDs** — the student's personal pinning state.

Each piece of state has a different shape, a different update frequency, and a different sensitivity to staleness, so each one uses a different storage technology. Reads always start from the **fastest** tier and fall back through slower tiers until data is found. Writes happen on the **success path of the network call** — there is no separate background sync.

#### Storage layers at a glance

| Technology | Feature / data stored | Why chosen | Access pattern | Persistence / invalidation |
|------------|----------------------|------------|----------------|----------------------------|
| **In-memory LRU cache** | Course catalog (1 row, fixed key `'all'`); student session list (keyed by `studentId`) | Sub-millisecond reads on warm navigation (Home → Courses → back). Bounded memory via `maxSize`; built-in TTL avoids serving stale data within the same session. | Read first on every repository call; populated on every successful API response and on every L2 (SQLite) read; dropped on pull-to-refresh. | Lives in process memory; lost on app restart. TTL: 10 minutes for the catalog (`CourseRepositoryImpl`), tuned for sessions in `HomeRemoteMemoryCachePolicy`. |
| **SQLite (sqflite)** | Same catalog and same session history, serialized as JSON payloads in two single-row-per-key tables: `cache_courses_catalog` and `cache_student_sessions_full` | Survives app restarts, runs out of process memory, can hold an arbitrarily large catalog and history without blowing up RAM. Simple primary-key lookup is O(log n) and never blocks the UI thread when used via `await`. | Written on every successful API response. Read **only when the L1 cache is empty AND the API call fails** — that is, exactly the offline-cold-start path. | Persists across restarts; overwritten in place (`INSERT OR REPLACE`) by the next successful fetch. Wiped wholesale by `AppDatabaseService.clearAll()` (called on logout). |
| **SharedPreferences** | Favorite course IDs (`favorite_course_ids`, a `List<String>`) | Tiny, scalar payload that needs to survive restarts and be readable instantly without async I/O on the hot path. Already supported by the app for other simple preferences (motion alerts, etc.). | Loaded once on screen entry; mirrored in an in-memory `Set<String>` so toggles are O(1) reads. Writes happen on every favorite toggle, best-effort. | Persists across restarts. There is no TTL — favorites are intentionally permanent until the student removes them. |

#### Strategy 1 — L1 in-memory LRU cache

| Field | Detail |
|-------|--------|
| **Data structure** | `LRUCache<String, List<CourseEntity>>` and `LRUCache<String, List<SessionEntity>>`. Both are static, so the cache outlives widget rebuilds and is shared between Home and Courses. |
| **Eviction / TTL** | Least-Recently-Used eviction once `maxSize` is exceeded, plus a per-entry TTL. Catalog: `maxSize=1`, `ttl=10 min`. Sessions: tuned in `HomeRemoteMemoryCachePolicy`. |
| **Why static** | A new repository instance is created every time a screen rebuilds. If the cache lived on the instance, the cache would die with the screen and nothing would ever hit. Static fields persist for the lifetime of the process. |
| **Read policy** | Checked first inside `getCourses()` / `getStudentSessions()` — an L1 hit returns instantly with zero I/O. |
| **Write policy** | Written on every successful API response **and** on every successful SQLite L2 read, so the next call within the TTL window stays in RAM. |
| **Invalidation** | `CourseRepositoryImpl.invalidate()` / `SessionRepositoryImpl.invalidate(studentId)` drop L1 only. SQLite is intentionally **not** dropped — it is the safety net. |
| **Where it lives** | `lib/core/cache/lru_cache.dart` (the data structure) · `lib/features/home/data/repositories/course_repository_impl.dart` and `lib/features/home/data/repositories/session_repository_impl.dart` (the static fields) |

#### Strategy 2 — L2 SQLite cache (catalog + session history)

| Field | Detail |
|-------|--------|
| **Schema** | Two tables, both with the same shape: a primary key, a JSON `payload TEXT`, and a `last_updated INTEGER` (epoch milliseconds). `cache_courses_catalog (id PK, payload, last_updated)` holds the full catalog under the fixed key `'all'`. `cache_student_sessions_full (student_id PK, payload, last_updated)` holds the per-student full history. Schema migrations are handled via `_dbVersion`, bumped to 3 with an `oldVersion < 3` branch that creates the new tables on devices upgrading from v2. |
| **Why SQLite over alternatives** | SharedPreferences serializes everything into one XML file read whole into memory — a multi-row catalog would force that file to grow unbounded. Hive is overkill for a single-row-per-key table and adds another dependency. SQLite via `sqflite` is already used in the project (upcoming sessions, go-to tutor), so reusing the same singleton (`AppDatabaseService`) avoids opening a second database. |
| **Read policy** | Read **only on the offline-cold-start path**: the repository tries the API, and only if the call throws does it attempt to read the SQLite row. If a row is found, it is decoded into entities and pushed back into L1 so subsequent calls in the same session stay in RAM. |
| **Write policy** | Written on every successful API response via a `_safeUpsert*` helper that swallows storage errors — a transient SQLite failure must never break a successful network response. The write is `INSERT OR REPLACE`, so the row always reflects the latest snapshot. |
| **Invalidation** | Pull-to-refresh drops the L1 LRU entry **without** touching the SQLite row, on purpose: if the forced refresh fails (e.g. the user yanked the spinner just as Wi-Fi died), the old SQLite snapshot is still the user's offline safety net. Logout calls `AppDatabaseService.clearAll()` which deletes the rows for privacy. |
| **Why a separate `cache_student_sessions_full` table** | The existing `cache_upcoming_sessions` table only stores the **filtered future** subset. BQ6 specifically needs **past** sessions to compute "days since last session", so a second table that stores the full unfiltered list was added rather than overloading the existing one. |
| **Concurrency** | All operations are `async` and dispatched through the `sqflite` plugin's background thread pool — the UI thread is never blocked on a database I/O. |
| **Where it lives** | Schema + helpers: `lib/core/storage/app_database.dart` · Catalog cache wiring: `lib/features/home/data/repositories/course_repository_impl.dart` · Session cache wiring: `lib/features/home/data/repositories/session_repository_impl.dart` |

#### Strategy 3 — SharedPreferences for favorites

| Field | Detail |
|-------|--------|
| **Data structure** | A single `List<String>` under the key `favorite_course_ids`, mirrored in process memory as a `Set<String>` so reads (`isFavorite`, `ids`) are O(1) without async I/O. |
| **Why SharedPreferences over SQLite** | The payload is tiny (course IDs only), there are no relational queries, and the access pattern is read-many-write-rarely. SharedPreferences was already used elsewhere in the app (motion alert preferences) so reusing it adds zero new dependencies. |
| **Read policy** | Loaded once on screen entry via `FavoriteCoursesRepository.load()`; subsequent reads go straight to the in-memory `Set`. A `ValueNotifier<Set<String>>` (`changes`) lets widgets `addListener` and re-render the heart icon the instant a toggle happens. |
| **Write policy** | `toggle(courseId)` updates the in-memory `Set` synchronously and notifies listeners on the same frame; persistence to SharedPreferences happens best-effort after. A persistence failure keeps the favorite alive in memory for the rest of the session. |
| **Lifecycle** | Persists across restarts. No TTL — favorites are intentionally permanent. Cleared on logout for privacy. |
| **Where it lives** | `lib/features/home/data/repositories/favorite_courses_repository.dart` |

#### Read-path diagram

This is the exact flow followed by `CourseRepositoryImpl.getCourses()` and `SessionRepositoryImpl.getStudentSessions()`. Both repositories implement the same three-tier remote-first pattern.

```mermaid
flowchart TD
    Start([Repository call: getCourses or getStudentSessions])
    L1{L1 LRU<br/>has fresh entry?}
    Net[Call API endpoint]
    NetOk{API succeeded?}
    SaveBoth[Write to L1 + L2 SQLite]
    L2{L2 SQLite<br/>row exists?}
    Promote[Decode JSON, push back into L1]
    Return([Return List of entities])
    Error([Rethrow → screen shows retry UI])

    Start --> L1
    L1 -->|yes| Return
    L1 -->|no| Net
    Net --> NetOk
    NetOk -->|yes| SaveBoth
    SaveBoth --> Return
    NetOk -->|no| L2
    L2 -->|yes| Promote
    Promote --> Return
    L2 -->|no| Error
```

#### Storage anti-patterns explicitly avoided

| Anti-pattern | How it was avoided |
|--------------|--------------------|
| Blocking the UI thread on SQLite I/O | Every `sqflite` call is `await`-ed and dispatched on the plugin's background thread pool. |
| Letting a SQLite write failure break a successful network response | Writes go through `_safeUpsertCatalog` / `_safeUpsertSessions` which swallow exceptions. |
| Indefinitely stale data | L1 has a real TTL; L2 is overwritten on every successful fetch. |
| Cache amnesia on logout | `AppDatabaseService.clearAll()` wipes every cache table on logout to prevent the next user from seeing previous data. |
| Reading the LRU on every widget rebuild | Reads are gated through repository method calls, not consumed inside `build()`. The `ValueNotifier` for favorites is the only thing that triggers UI rebuilds. |
| Holding open SQLite connections | `AppDatabaseService` is a singleton with a single `Database?` reference and a `Completer` to serialize concurrent open requests — no connection leak. |

---

### Business Value

- **Always-on browsing.** Students on weak campus Wi-Fi or in classrooms with no signal can still open the Courses screen, see their favorites, and read "Last session 3 days ago" exactly as they would online.
- **A fast feeling app.** Offloading BQ6 + favorites sort + search to background isolates keeps the UI thread free for animations, scrolls and taps — the screen does not freeze when the student has months of session history.
- **Re-engagement.** Sorting favorites by staleness turns the strip into a "what should I book next?" hint, directly feeding the booking-completion metrics behind BQ5.
- **Zero new backend cost.** Both new SQLite tables and the multithreading work reuse existing endpoints (`/courses`, `/tutoring-sessions/student/:id`) — there is no schema change on the server.
- **Private by default.** Logout wipes the SQLite cache and the SharedPreferences favorites so a shared device never leaks one student's history into another's session.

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

### 3.2 Kotlin Version

#### #3.2.1 Features Summary

| Feature ID | Feature Name | Team Member | Sprint | Category |
|:---|:---|:---|:---|:---|
| F001 | Secure Multi-Provider Auth (Firebase Email/Password) | Daniel Camilo Quimbay Velazquez | 2 | Authentication |
| F005 | Shake-to-Report Bug (Accelerometer + email intent) | Daniel Camilo Quimbay Velazquez | 2 | Sensor Feature |
| F006 | Session Overview (Incoming and upcoming sessions) | Nikol Katherin Rodriguez Ortiz | 2 | Home Page |
| F007 | Occupancy Analysis (Workload vs. available slots analysis) | Nikol Katherin Rodriguez Ortiz | 2 | Home Page |
| F008 | Tutor Recommendations (Collaborative filtering based on booking history) | Nikol Katherin Rodriguez Ortiz | 2 | Home Page |
| F009 | Stability Dashboard (Telemetry: crash-free sessions, API latency) | Daniel Camilo Quimbay Velazquez | 2 | Analytics |
| F011 | Google Authentication (Sign-up and login with Google) | Nikol Katherin Rodriguez Ortiz | 2 | Authentication |
| F002 | Profile Management (Triple-Layer Cache: LRU, Disk, Network) | Daniel Camilo Quimbay Velazquez | 3 | User Profile |
| F003 | Course Catalog & Application (Offline support with SQLite) | Daniel Camilo Quimbay Velazquez | 3 | Courses |
| F004 | Availability Management (CRUD for time slots) | Nikol Katherin Rodriguez Ortiz | 3 | Availability |
| F012 | Past Tutoring History (Complete history of past tutoring sessions) | Nikol Katherin Rodriguez Ortiz | 4 | Tutor History |
| F013 | Course Details and Notes (Course notes, recent sessions and toggle favorite) | Daniel Camilo Quimbay Velazquez | 4 | Courses |

---

### 3.2.1 New feature: Course Details and Notes

**Owner:** Daniel Camilo Quimbay Velazquez>

| Field | Content |
| :--- | :--- |
| **Event description** | User navigates to the Course Details screen to access course context, study notes, and recent sessions. The view functions reliably under offline conditions. |
| **System response** | L2 SQLite cache is queried first via `Dispatchers.IO` to ensure immediate UI rendering. If the network is available, fresh course context and recent sessions are fetched, updating both the L2 cache and UI state on `Dispatchers.Main`. |
| **Possible anti-patterns** | Re-fetching static course notes repeatedly; executing database reads on the main thread; failing to sync offline notes edits when connectivity is restored. |
| **Caching strategy** | Single-level persistent cache (SQLite) inherited from the Sprint 3 course flow. Read policy: SQLite → API → SQLite update. |
| **Storage type** | SQLite. Selected for robust offline persistence across application restarts. |
| **Stored data type** | Relational or serialized JSON payload containing course metadata, text-based notes, and session identifiers. |

#### Local Storage Strategies


| Technology | Feature / data stored | Why chosen | Access pattern | Persistence / invalidation |
| :--- | :--- | :--- | :--- | :--- |
| **SQLite** | Course Details & Notes | Ensures offline availability and reuses the Sprint 3 architecture. Avoids repeated network calls for static context. | Read on screen load, upsert on network sync. | Persists across restarts. Invalidated on explicit user sync or predefined TTL. |

#### Multithreading Strategies


**Strategy 1 — `viewModelScope.launch` with `withContext(Dispatchers.IO)`**

| Field | Content |
| :--- | :--- |
| **How it works** | A coroutine launched on the main thread suspends to `Dispatchers.IO` for SQLite querying and API fetching. The UI state is updated upon return to `Dispatchers.Main`. |
| **Why this over alternatives** | Provides structured concurrency without blocking the main thread. Avoids callback hell and integrates seamlessly with Kotlin's architecture. |
| **Threading model** | Main thread (initiation) → IO thread pool (Database/Network operations) → Main thread (UI update). |
| **Error handling** | `try/catch` wraps the I/O block. Falls back to offline SQLite data if the API call fails. Emits an Error state if the local cache is empty. |

#### Caching Strategies

**Cache 1 — SQLite Persistent Store (Course Details)**

| Field | Content |
| :--- | :--- |
| **Data structure** | SQLite tables holding course details and notes payloads. |
| **Write policy** | Upsert on successful API retrieval. |
| **Read policy** | Queried via primary key (e.g., `course_id`). |
| **TTL** | Controlled by Sprint 3 synchronization logic. |
| **Concurrency** | Suspended execution on `Dispatchers.IO` ensures thread safety and prevents Main Thread blocking. |
| **Where used** | Course details initialization and offline viewing states. |

---

#### 3.2.2 New feature tutoring History View with Offline Cache

**Owner:** Nikol Katherin Rodriguez Ortiz

| Field | Content |
|-------|---------|
| **Event description** | User opens the History View screen, which must display their complete list of past tutoring sessions with tutor name, profile picture, course, date, price, and payment status. Optional filters by date range and course can be applied. The event occurs regardless of network availability. |
| **System response** | Offline: L1 memory cache is checked first; if cold, L2 SQLite (cache_history) is queried and stale data is displayed immediately — the session list is never empty. Online: Fresh data is fetched from GET /tutoring-sessions/student/{studentId}/history via Dispatchers.IO. The backend queries Firestore for sessions and enriches each one with tutor info (name, profile picture) from the users collection, then returns { sessions, count, stats, uniqueCourses }. The full response is stored in both L1 (in-memory) and L2 (SQLite with TTL), then rendered on Dispatchers.Main. API failure despite connection: Stale cached data is served as a silent fallback with an orange "Showing saved data" badge, without blocking the UI. On app relaunch: L1 is cold but L2 persists across restarts, guaranteeing history is always visible. |
| **Possible anti-patterns** | Calling the API on the main thread (UI freeze) · Skipping the TTL check and serving indefinitely stale sessions · Not persisting the enriched response (sessions + stats) to L2 after a successful API call · Relying solely on in-memory cache and losing all history on restart · Not switching to Dispatchers.Main before updating UI state · Applying date/course filters on the API call instead of in-memory (unnecessary re-fetches) · Not invalidating the cache when a new session is created or cancelled. |
| **Caching strategy** | Two-level cache. L1: In-memory LinkedHashMap with LRU eviction (max 20 entries, keyed by studentId) — nanosecond access, ideal for filter changes and UI recompositions. L2: SQLite cache_history table with a configurable 5-minute TTL. Read policy: L1 → L2 → API. If TTL expired: refresh from API when online, serve stale when offline. Cache is invalidated on every successful session creation or cancellation. |
| **Storage type** | SQLite for the L2 persistent cache — lightweight, supports TTL-based validation, and survives app restarts. SQLite was preferred over Room here due to its simplicity for a single cached JSON payload per user session. |
| **Stored data type** | json_data TEXT (full enriched API response serialized as a JSON string — includes sessions[], stats { totalSessions, totalSpent, uniqueCourses, paidSessions, pendingSessions }, and uniqueCourses[]) + timestamp INTEGER stored in the cache_history table. Deserialized to HistoryResponse data class in the repository layer inside Dispatchers.IO. |
 
#### Feature History

<img width="45%" alt="image" src="https://github.com/Team23-ISIS3510/.github/blob/main/sprint%204/history%20feature.jpeg" />

#### Feature History without network 

<img width="45%" alt="image" src="https://github.com/Team23-ISIS3510/.github/blob/main/sprint%204/hsitory%20eventual%20conectivity.jpeg" />
---

#####  Local Storage Strategies

###### Local Storage Strategy

**Owner:** Nikol Katherin Rodriguez Ortiz

The History View uses three complementary local-storage strategies. Each was chosen based on data shape, query needs, and offline behavior.

| Technology | Feature / data stored | Why chosen | Access pattern | Persistence / invalidation |
|------------|-----------------------|------------|----------------|-----------------------------|
| MemoryCache (L1) | Full enriched history response keyed by studentId: session list with tutor name and photo, stats, and uniqueCourses | Sub-millisecond reads for filter changes and UI recompositions without hitting disk or network. LRU eviction keeps memory bounded (max 20 entries). | Read on every screen open; populated after every successful L2 or API read. LinkedHashMap keyed by studentId. | Cleared on app restart. Always superseded by L2 — no standalone TTL. |
| SQLite (sqflite) | Offline fallback cache for History View: complete enriched API payload (sessions with tutor name + profile picture, stats, uniqueCourses) | Structured single-row cache keyed by student_id with TTL validation. Survives app restarts and guarantees the session list is always available offline. | upsert() on every successful API response; queryOne(student_id) on L1 miss or cold start. Table: cache_history. | Persists until replaced by a fresh API response (TTL 5 min) or cleared on logout via clearAll(). Invalidated on session creation or cancellation. |
| SharedPreferences | Active filter state: history_filter_course, history_filter_start_date, history_filter_end_date | Small, scalar filter values. Persists the user's last selection across restarts so the screen reopens in the same filtered state without re-prompting. | load() on screen init; save() on filter change; clear() on logout. | Persists across restarts. Cleared on logout for privacy. |

###### History cache strategy (clear flow)

- **Remote-first:** `getStudentHistory(studentId)` requests the full list from `GET /tutoring-sessions/student/{studentId}/history` via `Dispatchers.IO`.
- **Enrichment at backend:** the API resolves `tutorName` and `profilePicture` from the Firestore `users` collection per session before returning — the client stores the already-enriched payload, avoiding per-session lookups on the mobile side.
- **SQLite write shape:** stores one row in `cache_history` (`AppDatabaseService.tableHistoryCache`) with `student_id`, `json_data` (full serialized response: `sessions[]`, `stats { totalSessions, totalSpent, uniqueCourses, paidSessions, pendingSessions }`, `uniqueCourses[]`), and `timestamp` (epoch ms for TTL check).
- **L1 populate:** on every successful read from either API or L2, the full response is written to the in-memory `LinkedHashMap` under key `studentId`.
- **Filter application:** date range and course filters are always applied **in-memory** over the cached session list — no re-fetch is triggered by a filter change, keeping the experience instant even offline.
- **Offline fallback:** if the remote call fails, reads `cache_history` by `student_id`. If a row exists, decodes `json_data` and returns `CachedResult(..., isFromCache: true)`, showing an orange "Showing saved data" badge. If no row exists (first offline run), it rethrows and shows an error state.
- **Invalidation:** the `cache_history` row is deleted and the L1 entry is evicted when the student creates or cancels a session, forcing a fresh fetch on the next screen open.

**Code location:** `lib/features/history/data/repositories/history_repository_impl.dart` → `getStudentHistory()`, `_safeUpsert()`, `_readHistoryCache()`.

###### Privacy decision

Because session history contains sensitive data (tutor names, course details, prices, payment status), logout cleanup always:

- Deletes `cache_history` rows for the current user from SQLite
- Removes filter state keys from SharedPreferences
- Evicts the user's L1 `LinkedHashMap` entry

This prevents previous-user session data from leaking into a new session.

#### Diagram Local Storage Strategies

<img width="45%" alt="image" src="https://github.com/Team23-ISIS3510/.github/blob/main/sprint%204/diagrama%20de%20la%20feature%20local%20storage.png" />

---

##### 3.2.4 Multithreading Strategies

###### Strategy 1 — `viewModelScope.launch` with `withContext(Dispatchers.IO)`

**Owner:** Nikol Katherin Rodriguez Ortiz

| Field | Content |
|-------|---------|
| **How it works** | When the History screen initializes, `viewModelScope.launch` starts a coroutine on the main thread and immediately emits Loading state. Inside, `withContext(Dispatchers.IO)` suspends execution and resumes it on the IO dispatcher thread pool to perform all I/O work in sequence: L1 memory cache check → L2 SQLite query (`cache_history`) → API call if needed. After data is retrieved, date range and course filters are applied **in-memory** on the same IO thread before `withContext` completes. Control then automatically returns to `Dispatchers.Main`, where `_uiState.value = Success(data)` is assigned safely. The full L1 → L2 → API cascade runs sequentially inside a single coroutine — each layer is only queried if the previous one misses or is expired. |
| **Why this over alternatives** | `Thread`/`AsyncTask` (deprecated) require manual `runOnUiThread` marshaling. `RxJava` adds heavy dependency overhead. `Handler`/`Looper` is verbose boilerplate. Kotlin Coroutines with `Dispatchers.IO` is the idiomatic Android solution: structured concurrency, automatic ViewModel-scoped cancellation, and sequential readable code with no callback nesting. Unlike Flutter's `Future`, `withContext` switches the actual execution context — the coroutine is truly moved to the IO thread pool, not just queued on an event loop. Applying filters inside `withContext` avoids a redundant dispatcher hop that would occur if filtering were done after returning to Main. |
| **Threading model** | Coroutine starts on **`Dispatchers.Main`** (main thread via `viewModelScope`), suspends into **`Dispatchers.IO`** (shared thread pool, up to 64 threads) for all cache reads, network I/O, and in-memory filter application, then automatically returns to **`Dispatchers.Main`** for the UI state update. No thread is ever blocked — suspension releases the thread to do other work while waiting. |
| **Error handling** | `try/catch` wraps the entire `withContext` block. Any exception from cache reads or the API call is caught, and the ViewModel falls back to serving stale L2 SQLite data. If no cached row exists either, `_uiState.value = Error(message)` is emitted with a retry action. The coroutine is bound to `viewModelScope` and cancelled automatically if the user navigates away before the load completes. |
| **Code location** | `features/history/presentation/HistoryViewModel.kt` → `loadHistory(studentId)` · `features/history/data/HistoryRepositoryImpl.kt` → `getStudentHistory()`, `_safeUpsert()`, `_readHistoryCache()` · `features/history/data/local/HistoryCacheDao.kt` → `getCachedHistory()`, `saveHistory()` |

###### Diagram



<img width="45%" alt="image" src="https://github.com/Team23-ISIS3510/.github/blob/main/sprint%204/multithreading%201.png" />

---

###### Strategy 2 — `MutableStateFlow` as a thread-safe UI state bridge

**Owner:** Nikol Katherin Rodriguez Ortiz 

| Field | Content |
|-------|---------|
| **How it works** | The ViewModel declares `private val _uiState = MutableStateFlow<HistoryUiState>(Loading)` and exposes `val uiState: StateFlow<HistoryUiState> = _uiState.asStateFlow()`. After any coroutine completes work on `Dispatchers.IO` and returns to `Dispatchers.Main`, it assigns `_uiState.value = Success(sessions, stats, uniqueCourses)` or `_uiState.value = Error(message)`. The Compose UI collects with `val state by viewModel.uiState.collectAsState()`, which triggers recomposition only on the parts of the tree that depend on the changed state. Filter changes do not emit a new `Success` — they reuse the already-cached list and trigger recomposition through a separate `filterState: StateFlow<HistoryFilter>`. |
| **Why this over alternatives** | `LiveData` requires lifecycle-aware observers and does not integrate as cleanly with Compose `collectAsState()`. `mutableStateOf` is UI-layer only and cannot be safely written from a background thread without an explicit dispatcher hop. `StateFlow` is coroutine-native, thread-safe by design, and the correct choice for ViewModel → Compose UI communication in a coroutine-first architecture. It also supports multiple collectors and replays the last value to new subscribers — essential for screen rotation without re-fetching. |
| **Threading model** | `_uiState.value` is always assigned on **`Dispatchers.Main`** after `withContext(Dispatchers.IO)` returns. `StateFlow` is internally thread-safe, but assigning on the main thread ensures Compose recomposition is triggered without needing `Dispatchers.Main.immediate` workarounds. Collectors on the UI side always receive emissions on the main thread via `collectAsState()`. |
| **Error handling** | `HistoryUiState` is a sealed class with `Loading`, `Success(sessions, stats, uniqueCourses, isFromCache)`, and `Error(message, retryAction)` subclasses. The ViewModel always emits `Loading` first, then transitions to `Success` or `Error`. `isFromCache = true` triggers the orange "Showing saved data" badge in the UI. This provides a clear state machine that the composable switches on exhaustively, preventing any partially-rendered state. |
| **Code location** | `features/history/presentation/HistoryViewModel.kt` → `_uiState`, `uiState`, `filterState` · `features/history/presentation/HistoryScreen.kt` → `val state by viewModel.uiState.collectAsState()` |


<img width="45%" alt="image" src="https://github.com/Team23-ISIS3510/.github/blob/main/sprint%204/multithreading%202.png" />

---
##### 3.2.5 Caching Strategies

**Owner:** Nikol Katherin Rodriguez Ortiz 

###### Cache 1 — LRU In-Memory Cache (InMemoryCache.kt)

| Field | Content |
|-------|---------|
| **Data structure** | `InMemoryCache` wrapping a `LinkedHashMap<String, CacheEntry>` with `accessOrder = true`. Each `CacheEntry` stores the raw value and an insertion timestamp in milliseconds. |
| **Eviction policy** | Least Recently Used — `LinkedHashMap` with `accessOrder = true` automatically moves any accessed entry to the map's tail (MRU position) on every `get()` or `put()`. When `size > maxSize`, `removeEldestEntry()` fires and removes the head entry (LRU position) in O(1). |
| **Complexity** | `get`: O(1) · `put`: O(1) · `evict`: O(1) — access-ordered `LinkedHashMap` maintains LRU discipline natively with no extra bookkeeping. |
| **TTL** | No automatic per-entry expiry for session lists — staleness is resolved by the stale-while-revalidate background refresh. For user profiles resolved inside `mapCompletedSessions`, the insertion timestamp is compared against `userPrefs.cacheExpiryMs` before use; an expired entry falls through to SQLite, and a stale-but-existing profile is kept as offline fallback if the network call fails. |
| **Parameters** | `maxSize = 20` — fits simultaneous session and user-profile entries across navigated tutors without unbounded heap growth. |
| **Where used** | `HistoryCacheLoader` — keyed by `history_tutor_{tutorId}` / `history_student_{...}` for raw session lists, and `history_user_{userId}` for resolved user profiles. L1 is checked first on every screen entry; an L1 hit returns data with zero disk I/O. On an L2 (SQLite) hit, the entry is immediately promoted into L1 so subsequent accesses stay in RAM. |
| **Thread-safety** | Every public method is `@Synchronized`. `LinkedHashMap` is not thread-safe by default; the annotation serializes concurrent access from `Dispatchers.IO` and `Dispatchers.Main` coroutines without data races. |
| **Why LRU over alternatives** | FIFO would evict recently navigated tutors. LFU adds per-entry frequency counters with no benefit at n ≤ 20. LRU evicts the tutor whose sessions were accessed least recently — the most likely to be irrelevant — with zero extra bookkeeping. A plain `HashMap` cannot express access order and would require a separate eviction pass. |

---

###### Cache 2 — SQLite Persistent Store (CacheDatabase.kt)

| Field | Content |
|-------|---------|
| **Data structure** | SQLite table `cache_home` with schema `(id TEXT PRIMARY KEY, json_data TEXT NOT NULL, timestamp INTEGER NOT NULL)`. Session lists and user profiles are serialized to JSON via Gson before storage and deserialized on read. |
| **Write policy** | `INSERT OR REPLACE` (upsert via `CONFLICT_REPLACE`) — each successful API response atomically overwrites the previous row for the same key. Only the latest snapshot is kept; no versioning or append logic. |
| **Read policy** | `SELECT` by primary key `id`; returns a `Pair<String?, Long>` of `(jsonData, timestamp)`. A null `json` signals a cache miss and triggers a network call. |
| **TTL** | Implicit via the `timestamp` column. Session lists have no hard expiry — the stale-while-revalidate pattern shows the existing row immediately and silently replaces it once the background fetch completes. User profiles check `(now − timestamp) < userPrefs.cacheExpiryMs`; a stale profile is kept as a graceful fallback when the network is unavailable. |
| **Concurrency** | All `saveCache` / `getCache` calls are suspend functions dispatched on `Dispatchers.IO`. SQLite operations never block the Main Thread; `withContext(Dispatchers.IO)` enforces this at the call site. |
| **Where used** | `HistoryCacheLoader.fetchAndCacheTutorHistory` / `fetchAndCacheStudentHistory` — write session JSON after each successful API call. `readCachedTutorHistory` / `readCachedStudentHistory` — read on L1 miss. `resolveUserProfile` — reads and writes per-user profile JSON with expiry validation. `HistoryViewModel` also writes `history_last_access_{tutorId}` fire-and-forget as an audit timestamp on every screen visit. |
| **Why SQLite over SharedPreferences** | `SharedPreferences` serializes all keys into a single XML file read entirely into memory. The history cache can hold arbitrarily large JSON arrays; SQLite provides row-level access, primary-key O(log n) lookup, and no full-file deserialization cost. |
| **Why two tiers** | L1 (`InMemoryCache`) absorbs repeated accesses within the same session with O(1) latency and no disk I/O; L2 (SQLite) survives navigation events, configuration changes, and app restarts, guaranteeing a readable offline state. The combination produces the stale-while-revalidate UX: instant response from local data + silent background update from the network. |
---


# 4. New Views

## 4.1 Flutter Version

### 4.1.1 Views Summary

| View ID | View Name | Team Member | Related Feature | Owner         |
| ------- | --------- | ----------- | --------------- |---------------|
| FV001   | Tutor Search Screen | Paola Catherine Jimenez Jaque | Tutor Search with Filters | Paola Catherine Jimenez Jaque |
| FV002   | Course Search Screen | Maria Lucia Benavides Domínguez | Course catalogue browsing & Favorites | Maria Lucia Benavides Domínguez |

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

### 4.1.3 Course Search Screen

#### View Description

A dedicated course discovery screen accessible from the bottom navigation bar (Courses tab). Students can browse the full catalogue of courses, search by name or code, mark courses as favorites for quick access, and tap any course to open its detail view (the same `CourseDetailScreen` shown from Home). The Favorites strip at the top is ordered by session recency — the course the student has had the most recent session in appears first — turning the screen into a personalized academic hub. The Home screen is intentionally trimmed to "4 of your most recent courses" so the full catalogue lives here.

---

#### UI Components

| Component | Description |
|-----------|-------------|
| **Header (logo)** | Top bar reusing `AppLogo` to keep the same identity as Home |
| **Offline banner** | Red strip shown only when the device is offline ("Offline — showing cached data") |
| **Search bar** | Text field to filter courses by name or code in real time; runs through `filterCoursesInIsolate` (background Isolate) so typing never blocks the UI thread |
| **Favorites strip** | Horizontal scrollable list of `_FavoriteCourseChip` cards for every course the student has hearted; sorted by session recency (`CourseSessionRecency.daysSinceLastSessionByCourse`) so the most recently studied favorite appears first |
| **All Courses list** | Vertical scrollable list of `CourseCard` rows with a tappable heart icon on the right (`_CourseRowWithFavorite`) to add/remove from favorites instantly |
| **Pull-to-refresh** | `RefreshIndicator` that invalidates the LRU course cache and the per-student sessions cache to force a fresh fetch |
| **Bottom navigation** | Courses tab (index 1) highlighted when on this screen; reuses the shared `AppBottomNav` so Home / Courses / Profile stay consistent across the app |

---

#### Screen Behavior

| State | Behavior |
|-------|---------|
| **Default (warm cache)** | Renders instantly from the shared `CourseRepositoryImpl` LRU cache (maxSize=1, 10-min TTL). Zero network calls on a Home → Courses navigation. |
| **Default (cold start, online)** | Shows a centered `CircularProgressIndicator`. Once the courses + student sessions are fetched in parallel via `Future.wait`, the screen reveals Favorites + All Courses. |
| **Searching** | Filters the visible list in real time by name or code using `compute()` (Isolate). Stale isolate results from earlier keystrokes are discarded by comparing the resolved query against `_lastSearchQuery`. |
| **Favorite toggled** | `FavoriteCoursesRepository.toggle()` updates the in-memory `Set<String>` instantly, persists to `SharedPreferences` best-effort, and notifies its `ValueNotifier<Set<String>>` so the heart icon and Favorites strip rebuild without a network round-trip. |
| **Cold start offline (warm cache)** | LRU cache returns the previous snapshot → catalogue renders instantly with the red "Offline" banner on top. |
| **Cold start offline (no cache)** | Friendly empty state with a `wifi_off` icon, the message "Offline. Connect to load the course catalog." and a Retry button. |
| **On reconnect** | `Connectivity().onConnectivityChanged` stream → if the last data shown came from cache fallback (`_servedFromCacheFallback`), silently re-fetches in the background so the user is never stuck on stale data. |
| **No results (search)** | Empty state with the message "No courses match your search." |
| **No results (catalog)** | Empty state with the message "No courses available." |
| **Course tapped** | Opens `CourseDetailScreen` (same view used from Home). On return, silently re-loads data so any new session is reflected in Favorites recency ordering. |
| **Dispose** | `Connectivity` subscription, `TextEditingController`, and `FavoriteCoursesRepository.changes` listener are all released to prevent memory leaks and setState-after-dispose. |

---

#### Eventual-connectivity Strategy

| Layer | Behavior |
|-------|---------|
| **L1 — LRU cache (`CourseRepositoryImpl._courseCache`)** | Static, `maxSize=1`, `ttl=10 min`. Survives widget rebuilds and is shared with Home, so Home → Courses → back is a zero-network cycle. |
| **L2 — Sessions cache (`SessionRepositoryImpl`)** | Per-student LRU used to compute "days since last session" for favorite ordering — no extra round-trip needed when offline. |
| **Connectivity detection** | `Connectivity().onConnectivityChanged` subscription updates `_isOffline` and triggers a silent refresh on reconnect when prior data was a cache fallback. |
| **Pull-to-refresh** | `CourseRepositoryImpl.invalidate()` + `SessionRepositoryImpl.invalidate(studentId)` then `_loadData()` — the only path that forces a network fetch. |
| **Persistence — favorites** | `SharedPreferences` `favorite_course_ids` (`List<String>`); writes are best-effort so transient plugin failures don't lose the in-memory toggle. |

---

#### Screen 
<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/5e573bfa-134d-425d-a940-293164472d85" />


---

## 4.2 Kotlin Version

### 4.2.1 Views Summary

| View ID | View Name | Team Member | Related Feature |
|:---|:---|:---|:---|
| V001 | Home Page | Nikol Katherin Rodriguez Ortiz | F006, F007 |
| V002 | History | Nikol Katherin Rodriguez Ortiz | F012 |
| V003 | Availability | Nikol Katherin Rodriguez Ortiz | F004 |
| V004 | Login Screen | Daniel Camilo Quimbay Velazquez | F001, F011 |
| V005 | Register Screen | Daniel Camilo Quimbay Velazquez | F001, F011 |
| V006 | Courses Applications | Daniel Camilo Quimbay Velasquez | F003 |
| V007 | Courses Details and notes | Daniel Camilo Quimbay Velasquez | F013 |
| V008 | Profile | Daniel Camilo Quimbay Velasquez | F002 |

---

### 4.2.2 History Screen

**View Description**

The History screen allows tutors to quickly review their past tutoring sessions without navigating through multiple screens. The user experience focuses on fast reading of important information, using clean visual cards, clear typographic hierarchy, and simple, intuitive navigation.

The screen maintains a minimalist structure with plenty of white space, reducing cognitive load and allowing the user to easily identify each registered tutoring session. The top title "History" together with the back button provides orientation within the app and makes it easy to return to the previous view without confusion.

Each tutoring session is represented by an independent card with rounded corners and soft shadows. This visual decision helps clearly separate each session and improves information scannability. The user can quickly identify where each record starts and ends, especially when many tutoring sessions are stored.

Inside each card, the information is organized hierarchically. At the top, the student's name and the type of tutoring are presented, allowing immediate recognition of the session. On the right, the tutoring price is highlighted with a differentiated color badge, improving the visibility of the economic value generated by each session.

The interface uses contextual icons to facilitate visual recognition of data without needing to read every text completely. Icons for user, calendar, clock, and money allow quick association of each section with its corresponding meaning. This improves reading speed and makes the experience more intuitive.

Secondary information such as date, time, and price uses a visual hierarchy based on typographic size and color. Descriptive labels have a softer tone while important values use greater contrast. This strategy naturally guides the user's attention to the most relevant data.

The bottom navigation maintains consistency with the rest of the application through a persistent bottom navigation bar. The active "History" section is visually highlighted using a differentiated background and prominent icon color, allowing the user to easily identify which module they are currently in.

The experience is also oriented toward efficiency. The user can review multiple sessions vertically through continuous scrolling (using a `RecyclerView`), avoiding unnecessary steps or additional interactions. This pattern improves accessibility and optimizes the history query flow.

Visually, the screen uses a warm and neutral palette based on soft beige and orange tones. This choice conveys warmth and maintains coherence with the overall application design. Moreover, the moderate use of colors avoids distractions and helps keep focus on the main information.

The interface was designed with real mobile devices in mind, prioritizing readable text sizes, large touch elements, and adaptable layout to different screen sizes (`ConstraintLayout`, `Material Design` components). This guarantees a consistent and usable experience on Android.

**UI Components (Android/Kotlin)**

| Component | Description |
|:---|:---|
| `ImageButton` / `Toolbar` | Back button at top-left to return to previous screen |
| `TextView` | Title "History" at the top, large and bold (`textAppearance="headlineSmall"`) |
| `CardView` | Container for each session with rounded corners, elevation, and ripple effect |
| `ImageView` / `CircleImageView` | Student avatar (icon or placeholder image) |
| `TextView` | Student name primary text (e.g., "María García") |
| `TextView` | Tutoring type secondary text (e.g., "Math Tutoring") |
| `TextView` / `Chip` | Price badge with colored background showing session price |
| `LinearLayout` (horizontal) | Date row: icon + formatted date (e.g., "Apr 15, 2026") |
| `LinearLayout` (horizontal) | Time row: icon + time range (e.g., "3:00 PM - 4:30 PM") |
| `BottomNavigationView` | Persistent bar with navigation options (Home, History, etc.), "History" item highlighted |
| `RecyclerView` | Vertical scrollable list of history cards with `LinearLayoutManager` |
| `SwipeRefreshLayout` | Optional pull-to-refresh to reload history |

**Screen Behavior (Kotlin + ViewModel)**

| State | Behavior |
|:---|:---|
| Default | Shows all past tutoring sessions sorted by most recent date descending (`LiveData` / `StateFlow` from `ViewModel`). |
| Loading | Displays a progress bar or shimmer effect while fetching history data from local database (`Room`) or API (`Retrofit`). |
| Empty | Shows friendly message "No tutoring sessions yet" with an illustration (`ImageView` + `TextView`). |
| Error | Shows error snackbar or banner with retry button. |
| Offline | Serves cached history data from `Room` if available, otherwise shows empty state. |
| Card tapped | (Optional) Opens a detail view (`Activity` or `Fragment`) with full session information, student feedback, and notes. |
| Scroll | Infinite scroll pagination – loads more sessions when reaching the bottom (using `PagingSource` or scroll listener). |

**Screen Mockup**

<img width="610" height="1356" alt="image" src="https://github.com/user-attachments/assets/13317a20-0ac3-4ca8-9f32-348c4cd3185e" />

---

## 4.2.3 Course Details and Notes

**View Description**

The Course Details and Notes screen provides a single place where students and tutors can inspect a course's full context before applying, booking, or starting a session. It combines course metadata (title, summary, syllabus), a compact notes area (personal notes and optional shared notes), and a list of recent sessions for the selected course.

The layout is uncluttered with clear typographic hierarchy: course title and primary actions at the top, key metadata in a summary row, notes editable inline, and recent sessions presented as cards below. The back button and persistent bottom navigation provide orientation and quick return to other areas of the app.

Notes are scoped to the course and can be marked Private (local-only) or Shared (synced). Recent sessions show the most relevant activity for the course (recent completed sessions and upcoming slots), assisting students in deciding whether to apply or continue learning.

The screen follows offline-first behavior: cached course details and cached recent sessions (Sprint 3 SQLite cache) are shown immediately while fresh data is fetched in the background. Long-running work (DB reads, network calls, image decoding) runs off the main thread and updates UI via `StateFlow`/`LiveData`.

**UI Components (Android/Kotlin)**

| Component | Description |
|:---|:---|
| `ImageButton` / `Toolbar` | Back button at top-left to return to previous screen |
| `TextView` | Course title, large and bold (`textAppearance="headlineSmall"`) |
| `ImageView` | Course cover image or placeholder |
| `Chip` / `TextView` | Short metadata row: difficulty, duration, language, price |
| `Button` | Primary CTA: "Apply" or "Book" (enabled/disabled by availability) |
| `Button` | Secondary CTA: "Contact Tutor" / "Message" |
| `CardView` | Notes editor container with edit/save controls (inline) |
| `EditText` | Notes input (local draft saved to SQLite/DataStore) |
| `Switch` / `Checkbox` | Private vs Shared note toggle |
| `TextView` | Syllabus and long-form description (collapsible) |
| `RecyclerView` | Recent sessions list (vertical) using `LinearLayoutManager` |
| `CardView` | Session card in recent list: tutor/student name, date, price, rating |
| `BottomNavigationView` | Persistent bar with navigation options, unchanged |
| `SwipeRefreshLayout` | Pull-to-refresh to refresh course data |

**Screen Behavior (Kotlin + ViewModel)**

| State | Behavior |
|:---|:---|
| Default | Show cached course details and cached recent sessions; UI bound to `StateFlow` from ViewModel. |
| Loading | Show skeleton/shimmer for cover and text while fetching fresh data from SQLite/API on `Dispatchers.IO`. |
| Empty (no notes) | Show a prompt: "Add a personal note to remember why this course matters" with an Add Note CTA. |
| Saving Note | Optimistic local save: note persisted to local DB immediately and background-synced if marked Shared. Show small "Saving..." indicator. |
| Note Save Failure (shared) | Keep local copy and mark `sync_status = pending`; surface a retry action in notes UI. |
| Offline | Display cached course details and cached recent sessions; disable actions that require immediate network (e.g., messaging) but allow adding Private notes and queue Shared notes for sync. |
| Apply / Book tapped | If online: call API via `Dispatchers.IO`, show progress, on success update local cache and navigate. If offline: insert pending application row into SQLite queue and show "Pending Sync" badge. |
| Recent session tapped | Open Session Detail screen (optional) with full session information and notes. |
| Scroll | Paginate recent sessions when approaching list end (Paging or manual load-more). |

**Caching & Storage**

- Course details and recent sessions reuse the Sprint 3 SQLite cache. Read path: In-memory L1 -> SQLite L2 -> API. L1 is small in-memory cache for the open course; L2 is `cached_course` / `cached_course_sessions` tables keyed by `course_id` with `json_payload` + `last_updated`.
- Notes: Private notes stored locally (SQLite or DataStore) and never synced. Shared notes are written locally with `sync_status` flag and queued for background sync when network returns.
- Pending apply/book actions follow the same FIFO SQLite queue used elsewhere (table `pending_applications`).

**Threading model**

- UI actions on `Dispatchers.Main` only. Database reads/writes and network calls run on `Dispatchers.IO` via `viewModelScope.launch` and `withContext(Dispatchers.IO)`.
- Parallel loads (cover image + course payload + recent sessions) use `async(Dispatchers.IO)` and `await()` to minimize perceived latency.
- All shared caches guarded by synchronization or mutexes as used in `core/cache/InMemoryCache.kt`.

**Accessibility & UX details**

- Large tappable areas for CTAs; high-contrast text for readability; content described with `contentDescription` for images.
- Collapsible syllabus with "Read more" link to keep the top area compact.
- Private notes have a clear label and a small lock icon; shared notes show sync status (✓ / syncing / ! ).

**Code locations (examples)**

- Repository / cache: `features/courses/data/CoursesRepository.kt` · `core/storage/AppDatabaseService.kt`
- ViewModel: `features/courses/presentation/CourseDetailViewModel.kt`
- UI: `features/courses/presentation/CourseDetailScreen.kt`

**Screen Mockup**

<img width="610" height="1356" alt="image" src="https://github.com/user-attachments/assets/3d4b5bce-5e6c-4c45-9463-a13b7426516f" />

---

## 5. Business Questions (BQ)

### 5.1 BQ Summary

| ID | Business Question | Type | Owner | Sprint |
|:---|:---|:---|:---|:---|
| **BQ1** | How stable and performant is the application during peak academic periods (crash rate, API latency, and failed booking/payment events)? | Type 1  | Daniel Camilo Quimbay Velásquez | 4 |
| **BQ3** | For a given student, which tutors with rating >4.5 and availability within the next 4 hours should be recommended? | Type 2 | Maria Lucia Benavides Domínguez | 2 |
| **BQ4** | What is the student search volume per hour for a tutor's specific subjects compared to their current availability? | Type 2 | Nikol Katherin Rodriguez Ortiz | 2 |
| **BQ5** | What percentage of booking attempts for the earliest available slot succeed instantly without manual confirmation? | Type 2 | Paola Catherine Jimenez Jaque | 4 |
| **BQ6** | For a given student, how many days have passed since their last tutoring session in each of their favorite courses? | Type 2 | Maria Lucia Benavides Domínguez | 4 |
| **BQ8** | Which student-side features correlate most strongly with higher booking frequency and repeat session rates over time? | Type 3 | Maria Lucia Benavides Domínguez | 3 |
| **BQ9** | How often do tutors use profile optimization tools, and which elements are most frequently updated? | Type 3 | Paola Catherine Jimenez Jaque | 4 |
| **BQ10** | What percentage of booked sessions originate from the "Combined availability" view versus the standard search results with specific availability? | Type 3 | Paola Catherine Jimenez Jaque | 4 |
| **BQ11** | During which specific hours of the week do we observe the highest volume of active tutoring sessions and bookings, and how can this aggregated schedule be packaged for local commerce (e.g., Rappi, cafes) to run targeted promotions during peak student activity? | Type 4 | Daniel Camilo Quimbay Velásquez | 4 |
| **BQ14** | What is the cancellation rate of confirmed tutoring sessions within 12 hours of start time under the current deposit-based confirmation policy during exam weeks? | Type 5 | Daniel Camilo Quimbay Velásquez | 4 |
| **BQ15** | Does the average homepage load time exceed the performance threshold of 2 seconds, and in what percentage of sessions is this target not met? | Type 1 | Nikol Katherin Rodriguez Ortiz | 3 |
| **BQ16** | What is the weekly percentage of tutors who use the history view feature? | Type 3 | Nikol Katherin Rodriguez Ortiz | 4 |


---

### 5.2 BQ6 – Days Since Last Session per Favorite Course
**Question:** For a given student, how many days have passed since their last tutoring session in each of their favorite courses?
> Implemented by Maria Lucia Benavides Domínguez

#### Type of BQ
This is a **Type 2 Business Question (Personalization / Real-time decision support)** because it:
- Produces a per-student, per-course signal that drives an immediate UI decision (which favorite is shown first, and which one should be nudged for re-booking).
- Operates over the student's own historical session data, not aggregated cohort metrics.
- Is computed on every screen entry so the answer is always anchored to the current calendar day — a stale "5 days ago" rendered as "5 days ago" tomorrow would be wrong.

#### How the Question is Answered

Unlike BQ9 (which runs as a Bronze → Silver → Gold pipeline on the backend), **BQ6 is computed entirely client-side on the Flutter device**. The backend already exposes the full session history endpoint, so the only new logic lives in a pure-domain Dart service. This keeps the network surface unchanged and lets the answer be served instantly from cache even when offline.

**Core Logic**

For each `(studentId, courseId)` pair where the student has hearted the course, the device:
1. Loads the student's full session list via `SessionRepositoryImpl.getStudentSessions(studentId)` — already a cached call (LRU, per-student).
2. Filters out sessions that don't qualify as "completed past sessions" (future starts, missing dates, or cancelled / rejected / declined / no-show statuses).
3. For each remaining session, groups by `courseId` and keeps the **latest** `startDateTime` per course.
4. Subtracts that latest day from the current calendar day (date-only, no hours) and returns the integer number of whole days.

The favorites strip in the Courses screen uses this map to:
- **Sort** the favorites — smallest "days since" first → most recently studied course on the left.
- **Label** each favorite ("Last session today" / "yesterday" / "N days ago" / "No sessions yet").
- **Nudge** courses where the gap reaches `nudgeThresholdDays = 7` ("Time to book again" or "Book your first session" for never-booked courses).

**Processing Steps**

| Step | Layer | Description |
|------|-------|-------------|
| 1. Read | Data | `SessionRepositoryImpl.getStudentSessions(studentId)` returns the LRU-cached `List<SessionEntity>` (or fetches `GET /tutoring-sessions/student/:studentId` once on cache miss). |
| 2. Read favorites | Data | `FavoriteCoursesRepository.ids` returns the in-memory `Set<String>` of favorite `courseId`s (mirror of `SharedPreferences` `favorite_course_ids`). |
| 3. Filter past sessions | Domain | `CourseSessionRecency._countsAsPastSession` keeps only sessions whose status is not in `{cancelled, rejected, declined, no_show}` and whose `startDateTime` is on or before `now`. |
| 4. Group + reduce | Domain | `CourseSessionRecency.daysSinceLastSessionByCourse` walks the filtered list once, keeping the latest `_dateOnly(startDateTime)` per `courseId` in a `Map<String, DateTime>`. |
| 5. Convert to days | Domain | For every entry, `now.difference(latestDay).inDays` → `Map<String, int>`. Using date-only differences avoids "23 hours ≠ 1 day" off-by-one bugs. |
| 6. Sort favorites | Presentation | `_CoursesScreenState._sortedFavoriteCourses` orders favorites by ascending "days since"; never-booked favorites fall through to alphabetical-by-name. |
| 7. Render | UI | Favorite chips show the recency label; the screen highlights courses past the nudge threshold with a "Time to book again" hint. |

#### Derived Metrics

| Metric | Formula |
|--------|---------|
| **`daysSince(courseId)`** | `floor(now_date − max(session.startDate where session.courseId = courseId AND session.status ∉ excluded AND session.startDate ≤ now))` in calendar days |
| **`shouldNudge(courseId)`** | `daysSince(courseId) is null OR daysSince(courseId) ≥ nudgeThresholdDays` (default `7`) |
| **Favorite ordering key** | `daysSince(courseId) ?? +∞`, ties broken by `course.name` ASC |
| **Per-favorite label** | `0 → "today"`, `1 → "yesterday"`, `N → "N days ago"`, `null → "No sessions yet"` |

#### Pipeline Architecture (client-side)

| Layer | Contents |
|-------|----------|
| **Source** | Backend endpoint `GET /tutoring-sessions/student/:studentId` (already used by Home — **no new backend route needed**). |
| **L1 — Sessions cache** | `SessionRepositoryImpl._sessionsCache` — static `LRUCache<String, List<SessionEntity>>` keyed by `studentId`, TTL from `HomeRemoteMemoryCachePolicy`. Survives screen rebuilds and is shared with Home. |
| **L1 — Favorites cache** | `FavoriteCoursesRepository._ids` — in-memory `Set<String>`, mirrored to `SharedPreferences` (`favorite_course_ids`). Read is O(1); writes are best-effort persisted. |
| **Domain** | `CourseSessionRecency.daysSinceLastSessionByCourse(sessions, {reference})` — pure function, dependency-free, easily unit-testable with an injected `reference` `DateTime`. |
| **Presentation** | `CoursesScreen._sortedFavoriteCourses` (ordering) + favorite chip widget (label + nudge). Rebuild driven by `FavoriteCoursesRepository.changes` (`ValueNotifier<Set<String>>`) and connectivity stream. |

#### Architectural Location

```
features/home/
├── data/repositories/
│   ├── session_repository_impl.dart        ← L1 LRU per student
│   └── favorite_courses_repository.dart    ← in-memory Set + SharedPreferences
├── domain/services/
│   └── course_session_recency.dart         ← BQ6 pure logic (this file)
└── presentation/screens/
    └── courses_screen.dart                 ← consumes both, renders Favorites strip
```


#### Eventual-connectivity Behavior

Because BQ6 is computed from a cached source list, the answer is available in every connectivity state:

| State | Answer behavior |
|-------|-----------------|
| **Online, warm cache** | Reads L1 → computes synchronously → renders in the same frame. Zero network call. |
| **Online, cold cache** | `Future.wait` fetches courses + sessions in parallel; on resolve, computation runs and Favorites strip re-orders. |
| **Offline, warm cache** | Last-known session list is reused → recency values reflect the device clock, so "days since" is still trustworthy even with no network. |
| **Offline, no cache** | Favorites strip falls back to alphabetical order; nudge defaults to "Book your first session" for unknown recency. |
| **Reconnect** | `Connectivity().onConnectivityChanged` triggers a silent `_loadData(silent: true)` if the previous load was a cache fallback, refreshing recency without UI flicker. |

#### Visualization Justification
- Recency surfaces directly on each favorite chip ("Last session 3 days ago"), so the answer to BQ6 is visible at a glance — no extra screen or modal needed.
- Ordering favorites by recency turns the strip itself into a visual answer: leftmost = most active course, rightmost = stale or never-booked.
- The 7-day nudge threshold matches typical academic weekly cadence, encouraging consistent practice without spamming users who just had a session.

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/97849219-e51e-42a3-9d53-720ad4a0d8e5" />

#### Business Value
- **Personalized re-engagement**: students see at a glance which favorite course they've neglected, lowering the discovery cost of "what should I book next?".
- **Drives repeat bookings**: the nudge nudges users toward additional sessions in courses they care about, directly feeding [[bq5-instant-booking-rate]] and the platform's commission revenue.
- **Zero new backend cost**: reuses the existing `/tutoring-sessions/student/:studentId` endpoint and the device-local SharedPreferences, so the feature ships with no schema change, no new pipeline, and no additional cloud spend.
- **Offline-first by design**: leveraging the L1 LRU sessions cache means the answer is available even on weak campus Wi-Fi or in classrooms with no signal — a frequent reality for the target audience.

#### Rationale

BQ6 deliberately avoids a backend pipeline because the question is **per-student, low-volume, and cheap to recompute**:

- **Why client-side, not Bronze → Silver → Gold?**
  The input data (`sessions[]`) is already fetched for Home; reusing the LRU cache means BQ6 costs one `Map` walk over a list typically smaller than 50 items. Pushing this to the backend would add latency without changing the answer.

- **Why a pure domain service?**
  `CourseSessionRecency` has no Flutter, no I/O, no `DateTime.now()` capture beyond the optional `reference` parameter. That makes it trivially unit-testable and reusable from any future surface (widget tests, an analytics export job, a Kotlin twin) without bringing in transitive dependencies.

- **Why exclude cancelled / rejected / declined / no_show?**
  A cancelled booking doesn't represent practice — counting it would mislead the recency signal and the nudge ("Time to book again" wouldn't trigger when it should).

- **Why date-only (`_dateOnly`) instead of hour-precise math?**
  "Last session 1 day ago" should match human intuition: a session at 11pm yesterday and one at 1am today both feel like "yesterday" and "today" respectively. Comparing dates eliminates the 23-hour ≠ 1-day off-by-one.

- **Why a `nudgeThresholdDays` constant?**
  Centralising the threshold keeps the UI label and the recommendation logic in sync. Tuning the nudge is one constant change away from a product experiment.

#### Analytics Pipeline Diagram

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/737d1b8b-87b1-4d0e-b859-3c24670f2756" />


---

### 5.3 BQ9 – Tutor Profile Optimization Usage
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


### 5.4 BQ11 - Peak Tutoring Session Hours for Local Commerce

**Question:** During which specific hours of the week do we observe the highest volume of active tutoring sessions, and how can this aggregated schedule be packaged for local commerce (e.g., Rappi, cafes) to run targeted promotions during peak student activity?
> Implemented by Daniel Camilo Quimbay Velasquez

#### Type of BQ

This is a **Type 4 Business Question (Benefits from data / Monetizing aggregated usage trends with third parties)** because it:

- Aggregates existing operational data (session timestamps) into an anonymized, derivative dataset with standalone commercial value.
- Targets an external stakeholder (local commerce) rather than an internal product decision, making the data itself the product.
- Requires no personal identifiable information -- only time-bucket counts -- so it is safe to package and license to third parties.
- Opens a new revenue stream: the platform can sell weekly "heatmap reports" or API access to businesses near campuses.

#### How the Question is Answered

BQ11 is computed entirely server-side via a single Firestore collection scan over `tutoring_sessions`. No new write path, no client changes, and no external dependency. The result is served through a dedicated REST endpoint and embedded in the existing analytics dashboard.

**Core Logic**

The service method `getPeakSessionHours()` in `AnalyticsService`:

1. Reads all documents from the `tutoring_sessions` Firestore collection.
2. Filters out sessions whose status is `cancelled`, `declined`, or `rejected` -- only completed, confirmed, or in-progress sessions count as "active."
3. Extracts the session timestamp from `scheduledStart` (falling back to `scheduledDateTime`, then `startDateTime`) using the `safeToDate()` helper that handles Firestore Timestamp, `Date`, string, and number formats.
4. Negatively converts each timestamp to UTC `dayOfWeek` (0 = Sunday, 6 = Saturday) and `hourOfDay` (0 -- 23).
5. Counts sessions per `(dayOfWeek, hourOfDay)` bucket into an in-memory `Map<string, number>`.
6. Builds two views:
   - **topHours**: sorted descending by count (ties broken by day then hour), limited to N (default 5).
   - **heatmap**: a full 7 &times; 24 grid with zero-fill for empty buckets, ready for Chart.js or similar heatmap renderers.
7. Returns the result wrapped with `timezone: 'UTC'` and `totalSessions`.

The controller at `GET /analytics/peak-session-hours` validates the optional `limit` query parameter (must be a positive integer), delegates to the service, and wraps the response in `{ success: true, ... }`.

**Processing Steps**

| Step | Layer | Description |
|------|-------|-------------|
| 1. Read | Data | `db.collection('tutoring_sessions').get()` -- full scan via Admin Firestore SDK (no index required). |
| 2. Filter | Service | Discards documents where `status` in `{cancelled, declined, rejected}`. |
| 3. Extract | Service | Resolves best-available timestamp field (`scheduledStart` &gt; `scheduledDateTime` &gt; `startDateTime`). |
| 4. Bucket | Service | Groups by UTC `dayOfWeek` &times; `hourOfDay`, increments in-memory counter. |
| 5. Rank | Service | Sorts bucket entries by `count DESC, dayOfWeek ASC, hourOfDay ASC`; slices top N. |
| 6. Pad heatmap | Service | Generates complete 7x24 grid with zero counts for empty buckets. |
| 7. Serve | Controller | Wraps result in `{ success, timezone, totalSessions, topHours, heatmap }`. |
| 8. Visualize | Dashboard | Embedded in `GET /analytics/dashboard` as "Peak Campus Study Hours (BQ11)" section with a ranked table. |

#### Derived Metrics

| Metric | Formula |
|--------|---------|
| **`totalSessions`** | `COUNT(sessions WHERE status NOT IN {cancelled, declined, rejected})` |
| **`count(day, hour)`** | `COUNT(sessions WHERE dayOfWeek = day AND hourOfDay = hour AND status not excluded)` |
| **Top N time blocks** | `topHours = ARRAY_SORT(counts BY count DESC, day ASC, hour ASC)[:limit]` |
| **Heatmap density** | `heatmap[day][hour] = count(day, hour) ?? 0` over the full 7&times;24 grid |

#### Pipeline Architecture

| Layer | Contents |
|-------|----------|
| **Source** | Firestore collection `tutoring_sessions` (already populated by the booking flow -- no new data source needed). |
| **L1 -- Raw scan** | `db.collection('tutoring_sessions').get()` -- full read; no indexes, no filters at the database level. |
| **L2 -- In-memory aggregation** | `Map<string, number>` keyed by `"${dayOfWeek}-${hourOfDay}"`; single pass O(n). |
| **L3 -- Response shape** | Two projections: `topHours` (ranked slice) and `heatmap` (dense 7x24 matrix). |
| **Gold -- API** | `GET /analytics/peak-session-hours?limit=5` |
| **Gold -- Dashboard** | `GET /analytics/dashboard` HTML section with ranked table. |

#### Architectural Location

```
src/modules/analytics/
├── analytics.service.ts          ← getPeakSessionHours() (lines 1039-1117)
├── analytics.controller.ts       ← GET /analytics/peak-session-hours (lines 461-507)
│                                  ← GET /analytics/dashboard (lines 585-883, BQ11 section)
└── analytics.module.ts           ← routes registered under 'analytics' prefix
```

#### Data Flow

```
tutoring_sessions (Firestore)
        |
  db.collection('tutoring_sessions').get()
        |
  filter status ∉ {cancelled, declined, rejected}
        |
  safeToDate(timestamp) → getUTCDay() + getUTCHours()
        |
  Map<"day-hour", count>  ← in-memory aggregation
        |
  +-- topHours  (sort DESC count, slice limit)
  +-- heatmap   (7×24 zero-padded grid)
        |
  GET /analytics/peak-session-hours  ← JSON response
  GET /analytics/dashboard           ← HTML table in dashboard
```

#### Visualization Justification

- The ranked table (dashboard) makes the answer to "which hours are peak?" immediately scannable: #1, #2, #3 with day label, hour label, and session count.
- The full 7 &times; 24 heatmap array is designed for a Chart.js matrix plugin or a third-party heatmap widget, which could be rendered on a dashboard page or exported as a CSV for commerce partners.
- UTC timestamps ensure the answer is portable across time zones; a downstream commerce partner can apply their own campus-local offset.

#### Business Value

- **New revenue stream**: The weekly heatmap can be licensed to local businesses (Rappi, campus cafes, food trucks) that want to align marketing spend with student foot traffic. A cafe near campus, for example, could push "20 % off iced coffee" notifications during the Tuesday 10:00 slot when 18+ tutoring sessions are actively running.
- **Zero marginal cost**: The data already exists in Firestore as a byproduct of the booking system; the aggregation is a single collection scan with no new infrastructure, no partner integration on the read path, and no ETL pipeline.
- **Privacy-safe**: Only aggregate counts are exposed -- no student IDs, no course details, no tutor identities. The product is statistical, not personal.
- **Defensible moat**: Competitors without a booking platform cannot produce this dataset. It strengthens the platform's value proposition to the university ecosystem beyond just tutoring.

#### Rationale

- **Why a full Firestore scan instead of a pre-aggregated collection?**
  At current scale (hundreds to low thousands of sessions), scanning the entire collection on every request is fast enough (sub-200 ms) and avoids any write-side complexity. A pre-aggregated `session_hourly_counts` collection can be introduced as a Bronze &rarr; Silver pipeline when the collection grows past tens of thousands of documents.

- **Why UTC and not local time?**
  UTC is the neutral interchange format. The platform may expand to multiple campuses in different time zones; storing and serving in UTC allows each consumer (dashboard, commerce partner) to apply their own offset. The `heatmap` consumer can convert by shifting rows.

- **Why exclude cancelled / declined / rejected?**
  Only active sessions represent real student presence on campus. A cancelled session does not generate foot traffic, so counting it would inflate the commercial signal and mislead partners who pay for promotion slots.

- **Why an optional `limit` parameter?**
  The default top 5 is useful for a quick dashboard glance, but a commerce partner negotiating a weekly promotion might want the top 10 or all 168 buckets to decide which hours to target. The heatmap is always complete regardless of `limit`.

- **Why the full 7x24 heatmap alongside topHours?**
  `topHours` answers "which are the peaks" (the question's first half), while `heatmap` enables the second half ("package for local commerce"). A partner can run their own clustering or overlay their delivery-cost model on the full grid without needing a second API call.

#### Analytics Pipeline Diagram

```
Bronze                        Silver                        Gold
─────────────────────────────────────────────────────────────────────
tutoring_sessions         in-memory aggregation          GET /analytics/peak-session-hours
(Firestore collection)          |                              |
  |                              +-- group by (day, hour)      +-- { success, timezone,
  |                              +-- count per bucket               totalSessions,
  |                              +-- sort DESC                      topHours[{day,hour,count}],
  |                              +-- slice N                        heatmap[168] }
  |                              |
  |                              +-- 7×24 zero-pad
  |                              |
  v                              v                              v
[Raw booking events]      [Ranked time blocks           [JSON API + Dashboard
                          + dense heatmap]               HTML table]
```




### 5.5 BQ16 - Use of history by tutor

**Owner:** Nikol Katherin Rodriguez Ortiz

> **Question:** What is the weekly percentage of tutors who use the history view feature?
---
#### Type of BQ
This is a **Type 3 Business Question (Features Analysis)** because it:
- Measures the adoption rate of an existing feature (the history view)
- Uses internal telemetry data collected from tutor interactions
- Helps the business decide whether to keep, improve, or remove the history view feature based on real usage
- Provides evidence about user acceptance to support UX/UI decisions
---
#### How the Question Is Answered
For each tutor interaction with the history view within a defined weekly window, an analytics event is built containing:
- The tutor identifier (`tutorId`)
- The type of event triggered (`eventType = "history_view_opened"`)
- The exact moment the event occurred (`timestamp`)
- Optional contextual data (`metadata`)

Then, across all events of the selected week, the following are computed:
- **Unique tutors using the feature** — distinct count of `tutorId` values across all events
- **Total active tutors** — total number of registered tutors retrieved from the users collection
- **Weekly usage percentage** — percentage of active tutors who opened the history view at least once

The BQ is answered with one main outcome:
1. What percentage of tutors used the history view this week? → **X%**

Complementary outputs include the daily event distribution and the top tutors by event count.

---
#### Processing Steps (High-Level Summary)
1. Read raw events from the `history_analytics` Firestore collection, filtering by `eventType = 'history_view_opened'` and the selected weekly window (`weekStart` to `weekEnd`)
2. Join with the `users` collection to retrieve all registered tutors (`isTutor = true`) and enrich event data with tutor names
3. Filter valid events — exclude:
   - Events with missing or null `tutorId`
   - Events outside the selected weekly range
4. Per event, evaluate:
   - Whether the tutor is already counted in the unique tutors set
5. Aggregate:
   - `totalEvents` — total valid history view events in the week
   - `uniqueTutorsUsing` — distinct tutors who triggered at least one event
   - `totalActiveTutors` — total tutors retrieved from the users collection
6. Calculate final metrics:
   - `weeklyPercentage = (uniqueTutorsUsing / totalActiveTutors) × 100`
   - `eventsByDay` — grouped event count per day of the week
   - `topTutors` — ranked list of tutors by event count, including tutor name
7. Return BQ16 answer via `GET /analytics/history/bq16` or `GET /analytics/history/bq16/week?start=...&end=...`
---
#### Metrics Derived from This Processing
| Metric | Description |
|---|---|
| **Active Tutors (Cohort)** | Total number of registered tutors retrieved from the users collection |
| **Unique Tutors Using Feature** | Distinct tutors who opened the history view at least once in the week |
| **Weekly Usage Percentage (%)** | Percentage of active tutors who used the history view during the selected week |
| **Total Events** | Raw count of all history view events recorded in the week |
| **Events by Day** | Distribution of events across each day of the selected week |
| **Top Tutors** | Ranked list of the most active tutors by event count, including their names |
| **BQ16 Answer** | Numeric: the weekly percentage of tutors using the history view |
| **Temporal Trend** | Whether the weekly usage percentage grows, remains stable, or decreases across multiple weeks |
---
#### Pipeline Diagram

<img width="45%" alt="image" src="https://github.com/Team23-ISIS3510/.github/blob/main/sprint%204/bq16.png" />



---

# 6. Sprint Deliverables — Consolidated Summary

This section answers the six points required for the project-level wiki, with **side-by-side Flutter / Kotlin tables** so each strategy can be compared between platforms.

---

## 6.1 Features delivered (cross-sprint)

### 6.1.1 Flutter

| Feature | Sprint 2 | Sprint 3 | Sprint 4 |
|---------|:--------:|:--------:|:--------:|
| Email / Password Authentication (Firebase) | ✅ | | |
| Google Sign-In | ✅ | | |
| Home dashboard (courses + sessions overview) | ✅ | | |
| Profile management with triple-layer cache (LRU + disk + network) | ✅ | | |
| Course detail screen with tutor list | | ✅ | |
| "Top Rated & Available Soon" tutor carousel | | ✅ | |
| Your Go-To Tutor recommendation | | ✅ | |
| Instant slot booking (one-tap confirmation) | | ✅ | |
| Offline pending-sessions queue + auto-sync on reconnect | | ✅ | |
| Location-aware UI (on-campus vs virtual banner) | | ✅ | |
| Context-aware greeting (time + sessions) | | ✅ | |
| Recommended courses (booking-history based) | | | ✅ |
| Motion alert — shake-to-emergency email | | | ✅ |
| Alert history screen | | | ✅ |
| Tutor Search with Filters (price · rating · location · course) | | | ✅ |
| Courses Catalog Browser with Favorites & Offline Mode | | | ✅ |

### 6.1.2 Kotlin

| Feature | Sprint 1 | Sprint 2 | Sprint 3 | Sprint 4 |
|---|:---:|:---:|:---:|:---:|
| F001 — Secure Multi-Provider Auth (Firebase Email/Password) | | ✅ | | |
| F005 — Shake-to-Report Bug (Accelerometer + email intent) | | ✅ | | |
| F006 — Session Overview (Incoming and upcoming sessions) | | ✅ | | |
| F007 — Occupancy Analysis (Workload vs slots) | | ✅ | | |
| F008 — Tutor Recommendations (Collaborative filtering) | | ✅ | | |
| F009 — Stability Dashboard (Telemetry) | | ✅ | | |
| F011 — Google Authentication (Sign-up and login with Google) | | ✅ | | |
| F002 — Profile Management (Triple-Layer Cache) | | | ✅ | |
| F003 — Course Catalog & Application (Offline w/ SQLite) | | | ✅ | |
| F004 — Availability Management (CRUD for time slots) | | | ✅ | |
| F012 — Past Tutoring History (Complete history) | | | | ✅ |
| F013 — Course Details and Notes (Course notes, recent sessions) | | | | ✅ |

---

## 6.2 Business Questions covered (cross-sprint)

Same BQs, two perspectives — the table makes it obvious which sprint a BQ was introduced in and which platform implements it.

| BQ | Question | Type | Sprint | Owner | Flutter | Kotlin |
|----|----------|:----:|:------:|-------|:-------:|:------:|
| BQ1 | Stability + performance during peak periods (crash rate, latency, failed bookings) | 1 | 4 | Daniel Camilo Quimbay | | ✅ |
| BQ3 | Tutors with rating > 4.5 available in the next 4 hours | 2 | 4 | Maria Lucia Benavides | ✅ | |
| BQ4 | Hourly student search volume per subject vs availability | 2 | 2 | Nikol Katherine Rodriguez | | ✅ |
| BQ5 | % of bookings confirmed instantly without manual confirmation | 2 | 4 | Paola Catherine Jimenez | ✅ | |
| **BQ6** | Days since last session per favorite course | **2** | **4** | **Maria Lucia Benavides** | **✅** | |
| BQ8 | Student-side features correlated with higher booking frequency | 3 | 4 | Maria Lucia Benavides | ✅ | |
| BQ9 | Tutor profile-optimization usage (which fields updated, how often) | 3 | 4 | Paola Catherine Jimenez | ✅ | |
| BQ10 | % of bookings originating from carousel vs search | 3 | 4 | Paola Catherine Jimenez | ✅ | |
| BQ11 | Peak tutoring session hours packaged for local commerce promotions | 4 | 4 | Daniel Camilo Quimbay | | ✅ |
| BQ14 | Cancellation rate within 12 h under the deposit policy (exam weeks) | 5 | 4 | Daniel Camilo Quimbay | | ✅ |
| BQ15 | Does Home load exceed the 2 s performance threshold? | 1 | 3 | Nikol Katherine Rodriguez | | ✅ |
| BQ16 | Weekly % of tutors using the history view feature | 3 | 4 | Nikol Katherine Rodriguez | | ✅ |

---

## 6.3 Eventual connectivity strategies

### 6.3.1 Flutter

| Strategy | Where used | Sprint | How it works |
|----------|------------|:------:|-------------|
| `Connectivity().onConnectivityChanged` stream — banner + auto-refresh on reconnect | Home, Courses, Tutor Search | 3 (Home), 4 (rest) | Listener updates `_isOffline`; on reconnect, triggers a silent re-fetch if the last data shown came from a cache fallback. Subscriptions cancelled in `dispose()`. |
| `SyncService.syncPendingSessions` triggered on reconnect + on `AppLifecycleState.resumed` | Offline booking queue | 3 | Bookings created without internet are appended to a SQLite queue; on reconnect they are POSTed in order and the in-memory LRU is invalidated so the new sessions are re-fetched fresh. |
| Best-effort `ProfileRepositoryImpl.syncPendingUpdate` on reconnect | Profile screen | 3 | Profile edits queued offline are pushed once network returns. |
| Remote-first → SQLite L2 fallback (no-banner) for catalog + history | Courses screen | 4 | If the API throws on a cold start, the repository transparently serves the last SQLite snapshot so the screen never shows an error when cached data exists. |
| Stale-while-revalidate carousel | Course detail (Top Rated & Available Soon) | 3 | Hive snapshot served immediately; remote refresh runs in parallel and replaces the snapshot on success. |

### 6.3.2 Kotlin

| Strategy | Where used | Sprint | How it works |
|----------|------------|:------:|-------------|
| Coroutine-based `Dispatchers.IO` cascade (L1 → L2 → API) | History view | 4 | Sequential cascade inside a single `viewModelScope.launch`; serves cached payload immediately if the API fails. |
| `MutableStateFlow` `Loading → Success(isFromCache) → Error` state machine | History view | 4 | UI binds to the flow; an orange "Showing saved data" badge is shown when `isFromCache = true`. |
| Persistent SQLite cache survives restarts | Course catalog, history, sessions | 3 (catalog), 4 (history) | App reopens on a cold network with the last good payload. |
| `SwipeRefreshLayout` invalidates L1 + L2 to force fresh fetch | History view | 4 | User-driven hard refresh. |

---

## 6.4 Local storage strategies

### 6.4.1 Flutter

| Technology | Data | Sprint | Why chosen |
|------------|------|:------:|-----------|
| In-memory `LRUCache<K,V>` with TTL | Course catalog (1 row), per-student sessions, profile reads, available tutors, returning tutor | 3 (sessions, tutors), 4 (catalog) | Sub-millisecond reads on warm navigation; bounded memory; TTL prevents intra-session staleness. Static so the cache outlives widget rebuilds. |
| **SQLite (`sqflite`) — `AppDatabaseService` singleton** | `cache_upcoming_sessions`, `cached_go_to_tutor`, `cache_courses_catalog` (new in S4), `cache_student_sessions_full` (new in S4) | 3 (sessions, tutor), **4 (catalog + full sessions)** | Survives restarts; payload stored as JSON `TEXT` with `last_updated INTEGER`. Schema versioned (`_dbVersion = 3`) with migration branches. |
| Hive box (`AvailableTutorsHiveCache`) | Top Rated & Available Soon carousel — one JSON blob per `courseId` | 3 | Hive is faster than SQLite for single-key blob reads in the hot carousel path. |
| `SharedPreferences` | Favorite course IDs (`favorite_course_ids`), motion alert settings, profile prefs | 3 (profile), 4 (favorites) | Tiny scalar payloads, read-many-write-rarely, no relational queries needed. |
| Drift (SQLite ORM) | `pending_sessions` queue for offline-created bookings | 3 | Typed queries for the structured queue that survives the round-trip from offline to confirmed. |

### 6.4.2 Kotlin

| Technology | Data | Sprint | Why chosen |
|------------|------|:------:|-----------|
| `InMemoryCache` (LRU `LinkedHashMap`, `@Synchronized`) | Per-student / per-tutor session lists, resolved user profiles | 3 | O(1) read/put/evict; access-ordered LRU keeps recently visited tutors hot. |
| **SQLite (`CacheDatabase`)** — `cache_home`, `cache_history` | Home payload, full enriched history (sessions + stats + uniqueCourses) | 3 (home), 4 (history) | Persistent JSON blob per key, primary-key lookup, survives restarts. `INSERT OR REPLACE` upsert. |
| `SharedPreferences` | `history_filter_course`, `history_filter_start_date`, `history_filter_end_date` | 4 | Persists active filter selections across restarts; cleared on logout for privacy. |

---

## 6.5 Multi-threading strategies

### 6.5.1 Flutter

| Strategy | Where used | Sprint | How it works |
|----------|------------|:------:|-------------|
| `compute()` isolate — `prepareCoursesViewInIsolate` | Courses screen — BQ6 recency + favorites sort | 4 | Spawns a background isolate; only primitives cross the boundary; sequence number discards stale results. |
| `compute()` isolate — `filterCoursesInIsolate` | Home + Courses search bar | 3 (Home), 4 (Courses) | Case-insensitive `where` over the full catalog runs off the UI thread. |
| `Timer`-based debounce (300 ms for catalog search, 400 ms for tutor search) | Courses screen, Tutor Search screen | 4 | Cancels pending timer on each keystroke; converts O(n) keystroke spawns into O(1) per word. |
| `Future.wait` for parallel I/O | Home (`loadCourses` + `loadSessions` + `loadPendingSessions`), Courses (`getCourses` + `getStudentSessions`) | 3, 4 | Two independent HTTP calls travel in parallel; the screen waits on the slower one. |
| `AppLifecycleState.resumed` hook for foreground sync | Home | 3 | Detects app returning to foreground and triggers a reconnect sync that the connectivity stream can miss. |

### 6.5.2 Kotlin

| Strategy | Where used | Sprint | How it works |
|----------|------------|:------:|-------------|
| `viewModelScope.launch { withContext(Dispatchers.IO) { … } }` cascade | History view (L1 → L2 → API) | 4 | All cache reads, the network call, and in-memory filtering run on the IO dispatcher; control returns to `Dispatchers.Main` for `_uiState.value = Success(...)`. |
| `MutableStateFlow` as a thread-safe UI bridge | History view ViewModel | 4 | Coroutine-native, replays the last value to new subscribers (survives rotation). |
| Structured cancellation via `viewModelScope` | All ViewModels | 2+ | Coroutines bound to the ViewModel are cancelled when the user navigates away, preventing late `setState`-equivalents. |

---

## 6.6 Caching strategies

### 6.6.1 Flutter

| Layer | Implementation | Sprint | Eviction / TTL |
|-------|---------------|:------:|----------------|
| L1 — in-memory LRU | `LRUCache<String, V>` (generic), one static instance per repository | 3 (existing), 4 (extended to catalog + full sessions) | `maxSize` + per-entry TTL (10 min catalog, tuned in `HomeRemoteMemoryCachePolicy` for sessions) |
| L2 — persistent SQLite | `AppDatabaseService` — single JSON-payload row per key with `last_updated INTEGER` | 3 (existing), **4 (catalog + sessions)** | No TTL; overwritten on every successful fetch; cleared on logout via `clearAll()` |
| L3 — Hive blob | `AvailableTutorsHiveCache` — per-`courseId` JSON blob | 3 | Stale-while-revalidate: served immediately, refreshed in parallel |
| Tutor search LRU per parameter combo | `TutorSearchRepositoryImpl` — keyed by `search_${courseId}_${minRating}_${locationType}` | 4 | `maxSize=10`, `ttl=5 min`; invalidated after a booking |
| Read order | L1 hit → return; L1 miss → API call → on success write both L1 + L2; on failure → L2 read → promote to L1 → return | 4 | Pull-to-refresh drops L1 only (L2 stays as the safety net) |

### 6.6.2 Kotlin

| Layer | Implementation | Sprint | Eviction / TTL |
|-------|---------------|:------:|----------------|
| L1 — in-memory LRU | `InMemoryCache` (access-ordered `LinkedHashMap`, `maxSize=20`, `@Synchronized`) | 3 | LRU eviction at `maxSize`; per-user-profile TTL via `userPrefs.cacheExpiryMs`; no TTL for session lists (resolved via stale-while-revalidate) |
| L2 — persistent SQLite | `CacheDatabase` — `cache_home`, `cache_history` tables (`id PK, json_data TEXT, timestamp INTEGER`) | 3 (home), 4 (history) | Implicit via timestamp; `INSERT OR REPLACE` upsert; cleared on logout |
| Read order | L1 → L2 → API; stale-while-revalidate updates L1+L2 in the background on every successful API call | 3, 4 | Cache invalidated when a session is created or cancelled |
| Filter cache | Active filters held in `SharedPreferences` — applied in-memory over L1 data, never re-fetched | 4 | Persists across restarts; cleared on logout |

---

Flutter release link: https://appdistribution.firebase.google.com/testerapps/1:1056254794426:android:a6657b597388a2d7188083/releases/409m7hc6dv61g?utm_source=firebase-console

Kotlin release link: https://appdistribution.firebase.google.com/testerapps/1:1056254794426:android:7d1c09752dcd0486188083/releases/30qglc7rie7po?utm_source=firebase-console

Ethics video: https://youtu.be/jd3T2Fvip90

