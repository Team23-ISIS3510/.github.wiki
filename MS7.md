# UI/UX Design Deliverable

## 1. Value Proposition 

### Problem Statement
The university peer-tutoring ecosystem is currently paralyzed by structural disorganization, relying on informal, decentralized channels like WhatsApp that create a significant "coordination and discovery gap". This fragmentation forces students into a 48-hour confirmation void while preventing qualified tutors from efficiently broadcasting their availability to those in need. Because there is no centralized platform for academic transparency, students are forced into a "quality gamble", risking time and money on superficial assistance rather than the deep foundational understanding required for long-term success. Ultimately, this lack of a formal marketplace transforms what should be a simple academic exchange into a frustrating, inefficient, and unreliable process for both parties.


### Proposed Solution
Our solution is a Centralized Peer-Tutoring Marketplace that replaces informal negotiation with a professionalized, dual-sided ecosystem built on a synchronous booking engine and verified academic transparency. By centralizing the tutor-student connection, the platform allows students to move instantly from "academic crisis" to a confirmed session via real-time scheduling and verified tutor profiles that emphasize teaching depth. Simultaneously, the platform empowers tutors by providing a professional management dashboard to track performance, earnings, and availability, effectively transforming fragmented peer-help into a reliable, scalable, and data-driven academic economy.


### Value Proposition

Our platform delivers instant, reliable, and academically transparent peer tutoring by replacing fragmented, informal coordination with a centralized, real-time marketplace. Unlike existing solutions that force students to manually search availability, wait for confirmations, and gamble on tutor quality, our system enables students to book verified peer tutors instantly through synchronized calendars and academically validated profiles.

For students, this eliminates the uncertainty, delays, and inefficiencies of informal channels, allowing them to manage multiple courses and tutoring sessions in one unified platform. For tutors, it transforms ad-hoc peer help into a professionalized academic service, providing visibility, structured scheduling, and performance tracking. The result is a scalable ecosystem that turns peer tutoring from a frustrating negotiation process into a trusted, efficient academic exchange.



## 2. UI/UX Design Definition 

### 2.1 Colour Palette and Rationale

The following color palette defines the visual identity of the platform.  
It is built around **warm calico tones** to convey approachability, academic trust, and clarity, while maintaining high contrast and accessibility.



#### 🟨 Primary Colors

| Name | Color | HEX | Usage |
|----|----|----|----|
| **Main Color – Calico** | 🟨 | `#FDB61E` | Brand identity, highlights, key UI elements |
| **Calico Darker** | 🟧 | `#FF9505` | Hover states, emphasis, active elements |



#### 🟧 Action & Interactive Elements

| Name | Color | HEX | Usage |
|----|----|----|----|
| **Calico Buttons** | 🟧 | `#FAA324` | Primary buttons and call-to-action elements |
| **Calico Bullet Color** | 🟨 | `#E8DECF` | Lists, subtle highlights, decorative UI accents |



#### ⚫ Text & Iconography

| Name | Color | HEX | Usage |
|----|----|----|----|
| **Text Color** | ⚫ | `#000000` | Main body text for maximum readability |
| **Icons Color** | 🟤 | `#9E7A47` | Icons and secondary visual elements |



#### ⚪ Backgrounds & Surfaces

| Name | Color | HEX | Usage |
|----|----|----|----|
| **Main Background** | ⚪ | `#FCFAF7` | General app background |
| **Login Background** | ⚪ | `#F5F0E5` | Login and authentication screens |
| **Materials Background** | ⚪ | `#F5F0E5` | Content cards and academic materials |
| **Menu Background** | ⚪ | `#FFFFFF` | Navigation menus and drawers |



#### 🌑 Overlays & Effects

| Name | Color | HEX | Usage |
|----|----|----|----|
| **Popup Effect** | 🌑 | `#141414` (40%) | Modal overlays and focus effects |



#### Palette Rationale

