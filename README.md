# RRR-CRM — Sales & Team Performance Management System

**RRR-CRM** is a lightweight, open-source Customer Relationship Management (CRM) and real-time sales tracking web application designed for sales teams, call centers, and small businesses. It streamlines lead management, role-based seller tracking, and live performance visualization.

## Key Features

- **Role-Based Access & Authentication (`login.html`):** Separate entry flows for administrators and sales managers.
- **Admin Control Panel (`admin.html`):** Manage team members, assign seller roles (e.g., qualifying and closing stages), monitor conversions, and configure targets.
- **Seller Workspace (`index.html`):** Clean interface for sales representatives to log client interactions, update deal statuses, and track daily KPIs.
- **Live Projector Dashboard (`projektor.html`):** Real-time leaderboard and metrics screen built for office TVs/projectors to display live team sales progress.
- **Zero-Dependency Frontend (`app.js`, `style.css`):** Built with pure HTML5, CSS3, and Vanilla JavaScript for fast deployment on any static host or local server.

## Project Structure

```text
├── index.html       # Main seller dashboard
├── admin.html       # Administrator management panel
├── projektor.html   # Live office projector leaderboard screen
├── login.html       # Authentication page
├── app.js           # Core application logic & state handling
├── style.css        # Responsive UI styling
└── LICENSE          # MIT License
