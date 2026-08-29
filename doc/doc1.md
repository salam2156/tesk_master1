# 🎯 TASKMASTER

## Secure Full-Stack Task Management Platform

---

# 1. Project Overview

TaskMaster is a modern, secure, responsive, and scalable Full-Stack Task Management Web Application designed to help users organize, manage, track, and analyze their daily tasks through a clean and interactive dashboard.

The project is designed as a complete real-world web application rather than a simple task management demo.

TaskMaster demonstrates the complete software development lifecycle:

- UI/UX Design.
- Frontend Development.
- Backend Development.
- REST API Development.
- Relational Database Design.
- SQL Development.
- Authentication.
- Authorization.
- Role-Based Access Control.
- CRUD Operations.
- Input Validation.
- Security Hardening.
- Ownership Protection.
- Audit Logging.
- Notifications.
- Dashboard Analytics.
- Automated Testing.
- Git & GitHub.
- Production Configuration.
- Cloud Database.
- Deployment.
- CI/CD.

The application will be developed step-by-step, with the frontend, backend, database, security, testing, and deployment layers implemented and verified separately before moving to the next stage.

The final objective is to create a professional portfolio-quality application suitable for:

- Internship submission.
- GitHub portfolio.
- Software engineering portfolio.
- Full-Stack development demonstration.
- Backend development demonstration.
- Database and SQL demonstration.
- Web security demonstration.

---

# 2. Project Goals

The main goals of TaskMaster are:

- Build a complete Full-Stack web application.
- Create a professional and distinctive user interface.
- Build a responsive frontend.
- Build a RESTful backend API.
- Use Node.js and Express.js.
- Use MySQL as the relational database.
- Practice real SQL operations.
- Implement secure authentication.
- Implement authorization.
- Implement Role-Based Access Control.
- Protect resources using ownership checks.
- Implement complete CRUD functionality.
- Build dashboard analytics.
- Implement notifications.
- Implement audit logging.
- Apply modern web security practices.
- Create automated tests.
- Use Git and GitHub professionally.
- Deploy the application online.
- Configure a production database.
- Prepare the project for CodeAlpha submission.

---

# 3. Technology Stack

## Frontend

- HTML5
- CSS3
- JavaScript
- Tailwind CSS
- FontAwesome
- Fetch API
- Chart.js

---

## Backend

- Node.js
- Express.js

---

## Database

- MySQL
- SQL

---

## Security

- bcrypt
- Helmet.js
- express-rate-limit
- Input validation
- Input sanitization
- Authentication middleware
- Authorization middleware
- Ownership checks
- Secure environment variables
- Secure session/token handling

---

## Testing

- Jest
- Supertest

---

## Development

- Visual Studio Code
- Git
- GitHub

---

## Design

- Google Stitch
- Responsive UI design
- Modern dashboard architecture
- Interactive cards
- Hover effects
- Micro-interactions
- Light/Dark mode

---

## Deployment

- Render
- Cloud MySQL Database
- GitHub
- Environment Variables
- CI/CD

---

# 4. Application Architecture

TaskMaster follows a layered Full-Stack architecture.

```text
                    TASKMASTER
                         │
              ┌──────────┴──────────┐
              │                     │
              ▼                     ▼
          FRONTEND               BACKEND
              │                     │
       HTML/CSS/JS             Node.js
              │                     │
        Tailwind CSS             Express
              │                     │
              ▼                     ▼
         Fetch API             REST API
              │                     │
              └──────────┬──────────┘
                         │
                         ▼
                  Authentication
                         │
                         ▼
                   Authorization
                         │
                         ▼
                     Validation
                         │
                         ▼
                    Business Logic
                         │
                         ▼
                      SQL Layer
                         │
                         ▼
                     MySQL DB
                         │
              ┌──────────┴──────────┐
              ▼                     ▼
         Audit Logs            Notifications

```

---

# 5. Development Strategy

The application will be developed in separate stages.

```text
STEP 1
Project Planning
      ↓
STEP 2
UI/UX Design
      ↓
STEP 3
Frontend
      ↓
STEP 4
Database
      ↓
STEP 5
Backend
      ↓
STEP 6
Authentication
      ↓
STEP 7
Authorization
      ↓
STEP 8
Task CRUD
      ↓
STEP 9
Dashboard
      ↓
STEP 10
Notifications
      ↓
STEP 11
Audit Logging
      ↓
STEP 12
Security Hardening
      ↓
STEP 13
Testing
      ↓
STEP 14
GitHub
      ↓
STEP 15
Deployment
      ↓
STEP 16
Production Verification

```

Each stage should be completed and tested before moving to the next stage.

---

# 6. UI/UX DESIGN

TaskMaster should have a distinctive but practical modern dashboard.

The design should not look like a generic basic CRUD application.

The interface should feel like a professional productivity platform.

---

# 6.1 Design Principles

The interface should prioritize:

- Simplicity.
- Clarity.
- Accessibility.
- Consistency.
- Fast navigation.
- Visual hierarchy.
- Responsive behavior.
- Minimal unnecessary elements.
- Clear feedback.
- Smooth interactions.

The design should be visually attractive without sacrificing usability.

---

# 6.2 Design Direction

The visual direction should combine:

- Modern SaaS dashboard.
- Productivity application.
- Minimal UI.
- Soft rounded cards.
- Clean typography.
- Subtle shadows.
- Professional spacing.
- Interactive components.
- Smooth hover effects.
- Modern charts.
- Clear status indicators.

The interface should feel polished but not overloaded.

---

# 6.3 Color System

Primary:

```text
#2563EB

```

Background:

```text
#F8FAFC

```

Cards:

```text
#FFFFFF

```

Completed:

```text
#10B981

```

In Progress:

```text
#F59E0B

```

Urgent:

```text
#EF4444

```

The exact visual implementation can be refined through Google Stitch while maintaining strong contrast and accessibility.

---

# 6.4 Cards

Cards should be used for:

- Statistics.
- Tasks.
- Categories.
- Notifications.
- Analytics.
- User information.

Cards should have:

- Rounded corners.
- Soft shadows.
- Consistent padding.
- Clear hierarchy.
- Subtle borders.

---

# 6.5 Card Hover Effects

Interactive cards should have subtle hover effects.

Example:

```text
Normal
   ↓
Card
   ↓
Hover
   ↓
Slight elevation
   +
Soft shadow
   +
Small transform

```

The effect should be subtle and professional.

Example:

```css
transform: translateY(-3px);

```

The application should avoid excessive animations.

---

# 6.6 Button Hover Effects

Buttons should provide clear visual feedback.

Examples:

- Slight brightness change.
- Shadow increase.
- Small elevation.
- Smooth transition.

Buttons should never move dramatically or create distracting animations.

---

# 6.7 Task Cards

Each task should visually display:

```text
┌─────────────────────────────────────┐
│ Study Statistics              HIGH  │
│                                     │
│ Review chapter 4 and solve...       │
│                                     │
│ 📅 Aug 30     📁 Study              │
│                                     │
│ [ In Progress ]     ⋯               │
└─────────────────────────────────────┘

```

Task cards should clearly communicate:

- Title.
- Description.
- Priority.
- Status.
- Due date.
- Category.
- Actions.

---

# 6.8 Status Design

Statuses:

```text
Pending
In Progress
Completed

```

Each status should have a recognizable badge.

Example:

```text
● Pending
● In Progress
● Completed

```

The status should not rely only on color.

---

# 6.9 Priority Design

Priorities:

```text
Low
Medium
High
Urgent

```

Urgent tasks should be visually noticeable without overwhelming the interface.

---

# 6.10 Dashboard Layout

The dashboard should follow a clear hierarchy.

```text
┌──────────────────────────────────────────────────────┐
│ Sidebar │ Header                                     │
│         ├─────────────────────────────────────────────┤
│         │ Welcome back, User                         │
│         │                                             │
│         │ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐      │
│         │ │Total │ │Done  │ │Pending│ │Overdue│     │
│         │ └──────┘ └──────┘ └──────┘ └──────┘      │
│         │                                             │
│         │ ┌──────────────────┐ ┌─────────────────┐  │
│         │ │ Tasks            │ │ Productivity    │  │
│         │ │                  │ │                 │  │
│         │ │ Task Cards       │ │ Charts          │  │
│         │ │                  │ │                 │  │
│         │ └──────────────────┘ └─────────────────┘  │
│         │                                             │
└──────────────────────────────────────────────────────┘

```

---

# 6.11 Responsive Design

The application must work correctly on:

- Desktop.
- Laptop.
- Tablet.
- Mobile.

Desktop:

```text
Sidebar + Dashboard

```

Tablet:

```text
Collapsed Sidebar
+
Responsive Content

```

Mobile:

```text
Top Navigation
+
Scrollable Dashboard

```

The mobile interface must remain fully usable.

---

# 6.12 Dark Mode

The application supports:

- Light Mode.
- Dark Mode.

The selected theme should be stored in localStorage.

The application should apply the theme early during page loading to minimize theme flashing.

---

# 7. FRONTEND

The frontend is responsible for the user interface and client-side interaction.

Frontend responsibilities include:

- Rendering pages.
- Handling forms.
- Client-side validation.
- Sending API requests.
- Receiving JSON responses.
- Updating the interface.
- Managing task filters.
- Managing search.
- Managing dark mode.
- Displaying notifications.
- Displaying analytics.
- Handling loading states.
- Handling empty states.
- Handling errors.
- Showing toast notifications.

---

# 7.1 Frontend Pages

The application contains:

```text
index.html
login.html
register.html
dashboard.html
profile.html
admin.html
404.html

```

---

# 7.2 Home Page

File:

```text
views/index.html

```

Contains:

- TaskMaster branding.
- Navigation.
- Project introduction.
- Main features.
- Productivity benefits.
- Login button.
- Register button.
- Call-to-action.
- Footer.

The landing page should introduce the application clearly before authentication.

---

# 7.3 Login Page

File:

```text
views/login.html

```

Fields:

- Email.
- Password.

Functions:

- Validate input.
- Submit login request.
- Display loading state.
- Display authentication errors.
- Redirect authenticated users.
- Handle rate limiting.

---

# 7.4 Register Page

File:

```text
views/register.html

```

Fields:

- Name.
- Email.
- Password.

Functions:

- Validate name.
- Validate email.
- Validate password.
- Check password strength.
- Submit registration.
- Display errors.
- Redirect to login after successful registration.

---

# 7.5 Dashboard Page

File:

```text
views/dashboard.html

```

Contains:

## Sidebar

- Dashboard.
- My Tasks.
- Categories.
- Notifications.
- Profile.
- Logout.

## Header

- Welcome message.
- User avatar.
- Notification icon.
- Theme toggle.

## Statistics

- Total tasks.
- Completed.
- Pending.
- In Progress.
- Overdue.
- Completion percentage.

## Tasks

- Search.
- Filter.
- Sort.
- Add Task.
- Edit.
- Delete.
- Status.
- Priority.

## Analytics

- Weekly productivity.
- Task distribution.
- Completion trends.
- Category distribution.

---

# 7.6 Profile Page

File:

```text
views/profile.html

```

Users can:

- View profile.
- Update name.
- Update email.
- Update avatar.
- Change password.

Password changes require the current password.

---

# 7.7 Admin Page

File:

```text
views/admin.html

```

Only administrators can access this page.

Contains:

- User statistics.
- User management.
- System statistics.
- Activity monitoring.
- Audit logs.
- Administrative controls.

---

# 7.8 404 Page

File:

```text
views/404.html

```

Provides a custom page for unknown routes.

The page should provide:

- Clear message.
- Navigation back to dashboard/home.
- Consistent TaskMaster branding.

---

# 8. FRONTEND JAVASCRIPT ARCHITECTURE

Frontend JavaScript should be divided into logical modules.

```text
public/js/

main.js
api.js
auth.js
dashboard.js
admin.js
notifications.js
profile.js

```

---

# 8.1 api.js

Responsible for communication with the backend.

Example:

```text
Frontend
   ↓
api.js
   ↓
Fetch API
   ↓
Express REST API

```

The API module should centralize:

- GET requests.
- POST requests.
- PUT requests.
- DELETE requests.
- Authentication handling.
- Error handling.

---

# 8.2 auth.js

Responsible for:

- Login.
- Registration.
- Logout.
- Authentication state.
- Redirecting users.
- Handling authentication errors.

---

# 8.3 dashboard.js

Responsible for:

- Loading tasks.
- Rendering tasks.
- Creating tasks.
- Editing tasks.
- Deleting tasks.
- Filtering.
- Searching.
- Sorting.
- Dashboard statistics.
- Charts.

---

# 8.4 notifications.js

Responsible for:

- Loading notifications.
- Displaying unread count.
- Marking notifications as read.
- Updating notification UI.

---

# 9. BACKEND

The backend will use:

```text
Node.js
+
Express.js

```

The backend is responsible for:

- HTTP requests.
- Authentication.
- Authorization.
- Role verification.
- API routes.
- Input validation.
- Security middleware.
- Rate limiting.
- Database communication.
- CRUD operations.
- Audit logging.
- Notifications.
- Error handling.
- JSON responses.

---

# 9.1 Backend Architecture

```text
Client
  ↓
Express Server
  ↓
Security Middleware
  ↓
Authentication Middleware
  ↓
Authorization Middleware
  ↓
Routes
  ↓
Validation
  ↓
Business Logic
  ↓
SQL Queries
  ↓
MySQL
  ↓
JSON Response
  ↓
Client

```

---

# 9.2 Backend Folder Structure

```text
taskmaster/

├── server.js
│
├── config/
│   └── db.js
│
├── routes/
│   ├── authRoutes.js
│   ├── taskRoutes.js
│   ├── categoryRoutes.js
│   ├── userRoutes.js
│   ├── notificationRoutes.js
│   ├── auditRoutes.js
│   └── adminRoutes.js
│
├── middleware/
│   ├── authMiddleware.js
│   ├── adminMiddleware.js
│   ├── validationMiddleware.js
│   └── rateLimitMiddleware.js
│
├── utils/
│   ├── auditLogger.js
│   └── notificationService.js
│
└── tests/

```

---

# 10. REST API

The backend exposes RESTful API endpoints.

---

# 10.1 Authentication API

## Register

```text
POST /api/auth/register

```

Creates a new account.

---

## Login

```text
POST /api/auth/login

```

Authenticates a user.

---

## Logout

```text
POST /api/auth/logout

```

Ends the authenticated session.

---

# 10.2 Task API

## Get Tasks

```text
GET /api/tasks

```

Returns the authenticated user's tasks.

---

## Get Single Task

```text
GET /api/tasks/:id

```

Returns one task after ownership verification.

---

## Create Task

```text
POST /api/tasks

```

Creates a task.

---

## Update Task

```text
PUT /api/tasks/:id

```

Updates an existing task.

---

## Delete Task

```text
DELETE /api/tasks/:id

```

Deletes an existing task.

---

# 10.3 Category API

## Get Categories

```text
GET /api/categories

```

---

## Create Category

```text
POST /api/categories

```

---

## Update Category

```text
PUT /api/categories/:id

```

---

## Delete Category

```text
DELETE /api/categories/:id

```

All category operations must enforce ownership.

---

# 10.4 Profile API

## Get Profile

```text
GET /api/profile

```

---

## Update Profile

```text
PUT /api/profile

```

---

## Change Password

```text
PUT /api/profile/password

```

The current password must be verified before changing the password.

---

# 10.5 Dashboard API

```text
GET /api/dashboard/stats

```

Returns:

- Total tasks.
- Completed tasks.
- Pending tasks.
- In-progress tasks.
- Overdue tasks.
- Completion rate.

