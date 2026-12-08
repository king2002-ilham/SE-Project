# CampusCare — University Complaint Management System

A responsive frontend prototype prepared as a Software Engineering Lab project. The project uses HTML5, CSS3, and vanilla JavaScript, with browser Local Storage for demonstration records.

## Included features
- Student complaint submission and client-side validation
- Dashboard statistics and recent complaints
- Complaint search and status/category filters
- Complaint details and activity timeline
- Demonstration administrator role to assign departments and update status
- Feedback for resolved complaints
- Responsive layout for desktop and mobile
- **Light/dark mode toggle** in the top bar; preference persists after refresh
- Local Storage persistence for sample data and theme preference
- Academic project report in `PROJECT_REPORT.md`

## Important scope note
This package is **frontend only**. It does not include a Python/Flask backend or a real database. The administrator/student role switch is for demonstrating screens and workflows, not secure authentication. Local Storage is not a secure database. Use only fake/demo information.

## Run locally
1. Extract the ZIP file.
2. Open the `university_complaint_system_frontend` folder in VS Code.
3. Right-click `index.html` and select **Open with Live Server** (install the Live Server extension if needed). Alternatively, open `index.html` directly in a browser.
4. No build step, package installation, Python, or Flask is required for this frontend version.

## Demo walkthrough
1. In Student view, click **New complaint** and submit a test complaint.
2. Use the profile menu (⋯) in the left sidebar to switch to **Administrator**.
3. Open the complaint, assign a department, and update its status.
4. Switch back to Student and open the complaint to review its progress.
5. Toggle the moon/sun button in the top bar to switch between light and dark mode. Refresh the page to verify the theme is remembered.
6. For a resolved complaint, switch to Student and submit feedback.

## Reset demo data
Open browser Developer Tools → Console and run:
```js
localStorage.removeItem("campuscare_frontend_demo_v1");
location.reload();
```
To reset the demo role and theme too:
```js
localStorage.removeItem("campuscare_role");
localStorage.removeItem("campuscare_frontend_demo_v1");
localStorage.removeItem("campuscare_theme");
location.reload();
```

## Recommended next phase
For a full-stack version, connect the interface to a backend API, use SQLite/PostgreSQL, implement secure login and password hashing, validate all input on the server, and enforce authorization for each protected operation.
