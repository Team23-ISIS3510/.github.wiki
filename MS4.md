# MS4 Delivery

*Problem/Solution Description, Analytics Persona, PAS, Context Canvas, Business Questions, and VD Map*

---

## 1. Problem and Solution Description

### 1.1 Selected Problem
The university peer-tutoring ecosystem is currently paralyzed by structural disorganization, relying on informal, decentralized channels like WhatsApp that create a significant "coordination and discovery gap." This fragmentation forces students into a 48-hour confirmation void while preventing qualified tutors from efficiently broadcasting their availability to those in need. Because there is no centralized platform for academic transparency, students are forced into a "quality gamble," risking time and money on superficial assistance rather than the deep foundational understanding required for long-term success. Ultimately, this lack of a formal marketplace transforms what should be a simple academic exchange into a frustrating, inefficient, and unreliable process for both parties.

### 1.2 Proposed Solution
Our solution is a Centralized Peer-Tutoring Marketplace that replaces informal negotiation with a professionalized, dual-sided ecosystem built on a synchronous booking engine and verified academic transparency. By centralizing the tutor-student connection, the platform allows students to move instantly from "academic crisis" to a confirmed session via real-time scheduling and verified tutor profiles that emphasize teaching depth. Simultaneously, the platform empowers tutors by providing a professional management dashboard to track performance, earnings, and availability, effectively transforming fragmented peer-help into a reliable, scalable, and data-driven academic economy.

---

## 2. Analytics Persona

*This persona represents a user focused on data, patterns, and administrative oversight rather than just the direct tutoring service.*



> **Created by**: [Name]

---

## 3. Problems-Alternative-Solutions (PAS)

*Mapping core problems to existing workarounds and our proposed technical features.*

| # | Problem | Alternative | Proposed Solution (Feature) |
|---|---------|---------------------------------|-----------------------------|
| 1 | **Discovery Gap:** Difficulty finding students who specifically need help in his areas of expertise (e.g., Python). | Relying on "word of mouth" or waiting for students to approach him randomly in person or through fragmented groups. | **Public Tutor Profiles with Subject Tags:** A centralized marketplace where tutors broadcast their expertise, making them instantly discoverable to the right students. |
| 2 | **Scheduling Friction:** The "delay" and manual labor required to sync his personal calendar with a student's via chat. | Manual back-and-forth negotiation through WhatsApp, leading to confusion and wasted time before a session is confirmed. | **Disponibility Events (Live Calendar):** Tutors post their free hours as bookable slots, allowing students to schedule instantly without the tutor needing to reply manually. |
| 3 | **Lack of Professional Oversight:** Difficulty tracking total earnings, session history, and payment status across multiple students. | Manually tracking payments in notes or relying on bank app history (Nequi/Bancolombia) to remember who has paid and for what subject. | **Tutor Management Dashboard & Stats:** A private interface that organizes upcoming sessions, payment history, and provides earning statistics filterable by date and subject. |
| 4 | **No-show and cancellation risk:** The student loses their only study window when a tutor cancels late or doesn’t show. | Double-booking multiple tutors “just in case” or relying on informal promises in chat | Confirmation + Deposit + Cancellation Policy. One-tap confirmation with automated reminders, optional small deposit/hold, and a clear policy that prioritizes reliable tutors and reduces no-shows|
| 5 |**Uncertainty of Tutor Quality**: Students cannot assess whether a tutor will provide deep conceptual understanding or just quick answers. |Trial-and-error sessions that waste time and money, or relying on vague recommendations like “he’s good.”|Teaching-Depth Peer Reviews: Post-session reviews focused on clarity, depth, and conceptual mastery rather than generic star ratings.|
| 6 |**Slow Response During Academic Crisis:** Students needing urgent help (e.g., before an exam) wait hours or days for tutor confirmation.|Posting repeatedly in multiple WhatsApp groups and hoping someone responds in time.|Real-Time Booking Engine: Students instantly book available tutors without waiting for manual confirmation.|
| 7 |**Tutor Availability Is Invisible:** Tutors with free time remain idle because students don’t know they’re available right now.|Tutors broadcast availability manually via stories, messages, or repeated group posts.|Live Availability Broadcasting: Tutor disponibility events automatically surface to students searching at that moment.|
| 8 |**Lack of Feedback Loop for Tutors:** Tutors have no structured visibility into their teaching performance, limiting continuous improvement and trust-building with students. | Tutors rely on informal comments from students or receive no feedback at all after sessions. | **Structured Post-Session Feedback & Analytics:** After each session, students submit structured feedback (clarity, depth, pacing). Aggregated analytics are displayed in the tutor dashboard to support continuous improvement and increase trust. |

---

## 4. Context Canvas

*Visual representation of the external environment, trends, and constraints.*



---

## 5. Business Questions

*Key analytical questions categorized by the five required types.*

| Type | ID | Business Question |
|------|----|-------------------|
| **Type 1** | BQ1 | How stable and performant is the application during peak academic periods (crash rate, API latency, and failed booking/payment events)? |
| **Type 2** | BQ2 | For a student currently searching for a subject, which available tutors have a rating higher than 4.5 and an open slot within the next 4 hours to resolve the coordination gap? |
|            | BQ3 | Based on the tutor's current availability events, which high-demand time slots are currently missing from their schedule where students are most actively searching for their specific expertise? |
|            | BQ4 | For a student searching for help right now, can they book the earliest slot within the next few hours without any back-and-forth? |
|            | BQ5 |For a student who has booked multiple sessions in the same subject, which tutors have historically provided the highest teaching-depth scores and lowest cancellation rates, in order to recommend the most reliable option for their next urgent booking? |
| **Type 3** | BQ6 |Which core feature set is most used and most retained over time (reviews, scheduling, tutor dashboard)? |
|            | BQ7 |Which student-side features (tutor search filters, session reminders, saved tutors, and review visibility) correlate most strongly with higher booking frequency and repeat session rates over time? |
|            | BQ8 |What percentage of booked sessions originate from the “Combined availability” view versus the standard search results with specific availability? |
| **Type 4** | BQ9 |Which tutor segments (by subject, rating, and demand level) are most likely to adopt premium visibility or featured placement options, and how would this impact overall marketplace revenue without degrading student trust? |
| **Type 5** | BQ10|What is the student drop-off rate at the pre-payment step of the tutoring session booking flow during exam weeks under the current mandatory pre-payment policy?|

---

## 6. VD Map (Value-Data Map)

*Mapping the 10 business questions to their data sources and value impact.*



---