---

# 10.6 Notification API

## Get Notifications

```text
GET /api/notifications

```

---

## Mark as Read

```text
PUT /api/notifications/:id

```

---

# 10.7 Audit API

```text
GET /api/audit-logs

```

System-wide audit logs are restricted to administrators.

---

# 10.8 Admin API

## Get Users

```text
GET /api/admin/users

```

---

## System Statistics

```text
GET /api/admin/stats

```

---

# 11. AUTHENTICATION

Authentication protects private user resources.

Users must authenticate before accessing protected functionality.

Authentication includes:

- Registration.
- Login.
- Logout.
- Password hashing.
- Authentication middleware.
- Protected routes.
- Session/token management.
- Authentication error handling.

---

# 11.1 Password Security

Passwords must never be stored as plain text.

The backend should hash passwords using a secure password hashing algorithm such as bcrypt.

```text
User Password
      ↓
bcrypt
      ↓
Password Hash
      ↓
MySQL

```

---

# 11.2 Login Flow

```text
User
 ↓
Login Form
 ↓
POST /api/auth/login
 ↓
Validate Input
 ↓
Find User
 ↓
Compare Password
 ↓
Create Authentication State
 ↓
Create Audit Log
 ↓
Return JSON
 ↓
Frontend Redirect
 ↓
Dashboard

```

---

# 11.3 Authentication Errors

The system should avoid exposing sensitive information.

For invalid login credentials, the response should not reveal whether the email exists.

---

# 12. AUTHORIZATION

Authentication answers:

```text
Who are you?

```

Authorization answers:

```text
What are you allowed to do?

```

TaskMaster implements authorization through:

- Ownership checks.
- Role-Based Access Control.
- Protected routes.
- Backend permission checks.

---

# 12.1 User Role

Regular users can:

- Manage their profile.
- Create tasks.
- View their tasks.
- Update their tasks.
- Delete their tasks.
- Manage categories.
- View notifications.
- View their own activity.

---

# 12.2 Admin Role

Administrators can:

- Manage users.
- View system statistics.
- Access audit logs.
- Monitor system activity.
- Review suspicious activity.

---

# 12.3 Ownership Protection

Example:

```text
User A
 ↓
GET /api/tasks/15
 ↓
Task 15
 ↓
Check task.user_id
 ↓
Compare with authenticated user
 ↓
If match → Allow
If not → 403 Forbidden

```

This protection must be implemented on the backend.

Frontend restrictions alone are not considered security.

---

# 13. DATABASE

TaskMaster uses MySQL as the relational database.

Main tables:

```text
users
tasks
categories
notifications
audit_logs

```

The database uses:

- Primary keys.
- Foreign keys.
- Constraints.
- Relationships.
- Cascading behavior.
- Indexes where appropriate.
- SQL queries.

---

# 13.1 Users Table

```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    avatar VARCHAR(255),
    role ENUM('user', 'admin') DEFAULT 'user',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

```

---

# 13.2 Categories Table

```sql
CREATE TABLE categories (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    user_id INT NOT NULL,

    FOREIGN KEY (user_id)
    REFERENCES users(id)
    ON DELETE CASCADE
);

```

---

# 13.3 Tasks Table

```sql
CREATE TABLE tasks (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    category_id INT,
    title VARCHAR(200) NOT NULL,
    description TEXT,

    status ENUM(
        'pending',
        'in_progress',
        'completed'
    ) DEFAULT 'pending',

    priority ENUM(
        'low',
        'medium',
        'high',
        'urgent'
    ) DEFAULT 'medium',

    due_date DATE,

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
        ON UPDATE CURRENT_TIMESTAMP,

    FOREIGN KEY (user_id)
    REFERENCES users(id)
    ON DELETE CASCADE,

    FOREIGN KEY (category_id)
    REFERENCES categories(id)
    ON DELETE SET NULL
);

```

---

# 13.4 Notifications Table

```sql
CREATE TABLE notifications (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    title VARCHAR(200) NOT NULL,
    message TEXT NOT NULL,
    is_read BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    FOREIGN KEY (user_id)
    REFERENCES users(id)
    ON DELETE CASCADE
);

```

---

# 13.5 Audit Logs Table

```sql
CREATE TABLE audit_logs (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT,
    action VARCHAR(100) NOT NULL,
    resource VARCHAR(100),
    resource_id INT,
    ip_address VARCHAR(45),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    FOREIGN KEY (user_id)
    REFERENCES users(id)
    ON DELETE SET NULL
);

```

---

# 14. DATABASE RELATIONSHIPS

```text
                    USERS
                      │
        ┌─────────────┼─────────────┐
        │             │             │
        ▼             ▼             ▼
      TASKS       CATEGORIES   NOTIFICATIONS
        │
        │
        ▼
   AUDIT LOGS

```

Relationships:

- One user → many tasks.
- One user → many categories.
- One user → many notifications.
- One user → many audit logs.
- One category → many tasks.
- Each task belongs to one user.
- Each task can optionally belong to one category.

---

# 15. SQL OPERATIONS

The project demonstrates practical SQL.

---

## SELECT

```sql
SELECT *
FROM tasks
WHERE user_id = ?;

```

---

## INSERT

```sql
INSERT INTO tasks
(user_id, title, description, status, priority)
VALUES (?, ?, ?, ?, ?);

```

---

