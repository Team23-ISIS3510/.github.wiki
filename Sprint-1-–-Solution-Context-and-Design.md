# Sprint 1 – Solution Context and Design

## General Information
- **Sprint:** Sprint 1 – Solution Context and Design  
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


### 1.3 Revenue Model
Explain how the solution generates value and revenue.

### 1.4 Value Proposition
Clearly state the value delivered to users and stakeholders.

---

## 2. PAS (Problem–Agitation–Solution)


| # | Problem | Alternative | Proposed Solution (Feature) |
|---|---------|---------------------------------|-----------------------------|
| 1 | **Discovery Gap:** Difficulty finding students who specifically need help in his areas of expertise (e.g., Python). | Relying on "word of mouth" or waiting for students to approach him randomly in person or through fragmented groups. | **Public Tutor Profiles with Subject Tags:** A centralized marketplace where tutors broadcast their expertise, making them instantly discoverable to the right students. |
| 2 | **Scheduling Friction:** The "delay" and manual labor required to sync his personal calendar with a student's via chat. | Manual back-and-forth negotiation through WhatsApp, leading to confusion and wasted time before a session is confirmed. | **Disponibility Events (Live Calendar):** Tutors post their free hours as bookable slots, allowing students to schedule instantly without the tutor needing to reply manually. |
| 3 | **Lack of Professional Oversight:** Difficulty tracking total earnings, session history, and payment status across multiple students. | Manually tracking payments in notes or relying on bank app history (Nequi/Bancolombia) to remember who has paid and for what subject. | **Tutor Management Dashboard & Stats:** A private interface that organizes upcoming sessions, payment history, and provides earning statistics filterable by date and subject. |
| 4 | **No-show and cancellation risk:** The student loses their only study window when a tutor cancels late or doesn’t show. | Double-booking multiple tutors “just in case” or relying on informal promises in chat | Confirmation + Deposit + Cancellation Policy. One-tap confirmation with automated reminders, optional small deposit/hold, and a clear policy that prioritizes reliable tutors and reduces no-shows|
| 5 |**Uncertainty of Tutor Quality**: Students cannot assess whether a tutor will provide deep conceptual understanding or just quick answers. |Trial-and-error sessions that waste time and money, or relying on vague recommendations like “he’s good”|Teaching-Depth Peer Reviews: Post-session reviews focused on clarity, depth, and conceptual mastery rather than generic star ratings.|
| 6 |**Slow Response During Academic Crisis:** Students needing urgent help (e.g., before an exam) wait hours or days for tutor confirmation.|Posting repeatedly in multiple WhatsApp groups and hoping someone responds in time.|Real-Time Booking Engine: Students instantly book available tutors without waiting for manual confirmation.|
| 7 |**Tutor Availability Is Invisible:** Tutors with free time remain idle because students don’t know they’re available right now.|Tutors broadcast availability manually via stories, messages, or repeated group posts.|Live Availability Broadcasting: Tutor disponibility events automatically surface to students searching at that moment.|
| 8 |**Lack of Feedback Loop for Tutors:** Tutors have no structured visibility into their teaching performance, limiting continuous improvement and trust-building with students. | Tutors rely on informal comments from students or receive no feedback at all after sessions. | **Structured Post-Session Feedback & Analytics:** After each session, students submit structured feedback (clarity, depth, pacing). Aggregated analytics are displayed in the tutor dashboard to support continuous improvement and increase trust. |

---

---

## 3. Context Canvas

### Context Canvas

<img width="1000" height="1000" alt="ContextCanva" src="https://github.com/user-attachments/assets/1987904e-5da7-4c65-b32e-c071d84c5a99" />


---

## 4. Personas

### Persona 1 – Tutor

<img width="900" height="1100" alt="Empathy Map Tutor Moviles" src="https://github.com/Team23-ISIS3510/.github/blob/main/Sprint%201/MS3/PersonaTutorMoviles.drawio.png" />

### Persona 2 – Student

