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
(The university peer-tutoring ecosystem is currently paralyzed...)

### Solution
(Our solution is a Centralized Peer-Tutoring Marketplace...)

---

## 2. Business Questions (BQs)

| ID | Business Question | Type | Owner |
|----|-------------------|------|-------|
| **BQ14** | What is the cancellation rate of confirmed tutoring sessions within 12 hours of start time under the current deposit-based confirmation policy during exam weeks?| Type 5 | Daniel Camilo Quimbay Velásquez |
| **BQ8** | Which student-side features correlate most strongly with higher booking frequency and repeat session rates over time? |Type 3 | Maria Lucia Benavides Domínguez |
| **BQ15** |Does the average homepage load time exceed the performance threshold of 2 seconds, and in what percentage of sessions is this target not met? | Type 1 | Nikol Katherin Rodriguez Ortiz |
| **BQ10** | What percentage of booked sessions originate from the “Combined availability” view versus the standard search results with specific availability?| Type 3| Paola Catherine Jimenez Jaque |

### BQ14 

### BQ8

#### How the Question Is Answered
(content unchanged)

#### Processing Steps (High-Level Summary)
(content unchanged)

#### Metrics Derived from This Processing
(content unchanged)

#### Pipeline Diagram
(content unchanged)

---

### BQX 

### BQ10 – Booking Source Distribution (Paola Catherine Jimenez Jaque)

#### Type of BQ
(content unchanged)

#### How the Question is Answered
(content unchanged)

#### Processing Steps
(content unchanged)

#### Derived Metrics
(content unchanged)

#### Pipeline Architecture
(content unchanged)

#### Pipeline diagram
(content unchanged)

---

## 3. All the features in each app

### Flutter

### Kotlin

---

## 4. Eventual Connectivy Strategies 

### Flutter

#### Maria Lucia Benavides Domínguez

- 

### Kotlin

#### Overview 
(content unchanged)

### Nikol Katherin Rodriguez Ortiz

#### 4.1 Home Page

##### Covered Scenarios
(content unchanged)

##### Behavior
(content unchanged)

##### Strategy
(content unchanged)

###### Flow
(content unchanged)

---

#### 4.2 Availabilities

##### Covered Scenarios
(content unchanged)

##### Strategy
(content unchanged)

##### Behavior per Action
(content unchanged)

##### Pending Operations Queue
(content unchanged)

##### Automatic Synchronization
(content unchanged)

##### User Feedback
(content unchanged)

---

## 5. Local Storage Strategies

### Flutter 

#### Maria Lucia Benavides Domínguez

##### Local Storage Strategy
(content unchanged)

###### 1. SharedPreferences (Key-Value)
(content unchanged)

###### 2. SQLite (Local Database)
(content unchanged)

###### 3. Local Files (Private App Storage)
(content unchanged)

##### Privacy Decision
(content unchanged)

##### Summary
(content unchanged)

---

### Kotlin

#### Nikol Katherin Rodriguez Ortiz

##### Technologies Used
(content unchanged)

---

##### 5.1 Home Page

###### Stored Data
(content unchanged)

###### Table: `cache_home`
(content unchanged)

###### Policy
(content unchanged)

---

##### 5.2 Availabilities

###### Stored Data
(content unchanged)

###### Benefits
(content unchanged)

---

## 6. Multithreading Strategies 

### Flutter 

#### Maria Lucia Benavides Domínguez

(content unchanged)

##### 1. Future Strategy (Request-Response Asynchrony)
(content unchanged)

##### 2. Stream Strategy (Continuous Reactive Processing)
(content unchanged)

##### 3. Isolate Strategy (Explicit Multithreading in Flutter)
(content unchanged)

---

### Kotlin

#### Problem in Sprint 2
(content unchanged)

#### Solution
(content unchanged)

---

#### 6.1 Home Page

##### Pipeline
(content unchanged)

##### Code Example
(content unchanged)

---

#### 6.2 Availabilities

##### Key Pattern: Fire-and-forget
(content unchanged)

##### Flow
(content unchanged)

##### Advantage
(content unchanged)

---

#### 6.3 Controlled Synchronization

(content unchanged)

---

## 7. Caching Strategies

### Flutter 

### Kotlin

#### Nikol Katherin Rodriguez ortiz 

##### 7.1 Caching Strategy

###### Architecture
(content unchanged)

---

###### 7.2 L1 – In-Memory Cache
(content unchanged)

###### Advantage
(content unchanged)

---

###### 7.3 L2 – SQLite Cache
(content unchanged)

---

###### 7.4 Invalidation Policies
(content unchanged)

---

###### 7.5 Home Page
(content unchanged)

---

###### 7.6 Availabilities

##### Includes
(content unchanged)

##### Temporary IDs
(content unchanged)

---

## Aditional info

- APK Link:  
- Ethics video:  