## UPDATE

```sql
UPDATE tasks
SET title = ?,
    status = ?,
    priority = ?
WHERE id = ?
AND user_id = ?;

```

---

## DELETE

```sql
DELETE FROM tasks
WHERE id = ?
AND user_id = ?;

```

---

## JOIN

```sql
SELECT tasks.*,
       categories.name AS category_name
FROM tasks
LEFT JOIN categories
ON tasks.category_id = categories.id
WHERE tasks.user_id = ?;

```

---

## GROUP BY

```sql
SELECT status,
       COUNT(*) AS total
FROM tasks
WHERE user_id = ?
GROUP BY status;

```

---

# 16. TASK MANAGEMENT

Users can create and manage tasks.

Each task contains:

- Title.
- Description.
- Status.
- Priority.
- Due date.
- Category.
- Created date.
- Updated date.

---

# 16.1 Task Status

```text
Pending
In Progress
Completed

```

---

# 16.2 Task Priority

```text
Low
Medium
High
Urgent

```

---

# 16.3 Search

Users can search tasks by:

- Title.
- Relevant task information.

---

# 16.4 Filtering

Users can filter by:

- Status.
- Priority.
- Category.
- Overdue state.

---

# 16.5 Sorting

Users can sort by:

- Due date.
- Priority.
- Creation date.
- Status.

---

# 17. DASHBOARD ANALYTICS

The dashboard should provide a quick overview of productivity.

Statistics include:

- Total Tasks.
- Completed Tasks.
- Pending Tasks.
- In Progress Tasks.
- Overdue Tasks.
- Completion Rate.

Example:

```text
Total Tasks       24
Completed         15
In Progress        6
Pending            3
Overdue            3
Progress          62%

```

---

# 17.1 Productivity Charts

Charts may display:

- Weekly productivity.
- Task status distribution.
- Priority distribution.
- Category distribution.
- Completion trends.

Example:

```text
Weekly Productivity

Monday       ████████
Tuesday      ███████████
Wednesday    ██████
Thursday     █████████
Friday       ████████████

```

---

# 18. NOTIFICATIONS

TaskMaster can generate notifications for:

- Upcoming deadlines.
- Overdue tasks.
- Urgent tasks.
- Important task updates.
- Account activity.

Users can:

- View notifications.
- See unread count.
- Mark notifications as read.

---

# 19. AUDIT LOGGING

The audit logging system records important actions.

Possible actions:

```text
REGISTER
LOGIN
LOGOUT
FAILED_LOGIN
CREATE_TASK
UPDATE_TASK
DELETE_TASK
CREATE_CATEGORY
UPDATE_CATEGORY
DELETE_CATEGORY
UPDATE_PROFILE
CHANGE_PASSWORD
ADMIN_ACTION

```

Example:

```text
User: Salam
Action: LOGIN
Time: 23:41

```

Another example:

```text
User: Salam
Action: CREATE_TASK
Resource: Task
Resource ID: 15
Time: 23:45

```

Audit logs help administrators understand important system activity.

---

# 20. SECURITY

Security is a major component of TaskMaster.

Security layers include:

- Password hashing.
- Authentication.
- Authorization.
- RBAC.
- Ownership checks.
- Input validation.
- Input sanitization.
- Helmet.js.
- Rate limiting.
- Secure environment variables.
- Secure cookies/session handling.
- Error handling.
- Audit logging.

---

# 20.1 Helmet

Helmet should be configured to add appropriate HTTP security headers.

---

# 20.2 Rate Limiting

Rate limiting should be applied especially to sensitive endpoints.

```text
/api/auth/login
/api/auth/register

```

This helps reduce brute-force and abuse attempts.

---

# 20.3 Input Validation

All user-controlled input must be validated before being used.

Examples:

- Email format.
- Password length.
- Task title length.
- Task status.
- Task priority.
- Category name.
- User profile fields.

---

# 20.4 Error Handling

The backend should use centralized error handling.

Errors should:

- Return appropriate HTTP status codes.
- Return consistent JSON responses.
- Avoid exposing database internals.
- Avoid exposing stack traces in production.
- Avoid exposing secrets.

---

# 21. ENVIRONMENT VARIABLES

Sensitive values must be stored in `.env`.

Example:

```env
PORT=3000

DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=task_manager

SESSION_SECRET=your_secret

```

Production credentials must never be hardcoded.

---

# 22. GITIGNORE

The following should not be committed:

```text
node_modules/
.env

```

The repository should contain a safe example configuration such as:

```text
.env.example

```

without real secrets.

---

# 23. PROJECT STRUCTURE

```text
taskmaster/

│
├── public/
│   │
│   ├── css/
│   │   └── style.css
│   │
│   ├── js/
│   │   ├── main.js
│   │   ├── api.js
│   │   ├── auth.js
│   │   ├── dashboard.js
│   │   ├── admin.js
│   │   ├── notifications.js
│   │   └── profile.js
│   │
│   └── images/
│       └── avatar.png
│
├── views/
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   ├── dashboard.html
│   ├── profile.html
│   ├── admin.html
│   └── 404.html
│
├── config/
│   └── db.js
│
├── routes/
│   ├── authRoutes.js
│   ├── taskRoutes.js
│   ├── categoryRoutes.js
│   ├── userRoutes.js
│   ├── notificationRoutes.js
│   ├── auditRoutes.js
│   └── adminRoutes.js
│
├── middleware/
│   ├── authMiddleware.js
│   ├── adminMiddleware.js
│   ├── validationMiddleware.js
│   └── rateLimitMiddleware.js
│
├── utils/
│   ├── auditLogger.js
│   └── notificationService.js
│
├── tests/
│   ├── auth.test.js
│   ├── tasks.test.js
│   ├── authorization.test.js
│   ├── profile.test.js
│   ├── admin.test.js
│   └── security.test.js
│
├── .env
├── .env.example
├── .gitignore
├── package.json
└── server.js

```