<img width="900" height="1100" alt="Customer Journey Map Whiteboard (2)" src="https://github.com/user-attachments/assets/a6e8fb96-3029-488a-bb7b-11eb653a0265" />


### Persona 3 – Analytics Persona

<img width="1500" height="1200" alt="AnalyticsPersona" src="https://github.com/user-attachments/assets/68e9ef57-64ca-4f50-a1e7-b7f15dc282fa" />

---

## 5. Empathy Maps

### Empathy Map 1 - Felipe [Tutor]
<img width="900" height="1100" alt="Felipe&#39;s Empathy Map" src="https://github.com/user-attachments/assets/d6feb0a0-deef-4924-8543-164990f942b2" />

### Empathy Map 2 - Indra [Student]

<img width="900" height="1100" alt="Screenshot 2026-02-05 at 9 12 43 PM" src="https://github.com/user-attachments/assets/9afa9b4c-afa7-49a4-871f-b6f94513655d" />
 

### Empathy Map 3 - Ana Maria [Student]

<img width="900" height="1100" alt="Empathy Map Nikol" src="https://github.com/Team23-ISIS3510/.github/blob/main/Sprint%201/MS3/Empathy%20map%20Nikol.jpg" />


---

## 6. Business Questions

| Type | ID | Business Question |
|------|----|-------------------|
| **Type 1** | BQ1 | How stable and performant is the application during peak academic periods (crash rate, API latency, and failed booking/payment events)? |
|            | BQ2 | What is the average response time (latency) of the Google Calendar API "Reload" requests during tutor synchronization? |
| **Type 2** | BQ3 | Which tutors with a rating > 4.5 are available for a session within the next 4 hours? |
|            | BQ4 | What is the student search volume per hour for a tutor's specific subjects compared to their current availability? |
|            | BQ5 | For a student searching for help right now, can they book the earliest slot within the next few hours without any back-and-forth? |
|            | BQ6 |Which tutors have the highest teaching-depth scores and lowest cancellation rates for repeat subject bookings? |
| **Type 3** | BQ7 |Which core feature set is most used and most retained over time (reviews, scheduling, tutor dashboard)? |
|            | BQ8 |Which student-side features (tutor search filters, session reminders, saved tutors, and review visibility) correlate most strongly with higher booking frequency and repeat session rates over time? |
|            | BQ9 | |
|            | BQ10 |What percentage of booked sessions originate from the “Combined availability” view versus the standard search results with specific availability? |
| **Type 4** | BQ11 |Which tutor segments are most likely to adopt premium visibility, and how would this affect marketplace revenue and student trust? |
|            | BQ12 | What would happen to weekly completed sessions and total revenue if we introduce “Instant Booking” (no tutor approval) during peak weeks? |
| **Type 5** | BQ13|What is the student drop-off rate at the pre-payment step of the tutoring session booking flow during exam weeks under the current mandatory pre-payment policy?|
|            | BQ14 | || Type | ID | Business Question |


## 7. VD Map

### VD Map

[Insert VD Map Image Here]

---

## 8. Functional Scenarios (FS)

### **Functional Scenario 1 — Student: Last-minute Exam Help, Book Earliest Slot**
- **User Action:** The student opens the app, searches the course by name/code, selects the topic, sets modality (online/in-person) and budget, and taps “Earliest available”. They choose one of the 2–3 matching tutors, confirm the booking, pay in-app, then join the meeting and after the session they rate and leave a short review.
- **System Response:** The app filters tutors by subject/topic, price, modality, rating/availability, and returns only tutors with open slots in the next few hours. It books the earliest slot instantly (no back-and-forth), processes payment, sends confirmation + reminders, enables “Join meeting” at session time and then prompts for review after completion.
- **Execution Context:** Exam is tomorrow; the student needs help the same night. High urgency, short time window, likely mobile use. Requires real-time availability sync, reliable payment, and meeting link readiness.

