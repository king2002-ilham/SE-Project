# CampusCare: University Complaint Management System

**Software Engineering Lab Project**  
**Project type:** Frontend prototype  
**Technology:** HTML5, CSS3, Vanilla JavaScript, Browser Local Storage  
**Prepared by:** [Student Name]  
**Student ID:** [Student ID]  
**Department:** [Department Name]  
**University:** [University Name]  
**Course Instructor:** [Instructor Name]  
**Submission Date:** [Submission Date]

> Replace the bracketed fields with your own academic details before submission. This report describes the supplied frontend prototype accurately; it does not claim a server or database has been implemented.

## 1. Abstract

CampusCare is a web-based university complaint management system prototype intended to make it easier for students to report campus issues and follow their progress. Complaints can be categorized, assigned a priority and location, and reviewed through a dashboard. A demonstration administrator can assign a department, change complaint status, and add an update note. Students can view complaint progress and submit feedback for resolved issues. The interface supports responsive layouts and a persistent light/dark theme. The current implementation is a frontend prototype that stores demonstration records in the browser's Local Storage.

## 2. Problem Statement

Students may report campus problems through informal messages, verbal conversations, or separate channels. These approaches can make it difficult to track a report, identify the responsible department, and understand whether an issue has been resolved. A centralized complaint portal can provide a clearer and more consistent reporting workflow.

## 3. Objectives

- Provide a simple interface for submitting university complaints.
- Organize reports by category, priority, location, and status.
- Let students review the progress of their submitted complaints.
- Demonstrate an administrator workflow for assigning departments and updating statuses.
- Provide search and filters for locating reports.
- Offer light and dark appearance modes and remember the selected theme.
- Create a prototype that can later be connected to a secure backend and database.

## 4. Project Scope

### Included in this prototype

- Dashboard with complaint statistics and recent reports.
- Complaint submission form with browser-side validation.
- Complaint list, search, and status/category filters.
- Complaint detail view and activity timeline.
- Demonstration student and administrator views.
- Department assignment, status updates, and optional administrator notes.
- Feedback for resolved complaints.
- Responsive layout and persistent light/dark theme.
- Local Storage persistence for the current browser profile.

### Not included yet

- Real user registration, login, password management, or verified identity.
- Server-side authorization or secure administrator permissions.
- Central database, multi-user synchronization, or cloud deployment.
- Email/SMS notifications, file uploads, and audit logs managed by a server.

## 5. Intended Users

**Student:** Submit complaints, review their own complaints, track status, and leave feedback after resolution.  
**Administrator (demonstration role):** View the demo complaint list, assign a department, update status, and add a note.

The role switch is only a UI demonstration. It is not a security boundary and must not be used for real confidential complaints.

## 6. Functional Requirements

1. The system shall display complaint statistics on the dashboard.
2. The system shall validate required complaint fields in the browser.
3. The system shall generate a complaint reference number for new reports.
4. The system shall display complaint details and a history timeline.
5. The system shall filter complaints by status and category.
6. The system shall search complaint records by relevant text.
7. The demonstration administrator shall be able to change a complaint's status and department.
8. A student shall be able to provide a rating and optional comment for a resolved complaint.
9. The system shall save demonstration data in browser Local Storage.
10. The user shall be able to switch between light and dark mode, and the selected theme shall persist after refresh.

## 7. Non-Functional Requirements

- **Usability:** Clear navigation, readable labels, and straightforward forms.
- **Responsiveness:** The layout adapts to desktop, tablet, and mobile widths.
- **Maintainability:** HTML, CSS, and JavaScript are separated into files.
- **Performance:** No build process or server is required for the prototype.
- **Accessibility basics:** Semantic form labels, accessible button names, and visible focus styling are provided where applicable.
- **Security limitation:** Local Storage is not a secure database; this prototype must use fake/demo data only.

## 8. Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Page structure, forms, tables, and dialogs |
| CSS3 | Layout, responsive styling, visual design, and themes |
| Vanilla JavaScript | Navigation, form handling, filters, role demo, and rendering |
| Browser Local Storage | Saving demo complaints, role selection, and theme preference |
| VS Code + Live Server (optional) | Local development and preview |

## 9. System Workflow

1. A student opens the dashboard.
2. The student submits a complaint with a title, category, location, description, and priority.
3. The prototype creates a reference ID and saves the record in Local Storage.
4. The demonstration administrator opens the complaint, assigns a department, and updates its status.
5. The student can review the updated status and activity timeline in the same browser profile.
6. When a complaint is resolved, the student can submit a feedback rating and optional comment.

## 10. Main Interface Modules

- **Dashboard:** Summary cards and recent complaints.
- **Complaint Management:** Search, category/status filters, and complaint list.
- **Complaint Submission:** Validated form for new reports.
- **Complaint Details:** Report information and activity timeline.
- **Administrator Demo:** Department assignment and status update controls.
- **Feedback:** Rating and comment for resolved complaints.
- **Appearance Settings:** Light/dark mode toggle with saved preference.

## 11. Testing Plan

| Test ID | Test case | Expected result |
|---|---|---|
| TC-01 | Open the project in a browser | Dashboard loads without a build step |
| TC-02 | Submit a valid complaint | A new complaint reference is created and shown in the list |
| TC-03 | Submit with required fields missing | Browser validation prevents submission |
| TC-04 | Search for a complaint title | Matching records are shown |
| TC-05 | Filter by status/category | Only matching records are displayed |
| TC-06 | Change status as administrator demo | New status and timeline entry are saved locally |
| TC-07 | Refresh the page | Demo records remain in the same browser profile |
| TC-08 | Toggle dark mode and refresh | Dark mode remains selected after refresh |
| TC-09 | Use a narrow/mobile viewport | Navigation and content adapt to the smaller screen |
| TC-10 | Submit feedback for a resolved complaint | Feedback is saved and displayed in the detail view |

## 12. Known Limitations

This is a client-side educational prototype. Data is stored only in the current browser profile and is not shared between devices or users. Users can inspect or alter Local Storage. The administrator role is not protected by real authentication. A production version needs a backend API, a relational database, server-side validation, secure authentication, role-based authorization, logging, backups, and privacy controls.

## 13. Future Enhancements

- Add a Flask or Node.js backend and a relational database such as SQLite or PostgreSQL.
- Implement secure registration and login with password hashing.
- Enforce student/admin permissions on the server.
- Add complaint attachments and evidence upload with file validation.
- Add email notifications and status-change alerts.
- Provide department-level analytics and exportable reports.
- Add pagination, audit history, and administrator activity logs.
- Deploy the application with HTTPS and a documented backup policy.

## 14. Conclusion

CampusCare demonstrates the main user-facing workflow of a university complaint management system: reporting an issue, organizing it, updating its progress, and collecting feedback. Its modular frontend and theme support make it suitable as a starting point for a Software Engineering Lab project. The next development phase should replace browser-only storage and demonstration roles with a secure backend and database before real university use.