---

# 24. APPLICATION WORKFLOW

The complete system works as follows:

```text
USER
 ↓
FRONTEND
 ↓
HTML / CSS / JS
 ↓
FETCH API
 ↓
EXPRESS SERVER
 ↓
SECURITY MIDDLEWARE
 ↓
AUTHENTICATION
 ↓
AUTHORIZATION
 ↓
VALIDATION
 ↓
BUSINESS LOGIC
 ↓
SQL
 ↓
MYSQL
 ↓
JSON RESPONSE
 ↓
FRONTEND
 ↓
UI UPDATE

```

---

# 25. CREATE TASK WORKFLOW

When a user creates a task:

```text
User
 ↓
Open Add Task
 ↓
Fill Form
 ↓
Client Validation
 ↓
POST /api/tasks
 ↓
Authentication
 ↓
Ownership/User Context
 ↓
Validation
 ↓
SQL INSERT
 ↓
MySQL
 ↓
Audit Log
 ↓
JSON Response
 ↓
Frontend
 ↓
Update Dashboard
 ↓
Success Toast

```

---

# 26. UNAUTHORIZED ACCESS WORKFLOW

If User A attempts to access User B's task:

```text
User A
 ↓
GET /api/tasks/25
 ↓
Authentication
 ↓
Task Lookup
 ↓
Ownership Check
 ↓
User ID ≠ Task Owner
 ↓
Access Denied
 ↓
403 Forbidden

```

The task must not be returned or modified.

---

# 27. ADMIN ACCESS WORKFLOW

```text
User
 ↓
Admin Endpoint
 ↓
Authentication
 ↓
Check Role
 ↓
Is Admin?
 ├── YES → Continue
 │          ↓
 │       Admin Resource
 │
 └── NO → 403 Forbidden

```

---

# 28. TESTING

Testing will be performed at multiple levels.

Testing includes:

- API testing.
- Authentication testing.
- Authorization testing.
- Ownership testing.
- CRUD testing.
- Security testing.
- Database testing.
- UI testing.
- Responsive testing.
- Manual testing.

---

# 28.1 Authentication Tests

Test:

- Registration.
- Login.
- Logout.
- Invalid credentials.
- Empty fields.
- Invalid email.
- Weak passwords.
- Rate limiting.
- Protected routes.

---

# 28.2 Task Tests

Test:

- Create task.
- Get tasks.
- Get single task.
- Update task.
- Delete task.
- Status changes.
- Priority changes.
- Due dates.
- Search.
- Filtering.
- Sorting.
- Overdue detection.

---

# 28.3 Authorization Tests

Test:

```text
User A
 ↓
User A Task
 ↓
Allowed

```

And:

```text
User A
 ↓
User B Task
 ↓
403 Forbidden

```

Also test:

```text
Regular User
 ↓
Admin Endpoint
 ↓
403 Forbidden

```

---

# 28.4 Automated Testing

Testing tools:

```text
Jest
+
Supertest

```

Example:

```text
User A creates Task A
        ↓
User B requests Task A
        ↓
Expected:
403 Forbidden

```

This verifies ownership protection.

---

# 29. UI TESTING

The interface should be tested on:

- Desktop.
- Laptop.
- Tablet.
- Mobile.

Test:

- Navigation.
- Buttons.
- Forms.
- Search.
- Filters.
- Task creation.
- Task editing.
- Task deletion.
- Notifications.
- Dark mode.
- Charts.
- Hover effects.
- Loading states.
- Empty states.
- Error messages.
- 404 page.

---

# 30. ACCESSIBILITY

The application should follow basic accessibility practices.

Important requirements:

- Semantic HTML.
- Proper labels.
- Keyboard navigation.
- Visible focus states.
- Accessible buttons.
- Sufficient color contrast.
- Meaningful error messages.
- Avoid relying only on color.
- Responsive text.
- Accessible navigation.

---

# 31. PERFORMANCE

The application should avoid unnecessary complexity.

Performance considerations include:

- Efficient SQL queries.
- Proper database indexes.
- Avoid unnecessary API requests.
- Minimize frontend rendering.
- Efficient DOM updates.
- Optimized assets.
- Reasonable animation usage.

Hover and animation effects should remain lightweight.

---

# 32. LOCAL DEVELOPMENT

## Step 1 — Install Node.js

Verify:

```bash
node -v
npm -v

```

---

## Step 2 — Install Dependencies

```bash
npm install

```

---

## Step 3 — Create Database

```sql
CREATE DATABASE task_manager;

```

---

## Step 4 — Create Tables

Run the database schema.

---

## Step 5 — Configure Environment

Create:

```text
.env

```

Add database and authentication configuration.

---

## Step 6 — Start Server

```bash
node server.js

```

