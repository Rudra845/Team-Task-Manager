# Team Task Manager

A full-stack team task management application built with Node.js and a browser frontend.

GitHub: [@hithuv](https://github.com/hithuv)  
Repository: [hithuv/Team-Task-Manager](https://github.com/hithuv/Team-Task-Manager)

## Features

- Signup/login with PBKDF2 password hashing
- HTTP-only session cookies and bearer-token authentication
- Project creation and project membership
- Admin and Member project roles
- Create, assign, edit, update, and delete tasks
- Task priorities: Low, Medium, High
- Task statuses: To Do, In Progress, Done
- Due dates and overdue-task metrics
- Dashboard totals and tasks-per-user metrics
- Responsive browser interface
- Local JSON-file persistence
- No external npm dependencies

## Requirements

- Node.js 20 or newer
- npm
- A modern web browser

## Run Locally

Clone and enter the repository:

```powershell
git clone https://github.com/hithuv/Team-Task-Manager.git
cd Team-Task-Manager
```

Start the application:

```powershell
npm start
```

Open:

```text
http://localhost:3000
```

Stop the server with `Ctrl + C`.

## Commands

```powershell
npm start                 # Start the application
npm run dev               # Development command
node --check server.js    # Check server syntax
node --check public\app.js # Check frontend syntax
```

Start on another port:

```powershell
$env:PORT="4000"
npm start
```

Open `http://localhost:4000`.

## Environment Variables

- `PORT` — server port; default `3000`
- `DATA_DIR` — JSON database directory; default `./data`
- `NODE_ENV=production` — enables the Secure cookie flag; use only with HTTPS

Example:

```powershell
$env:DATA_DIR="C:\TeamTaskManagerData"
npm start
```

## Project Structure

```text
Team-Task-Manager/
├── README.md
├── package.json
├── server.js
├── data/
│   └── db.json
└── public/
    ├── index.html
    ├── app.js
    └── styles.css
```

## Roles

### Admin

- View all project tasks
- Create and delete tasks
- Update all task fields
- Add/remove project members
- Assign Admin or Member roles

### Member

- View assigned tasks
- Update status on assigned tasks only
- Cannot create/delete tasks
- Cannot manage members

A project must retain at least one Admin.

## REST API

```text
POST /api/auth/signup
POST /api/auth/login
POST /api/auth/logout
GET  /api/me
GET  /api/users
GET  /api/dashboard
GET  /api/projects
POST /api/projects
POST   /api/projects/:projectId/members
DELETE /api/projects/:projectId/members/:userId
GET  /api/projects/:projectId/tasks
POST /api/projects/:projectId/tasks
PATCH  /api/tasks/:taskId
DELETE /api/tasks/:taskId
```

Task creation example:

```json
{
  "title": "Prepare homepage",
  "description": "Create the first homepage version",
  "dueDate": "2026-12-31",
  "priority": "High",
  "status": "To Do",
  "assigneeId": "2"
}
```

Valid priorities: `Low`, `Medium`, `High`  
Valid statuses: `To Do`, `In Progress`, `Done`  
Due date format: `YYYY-MM-DD`

## Data Storage

Data is stored in:

```text
data/db.json
```

The server creates this file automatically.

Important:

- Back up `db.json` before resetting or replacing it.
- Do not commit real user emails or password hashes.
- JSON storage is suitable for local development and assignment demonstrations.
- For deployed multi-user production use, replace JSON storage with a database service.

## Troubleshooting

### Port 3000 is already in use

```powershell
$env:PORT="4000"
npm start
```

Open `http://localhost:4000`.

### Cannot find `server.js`

Change to the project folder containing `package.json`, then run:

```powershell
npm start
```

### Login/signup fails

- Passwords must be at least 6 characters.
- Emails are normalized to lowercase.
- Signup rejects duplicate emails.
- Login requires the registered email and password.

### Secure cookie is not saved

`NODE_ENV=production` enables the Secure cookie flag. The application must be served over HTTPS.

For local HTTP development, leave `NODE_ENV` unset.

## Reset Local Data

1. Stop the server with `Ctrl + C`.
2. Back up `data/db.json`.
3. Delete `data/db.json`.
4. Run `npm start`.

The server creates a new empty database.

## License

MIT