### **Functional Scenario 2 — Tutor: Fill Free Hours, Run Sessions, Track Earnings**
- **User Action:**  The tutor opens the app, switches to tutor mode, sets availability blocks, subjects, price, and preferred modality. They receive a booking notification, accept (or auto-confirm if enabled), run the session via “Join meeting”, then upload optional resources, check the new review, and review their dashboard for sessions and earnings with payout status.
- **System Response:** The app saves availability and listing settings, matches the tutor to relevant student requests, notifies new bookings, confirms sessions and updates the calendar, provides meeting access, stores session artifacts (notes/resources), ingests reviews, and updates analytics (sessions completed, earnings, payout state).
- **Execution Context:** Tutor is optimizing weekly utilization and wants low admin overhead. Needs dependable notifications, accurate scheduling, simple session workflow, and clear earnings/payout tracking.

### Functional Scenario 3 - Tutor: Syncing Google Calendar to Resolve the Coordination Gap
- **User Action:** A tutor taps the "Reload" button in the availability settings to synchronize his Google Calendar events with the application's internal cache.
- **System Response:** The application fetches the calendar data via API, identifies the events, and automatically marks those slots as "Available" in the marketplace.
- **Execution Context:** The tutor is a professional who needs his availability to stay updated without manual data entry to solve the "coordination gap".

### Functional Scenario 4 - Tutor: Monitoring System-Authorized Earnings
- **User Action:**  A tutor opens the "Earnings" section of his professional dashboard to review the total balance accumulated from his completed tutoring sessions.
- **System Response:**  The system displays the verified earnings balance and provides a status notification once the platform has authorized the payout transfer to his registered account.
- **Execution Context:** The tutor relies on the platform to provide financial transparency as part of a "reliable, data-driven academic economy". 

### Functional Scenario X
- **User Action:**  
- **System Response:**  
- **Execution Context:**  

---

## 9. Quality Scenarios (QS)


| Scenario N. | Scenario name | Quality attributes | App status and context | Changes in the context | System reaction |
|---|---|---|---|---|---|
| 1 | Peak-hour “Earliest Available” booking under load | Performance, scalability, availability, resilience | It’s peak exam week at night; many students are searching and booking at the same time. The student is on mobile and needs an immediate confirmation for the earliest slot. | API latency increases and some booking/payment requests start timing out while the student taps “Earliest available” and tries to pay. | The app shows a loading state with a short timeout, retries idempotently, and prevents duplicate bookings. If the booking can’t be confirmed quickly, it keeps the request in a pending state, notifies the student, suggests the next-closest slot, and logs the failed event for monitoring (latency, failed booking/payment rate). |
| 2 | Low/unstable connectivity during “Join meeting” and post-session review | Eventual connectivity, usability, resilience | The session is about to start; the student opens “Session Details” to tap “Join meeting”. Network is weak (campus Wi-Fi / moving between buildings). | Connectivity drops right when fetching the meeting link and later when submitting the review. | The app uses cached session details and shows the last known meeting link if already issued. If the link isn’t available, it queues the fetch and prompts the user to retry when online. After the session, the rating/review is stored locally and synced automatically once connectivity returns. |
|3| State recovery during Google OAuth redirection | Resilience, Performance | The tutor is in the middle of linking his Google Calendar and is redirected to an external browser for authentication. | The mobile OS terminates the app's process in the background due to high memory pressure from other open applications. | Upon returning from the browser, the app uses a locally saved state to return the tutor exactly to the "Sync Confirmation" screen instead of restarting the entire process. |
|4| Lack of internet connection during earnings synchronization | Eventual connectivity, Resilience | The tutor attempts to open his "Earnings" view while in a campus basement with no signal to check his payout status. | The data connection is lost exactly while the app is attempting to fetch the latest authorized payout updates from the server. | The app displays the cached earnings data from the local database and notifies the tutor that the information is currently "Offline", automatically retrying the sync once a connection returns. |
|5|  |  |  |  |  |
|6|  |  |  |  |  |
|7|  |  |  |  |  |
|8|  |  |  |  |  |