---

## Step 7 — Open Application

```text
http://localhost:3000

```

---

# 33. GITHUB WORKFLOW

Git will be used throughout development.

Initialize:

```bash
git init

```

Add files:

```bash
git add .

```

Commit:

```bash
git commit -m "Initial TaskMaster project"

```

Set branch:

```bash
git branch -M main

```

Connect repository:

```bash
git remote add origin YOUR_GITHUB_REPOSITORY

```

Push:

```bash
git push -u origin main

```

---

# 34. GIT COMMIT STRATEGY

Instead of one huge commit, development should use meaningful commits.

Examples:

```text
feat: create TaskMaster frontend
feat: add authentication API
feat: implement task CRUD
feat: add category management
feat: add dashboard analytics
feat: add notification system
feat: implement audit logging
security: add rate limiting and Helmet
test: add authentication tests
test: add authorization tests
docs: update README
deploy: configure production environment

```

This makes the GitHub repository look more professional.

---

# 35. DEPLOYMENT

The application will be deployed using:

```text
GitHub
 ↓
Render
 ↓
Node.js + Express
 ↓
Cloud MySQL
 ↓
Production Application

```

---

# 35.1 Render Configuration

Build command:

```bash
npm install

```

Start command:

```bash
node server.js

```

---

# 35.2 Production Environment

Production variables include:

```text
PORT
DB_HOST
DB_USER
DB_PASSWORD
DB_NAME
SESSION_SECRET

```

These values must be configured through Render environment variables.

---

# 36. PRODUCTION SECURITY CHECKLIST

Before deployment:

- `.env` is not committed.
- Database credentials are protected.
- Passwords are hashed.
- Authentication is enabled.
- Protected routes require authentication.
- Admin routes require admin role.
- Ownership checks are implemented.
- Rate limiting is enabled.
- Helmet is enabled.
- Input validation is enabled.
- Production errors do not expose stack traces.
- Secrets are stored in environment variables.
- CORS configuration is appropriate.
- Secure cookies/session configuration is enabled where applicable.

---

# 37. CI/CD

The project can use GitHub-based CI/CD.

Pipeline:

```text
Git Push
 ↓
Install Dependencies
 ↓
Run Tests
 ↓
Verify Application
 ↓
Build / Validate
 ↓
Deploy
 ↓
Production

```

The objective is to prevent broken changes from reaching production.

---

# 38. GOOGLE STITCH DESIGN PROCESS

The visual design should be created/refined through Google Stitch before implementing the frontend.

The design process should cover:

```text
Landing Page
 ↓
Login
 ↓
Register
 ↓
Dashboard
 ↓
Task Management
 ↓
Profile
 ↓
Notifications
 ↓
Admin Dashboard
 ↓
Mobile Layout

```

The design should maintain one consistent design system across all pages.

---

# 38.1 Stitch Design Requirements

The Stitch-generated design should include:

- Modern SaaS dashboard.
- Clean typography.
- Professional sidebar.
- Responsive layout.
- Rounded cards.
- Soft shadows.
- Clear statistics.
- Interactive task cards.
- Hover effects.
- Status badges.
- Priority badges.
- Modern charts.
- Dark mode.
- Mobile navigation.
- Empty states.
- Loading states.
- Toast notifications.

The design should prioritize usability over decorative complexity.

---

# 38.2 Interaction Design

Important interactions include:

```text
Card Hover
     ↓
Subtle Elevation
     ↓
Visual Feedback

```

```text
Button Hover
     ↓
Small Transition
     ↓
User Feedback

```

```text
Task Completion
     ↓
Status Update
     ↓
Dashboard Statistics Update

```

```text
New Notification
     ↓
Unread Badge
     ↓
Notification Panel

```

---

# 39. FINAL FEATURE CHECKLIST

## Frontend

-  Landing page.
-  Login page.
-  Register page.
-  Dashboard.
-  Task management.
-  Categories.
-  Profile.
-  Notifications.
-  Admin dashboard.
-  Search.
-  Filters.
-  Sorting.
-  Charts.
-  Dark mode.
-  Responsive design.
-  Hover effects.
-  Loading states.
-  Empty states.
-  Toast notifications.
-  404 page.

---

# 40. BACKEND CHECKLIST

-  Express server.
-  REST API.
-  Authentication.
-  Authentication middleware.
-  Authorization middleware.
-  RBAC.
-  Task routes.
-  Category routes.
-  User routes.
-  Notification routes.
-  Audit routes.
-  Admin routes.
-  CRUD operations.
-  Validation.
-  Error handling.
-  Ownership checks.

---

# 41. DATABASE CHECKLIST

-  MySQL database.
-  Users table.
-  Tasks table.
-  Categories table.
-  Notifications table.
-  Audit logs table.
-  Primary keys.
-  Foreign keys.
-  Relationships.
-  Constraints.
-  SQL SELECT.
-  SQL INSERT.
-  SQL UPDATE.
-  SQL DELETE.
-  SQL JOIN.
-  SQL GROUP BY.
-  Database indexes.

---

# 42. SECURITY CHECKLIST

-  Password hashing.
-  Authentication.
-  Authorization.
-  RBAC.
-  Ownership checks.
-  Input validation.
-  Input sanitization.
-  Helmet.
-  Rate limiting.
-  Secure environment variables.
-  Secure authentication state.
-  Safe error handling.
-  Audit logging.

