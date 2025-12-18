# 📄 MVP Specification Document  
## Project: UniConnect – Westminster Opportunities & Events Platform

---

## 1. Purpose of the System

UniConnect is a **university-only professional platform** designed to centralise:

- scolarships 
- internships and placements  
- graduate schemes and roles 
- internal university roles  
- employability events and skills  

The goal is to **reduce missed opportunities** by giving students one clear platform where:

- university staff post opportunities and events  
- students apply for opportunities or register for events  
- progress is tracked transparently  

This MVP focuses on **backend correctness, clean architecture, and real-world workflows**, with a **simple and clean UI**.

---

## 2. Target Users & Roles

### 2.1 User Types

#### Student
Students can:
- Browse opportunities and events  
- Apply for opportunities  
- Register for events  
- Track application and event status  
- Manage their own profile  

#### Staff (Career Service / University Staff)
Staff can:
- Create and manage opportunities  
- Create and manage events  
- View applicants and attendees  
- Update application statuses  

---

## 3. Authentication & Access Control

### 3.1 Authentication
- Users must register and log in  
- Passwords are stored securely using hashing  
- Logged-in users use session-based authentication  

### 3.2 Authorisation
- Students **cannot** create or edit opportunities or events  
- Staff **cannot** apply for opportunities or register for events  
- Users can only access their own data  
- All protected routes require authentication  

---

## 4. Student Profile Module

### 4.1 Profile Data
Each student profile contains:
- Full name  
- Course  
- Year of study  
- Skills (text field)  
- Short bio  
- Optional CV upload (PDF only)  

### 4.2 Profile Rules
- Students can edit only their own profile  
- Staff can view student profiles but cannot edit them  

---

## 5. Opportunities Module (Core MVP)

### 5.1 Opportunity Creation (Staff)
Staff can create opportunities with the following fields:
- Title  
- Company / Department  
- Type (Internship / Graduate / Internal)  
- Location  
- Application deadline  
- Description  
- Requirements  
- Created date  
- Status (Open / Closed)  

### 5.2 Opportunity Browsing (Students)
Students can:
- View all open opportunities  
- Search by title or company  
- Filter by type and location  
- Sort by deadline or newest  
- Navigate results using pagination  

### 5.3 Applying for Opportunities
Students can:
- Apply once per opportunity  
- Add a short cover note  
- Upload a CV or use the CV from their profile  

**Rules:**
- Duplicate applications are not allowed  
- Applications cannot be submitted after the deadline  
- Each application has a status  

### 5.4 Application Status Workflow
Application statuses:
1. Submitted  
2. Reviewed  
3. Shortlisted  
4. Accepted  
5. Rejected  

Only staff can update application statuses.  
All status changes are timestamped.

### 5.5 Application Views
- Students can view a **My Applications** page  
- Staff can view an **Applicants List** per opportunity  

---

## 6. Events Module (Core MVP)

### 6.1 Event Creation (Staff)
Staff can create events with:
- Title  
- Description  
- Mode (Online / In-person)  
- Location or meeting link  
- Date and time  
- Capacity  
- Created date  

### 6.2 Event Browsing (Students)
Students can:
- View all upcoming events  
- Filter by online or in-person  
- Sort by date  
- Navigate results using pagination  

### 6.3 Event Registration
Students can:
- Register for an event  
- Unregister before the event date  

**Rules:**
- Duplicate registrations are not allowed  
- Event capacity cannot be exceeded  
- If capacity is full, registration is blocked  

### 6.4 Event Views
- Students have a **My Events** page  
- Staff can view an **Attendees List** per event  

---

## 7. Dashboards

### 7.1 Student Dashboard
Displays:
- Number of applications by status  
- Upcoming application deadlines  
- Upcoming registered events  

### 7.2 Staff Dashboard
Displays:
- Number of active opportunities  
- Number of active events  
- Top opportunities by application count  
- Top events by registration count  

(All dashboard data is retrieved using SQL aggregation queries.)

---

## 8. Database Requirements (High-Level)

### 8.1 Core Tables
- Users  
- StudentProfiles  
- Opportunities  
- Applications  
- Events  
- EventRegistrations  

### 8.2 Key Constraints
- One application per student per opportunity  
- One registration per student per event  
- Foreign keys enforced  
- Required fields use NOT NULL  
- Deadlines and capacity enforced in business logic  

---

## 9. Non-Functional Requirements

### 9.1 Security
- Password hashing  
- CSRF protection for forms  
- File upload restricted to PDF files  
- Access control checks on all protected routes  

### 9.2 Logging
Log important actions:
- User login and logout  
- Opportunity creation  
- Application submission  
- Application status updates  
- Event registration  

### 9.3 Error Handling
- Custom error pages (404, 403, 500)  
- Clear and user-friendly error messages  

---

## 10. User Interface Scope

The UI is intentionally **simple and clean**.

### Design Principles
- Readable layout  
- Consistent spacing  
- No animations  
- Minimal JavaScript  

### Pages Included
- Login / Register  
- Student dashboard  
- Staff dashboard  
- Opportunities list and detail  
- Apply form  
- My applications  
- Events list and detail  
- My events  
- Profile view and edit  
- Staff management pages  

---

## 11. Out of Scope (Not Included in MVP)

The following features are **not part of the MVP**:
- Social feed (posts, likes, comments)  
- Learning Management System (LMS)  
- Appointment booking with career services  
- AI-powered features  
- Mobile application  
- Email notifications  

---

## 12. Success Criteria

The MVP is considered complete when:
- Students can apply for and track opportunities  
- Students can register for and track events  
- Staff can manage opportunities and events  
- All access rules and constraints are enforced  
- Database design is clean and documented  
- The system can be demonstrated end-to-end  

---

## 13. Notes

This MVP is designed to:
- Be achievable by a single developer  
- Demonstrate backend engineering skills  
- Reflect real-world university workflows  
- Be suitable for internship and graduate scheme applications  