- **Warm calico tones** create a friendly and supportive academic atmosphere.
- **Neutral backgrounds** reduce visual fatigue during long study sessions.
- **High contrast text and icons** improve accessibility and readability.
- **Consistent accent colors** guide user attention toward key actions.

This palette ensures visual consistency while reinforcing trust, clarity, and usability across the platform.



### 2.2 Fonts (Typography)

#### Primary Font
- **Name:** Poppins  
- **Usage:** Used as the main font across the entire application body, including general text, titles (such as the header logo and section headings), and most UI components. It is defined globally in the main CSS file.

#### Secondary Font (if applicable)
- **Name:** DM Sans  
- **Usage:** Used in specific UI elements that require high legibility at small sizes or special emphasis, such as notification badges in the header and the favorites button.  

> **Note:** There are isolated uses of other fonts like Inter in calendar/availability components and Lexend defined as a CSS variable. However, DM Sans stands out as the secondary font in navigation and interaction elements.

#### Rationale
Choosing **Poppins** as the primary font provides a modern, geometric, and friendly appearance, ideal for an educational and tutoring platform. It ensures readability in both large headings and longer text blocks, while maintaining visual consistency throughout the application.

**DM Sans**, used as the secondary font, complements Poppins in more technical or compact UI elements (badges and specific buttons). It offers excellent clarity for numbers and short labels without visually competing with the primary typeface.

### 2.3 Icons and Images

#### Icons
- **Style (outline, filled, rounded, etc.):** Mostly outline/line icons with a thin, clean stroke. They are placed inside rounded containers (cards/buttons) to match the soft, minimal UI language.
- **Icon source (custom / library):** A consistent SVG icon library across the app, complemented with custom brand elements (e.g., the Calico “C” logo mark).
- **Main usage:** Navigation (tab bar), entity labeling (course, session, user), and actions (open details, filter, log in/register), optimized for quick recognition on mobile screens.

#### Images
- **Image types (illustrations, photos, mockups):** Illustrations (Calico mascot set), brand assets (full logo and logo mark), and product screenshots/mockups.
- **Visual style:** Warm, friendly “calico” identity with an orange + neutral palette, light backgrounds, and simple compositions so visuals don’t compete with functional content.
- **Purpose (informative, decorative, emotional):** Emotional/branding (mascot + logo for memorability and trust) and informative (showing real in-product usage in key flows like landing/login).

#### Evidence (assets used in the UI)
**Logo variants (logo + logo mark)**  
<img width="902" height="655" alt="Screenshot 2026-02-27 at 11 53 23 PM" src="https://github.com/user-attachments/assets/4e21186b-01b4-4783-8d39-db5669b59ac1" />


**Mascot illustration set**  
<img width="954" height="428" alt="Screenshot 2026-02-27 at 11 53 45 PM" src="https://github.com/user-attachments/assets/65c0f214-e000-4766-b2de-9f30317d0a5e" />


**In-app usage example (login/landing)**  
<img width="339" height="712" alt="Screenshot 2026-02-27 at 11 54 07 PM" src="https://github.com/user-attachments/assets/ef7f9284-8c50-4d6f-b75a-2a107482444b" />


### 2.4 UI Prototype


#### Prototype Link

Link to navigate the mockup: https://www.figma.com/proto/3OUqJ6kqdpREnNbEri6Gef/Tutoring-Appointments---Calico?node-id=27-79&p=f&t=dpvpkp0ayTiZefbS-1&scaling=scale-down&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=7%3A5

Video:https://github.com/Team23-ISIS3510/.github/blob/main/Sprint%201/MS2/TeamPrototype.mp4

### 2.5 Navigational Patterns

#### Primary Navigation Pattern
* **Type**: Bottom Tab Bar.
* **Justification**: This provides a thumb-friendly interface where the four core pillars of the application are always within reach, facilitating rapid transitions between discovery and personal management.

#### Secondary Navigation Pattern(s)
* **Type**: Linear Stack Navigation and List-to-Detail Flow.
* **Usage**: The application utilizes a stack pattern for all multi-step processes, such as the student booking flow and the tutor availability setup, while using List-to-Detail patterns for session history and performance statistics.