---

# 43. TESTING CHECKLIST

-  Authentication tests.
-  Registration tests.
-  Login tests.
-  Logout tests.
-  Task CRUD tests.
-  Category tests.
-  Ownership tests.
-  Authorization tests.
-  Admin tests.
-  Profile tests.
-  Notification tests.
-  Security tests.
-  API tests.
-  UI testing.
-  Responsive testing.

---

# 44. DEPLOYMENT CHECKLIST

-  Git repository.
-  GitHub repository.
-  `.gitignore`.
-  `.env` excluded.
-  `.env.example`.
-  Production database.
-  Render configuration.
-  Production environment variables.
-  Deployment.
-  Live URL.
-  Production testing.
-  CI/CD.
-  Final security verification.

---

# 45. CODEALPHA SUBMISSION

The final CodeAlpha submission should include:

## GitHub Repository

The repository should contain:

- Complete source code.
- Frontend.
- Backend.
- Database schema.
- SQL queries.
- REST API.
- Authentication.
- Authorization.
- Security middleware.
- Audit logging.
- Notifications.
- Automated tests.
- Documentation.
- `package.json`.
- `.gitignore`.
- `.env.example`.

---

## Live Demo

The live application should allow the reviewer to:

- Register.
- Login.
- Create tasks.
- Edit tasks.
- Delete tasks.
- Change status.
- Change priority.
- Search tasks.
- Filter tasks.
- View dashboard statistics.
- View notifications.
- Test responsive design.
- Test authentication.
- Test authorization.

---

# 46. README DOCUMENTATION

The GitHub README should explain:

```text
Project Overview
        ↓
Features
        ↓
Technology Stack
        ↓
Architecture
        ↓
Frontend
        ↓
Backend
        ↓
Database
        ↓
REST API
        ↓
Authentication
        ↓
Authorization
        ↓
Security
        ↓
Testing
        ↓
Installation
        ↓
Deployment
        ↓
Screenshots
        ↓
Live Demo

```

---

# 47. FINAL ARCHITECTURE

```text
                         TASKMASTER
                              │
             ┌────────────────┴────────────────┐
             │                                 │
             ▼                                 ▼
        FRONTEND                           BACKEND
             │                                 │
     HTML / CSS / JS                    Node.js / Express
             │                                 │
       Tailwind CSS                         REST API
             │                                 │
       Fetch API                              │
             │                                 │
             └──────────────┬──────────────────┘
                            │
                     Authentication
                            │
                     Authorization
                            │
                           RBAC
                            │
                       Validation
                            │
                      Business Logic
                            │
                           SQL
                            │
                            ▼
                         MySQL
                            │
                ┌───────────┴───────────┐
                │                       │
                ▼                       ▼
           Audit Logs             Notifications
                │
                ▼
             Testing
                │
                ▼
             GitHub
                │
                ▼
              CI/CD
                │
                ▼
             Render
                │
                ▼
        Live Web Application

```

---

# 48. FINAL RESULT

TaskMaster will be a complete Full-Stack Task Management Platform combining a modern frontend, secure backend, relational MySQL database, REST API, authentication, authorization, analytics, notifications, audit logging, testing, and cloud deployment.

The project demonstrates the complete development lifecycle:

```text
PLANNING
   ↓
UI/UX DESIGN
   ↓
GOOGLE STITCH
   ↓
FRONTEND
   ↓
BACKEND
   ↓
DATABASE
   ↓
REST API
   ↓
AUTHENTICATION
   ↓
AUTHORIZATION
   ↓
SECURITY
   ↓
ANALYTICS
   ↓
NOTIFICATIONS
   ↓
AUDIT LOGGING
   ↓
TESTING
   ↓
GITHUB
   ↓
CI/CD
   ↓
RENDER
   ↓
PRODUCTION

```

The final application should be:

- Functional.
- Secure.
- Responsive.
- Modern.
- Accessible.
- Database-driven.
- Tested.
- Maintainable.
- Scalable.
- Deployable.
- Portfolio-ready.

---

# 49. FINAL PROJECT OBJECTIVE

The objective of TaskMaster is not simply to create a task manager.

The objective is to demonstrate the ability to design, develop, secure, test, document, and deploy a real-world Full-Stack web application.

The project should demonstrate practical knowledge of:

- Frontend Development.
- UI/UX Design.
- Responsive Web Design.
- JavaScript.
- Tailwind CSS.
- Node.js.
- Express.js.
- REST APIs.
- MySQL.
- SQL.
- Database Design.
- Authentication.
- Authorization.
- Role-Based Access Control.
- Application Security.
- Input Validation.
- Rate Limiting.
- Audit Logging.
- Notifications.
- Dashboard Analytics.
- Automated Testing.
- Git.
- GitHub.
- CI/CD.
- Cloud Deployment.

---

# 🎯 TASKMASTER

## Secure Full-Stack Task Management Platform

```text
DESIGN
  ↓
FRONTEND
  ↓
BACKEND
  ↓
DATABASE
  ↓
SECURITY
  ↓
API
  ↓
TESTING
  ↓
GITHUB
  ↓
CI/CD
  ↓
DEPLOYMENT
  ↓
PRODUCTION

```

**Final Status: Ready for professional portfolio and internship submission after implementation, production deployment, and final verification.**