#### Navigation Rationale
* **Resolving the Coordination Gap**: All critical inputs follow a Linear Stack to eliminate the confirmation void. For example, the student scheduling flow (Subject → Tutor → Time) and the tutor availability flow (Day → Hour → Recurrence) ensure that every transaction is fully defined before it is finalized, turning informal negotiation into a confirmed academic exchange.
* **Reducing Cognitive Load in High-Stress Scenarios**: Whether a student is in an academic crisis or a tutor is managing a busy schedule, the navigation minimizes complexity. The persistent Bottom Tab Bar offers a constant home base, while the step-by-step sequential flows prevent users from feeling overwhelmed by too many choices at once.
* **Professionalizing Data Management**: The platform replaces fragmented WhatsApp chats with structured List-to-Detail and Filtering patterns. This is evident in the tutor's Statistics menu, where they can filter earnings by subject or date, and in the student's History list, where tapping a previous session opens a dedicated space for ratings and comments.
* **Thumb-Driven Accessibility**: By keeping the primary navigation and action buttons (like "Schedule" or "Submit") at the bottom of the screen, the app follows ergonomic standards. This ensures that frequent tasks, such as checking a calendar or rating a session, require minimal physical effort.
* **Consistent User Orientation**: The dual-sided nature of the ecosystem is unified by a consistent navigation logic. Regardless of the specific flow—searching for a tutor or reviewing monthly session graphs—the user always has a clear path back to their dashboard, reinforcing the platform's reliability as a centralized academic hub.

### Smart Features and CAS Value

To strengthen the value proposition of the platform, the application incorporates both **smart features** and **Context-Aware Services (CAS)** that improve the efficiency of the tutoring experience for students and tutors.

#### Smart Features

The platform integrates smart functionalities that simplify decision-making and improve the tutoring process.

- **Tutor Filtering and Discovery**  
  The application allows students to search tutors by subject and availability, helping them quickly identify suitable tutors without manually coordinating through external communication channels.

- **Structured Scheduling System**  
  The platform provides a centralized calendar where students can select available tutoring slots and confirm sessions instantly. This structured scheduling replaces informal coordination and significantly reduces the time required to arrange tutoring sessions.

- **Performance Insights for Tutors**  
  Tutors can access statistics related to sessions completed, ratings received, and tutoring activity. These insights allow tutors to evaluate their performance and improve the quality of their tutoring services.

These smart features generate value by **reducing friction in the tutoring process**, improving tutor discovery, and enabling both students and tutors to make informed decisions.

---

### 2.6 Context-Aware Services (CAS)

Context-Aware Services enhance the user experience by adapting the application behavior according to the user's context.

#### Time Context Awareness

The application uses time-based context awareness to improve the reliability of tutoring sessions.

Before a scheduled tutoring session begins, the system automatically sends reminder notifications to both the student and the tutor. These reminders are triggered based on the scheduled session time stored in the platform.

By using temporal context, the system helps users remember upcoming sessions and prepare in advance, reducing the likelihood of missed tutoring meetings.

#### User Role Context

The interface dynamically adapts depending on whether the user is a **student** or a **tutor**.

Students are presented with features such as tutor discovery, session booking, and tutoring history, while tutors access tools for managing availability, viewing scheduled sessions, and reviewing tutoring activity.

This contextual adaptation ensures that users only see the functionalities relevant to their role, reducing interface complexity and improving usability.

#### Session State Awareness

The platform adapts available actions depending on the current state of each tutoring session.

For example:

- For **upcoming sessions**, users can view details such as tutor, subject, and scheduled time.
- For **completed sessions**, students can leave ratings and reviews through the history section.

By adapting the interface according to the session state, the system ensures that users are presented with the most relevant actions at the appropriate moment.

Together, smart features and CAS transform the platform from a simple scheduling tool into a more **organized and reliable academic support system**, improving coordination, usability, and the overall tutoring experience.


