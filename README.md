# APIWatch

A simple API uptime monitoring application built with React, Node.js, Express and MongoDB.

[![APIWatch CI](https://github.com/immaabhishek/apiwatch/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/immaabhishek/apiwatch/actions/workflows/ci.yml)
![Node.js](https://img.shields.io/badge/Node.js-22-339933?style=flat-square&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?style=flat-square&logo=express&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?style=flat-square&logo=mongodb&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)
![Security](https://img.shields.io/badge/Security-SSRF%20Protection-D73A49?style=flat-square)

APIWatch is a project I built to understand how uptime monitoring services work behind the scenes. Users can register, add an API endpoint, and have the application check it automatically every minute. The results are stored in MongoDB and displayed on a dashboard, with email notifications when a monitored service goes down.

The project also gave me hands-on experience with scheduled background jobs, authentication, email notifications, response-time tracking, server-side request validation and CI using GitHub Actions.

## Contents

- [Features](#features)
- [Security: SSRF Protection](#security-ssrf-protection)
- [Tech Stack](#tech-stack)
- [Architecture and Deployment](#architecture-and-deployment)
- [Continuous Integration](#continuous-integration)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [API Endpoints](#api-endpoints)
- [Known Limitations](#known-limitations)
- [Planned Improvements](#planned-improvements)
- [Feedback](#feedback)

## Features

- **User authentication:** Register and log in using JWT authentication. Passwords are hashed with `bcryptjs`.
- **API monitoring:** Add endpoints with a name, URL, HTTP method and expected status code.
- **Automatic checks:** Active monitors are checked every 60 seconds using `node-cron`.
- **Manual checks:** Run a monitor check immediately without waiting for the next scheduled run.
- **Dashboard:** View monitor counts, UP/DOWN status, total checks, uptime percentage and average response time.
- **Monitoring history:** Store and retrieve previous check results, response times and status codes for individual monitors.
- **Monitor statistics:** Track uptime percentage and average response time.
- **Email alerts:** Receive an email when a monitor changes from UP to DOWN.

## Security: SSRF Protection

An uptime monitoring service makes HTTP requests to URLs supplied by its users. Without validation, a malicious URL could attempt to make the backend access internal services, private IP addresses or cloud metadata endpoints. This is a form of **Server-Side Request Forgery (SSRF)**.

APIWatch includes URL validation and a safe request helper in [`backend/utils/ssrfProtection.js`](backend/utils/ssrfProtection.js) to reduce this risk.

The protection includes:

| Security check | Purpose |
|---|---|
| HTTP and HTTPS only | Rejects unsupported protocols such as `file://` and `ftp://`. |
| URL credential validation | Rejects URLs containing embedded usernames or passwords. |
| Hostname filtering | Blocks local and internal hostnames such as `localhost` and `.local`. |
| DNS resolution and IP validation | Rejects hostnames that resolve to private or otherwise non-public IP addresses. |
| IP pinning | Uses the validated IP for the request to help prevent DNS rebinding. |
| Redirects disabled | Prevents a request from being redirected to an internal address. |
| Method restrictions | The safe request helper permits only `GET` and `HEAD` requests. |
| Request limits | Applies a 10-second timeout and a 1 MB response-size limit. |

URLs are validated when a monitor is created and again before each scheduled or manual check. The frontend currently displays additional method choices; the backend's safe request helper is the enforcement point and currently permits only `GET` and `HEAD`.

> **Note:** SSRF protections reduce risk but should not be treated as a substitute for ongoing security review and testing.

## Tech Stack

| Area | Technologies |
|---|---|
| Frontend | React 19, Vite, CSS |
| Backend | Node.js 22, Express 5 |
| Database | MongoDB Atlas, Mongoose |
| Authentication | JWT, `bcryptjs` |
| Scheduler | `node-cron` |
| Email notifications | Nodemailer, Gmail SMTP |
| HTTP requests | Axios |
| Security | `ipaddr.js`, custom SSRF protection |
| CI | GitHub Actions, npm |
| Frontend hosting | Vercel |
| Backend hosting | Render |

## Architecture and Deployment

APIWatch is split into a React frontend and a Node.js/Express backend. The frontend communicates with the backend through the `VITE_API_URL` environment variable. MongoDB Atlas is used as the database.

| Component | Platform / Service |
|---|---|
| Frontend | Vercel |
| Backend API | Render |
| Database | MongoDB Atlas |
| Continuous Integration | GitHub Actions |

The current GitHub Actions workflow validates the code; it does not itself deploy the application. Production hosting is managed through the existing Vercel and Render project configurations.

## Continuous Integration

APIWatch uses **GitHub Actions** to run automated checks when code is pushed to the `main` branch or when a pull request targets `main`.

Workflow file: [`.github/workflows/ci.yml`](.github/workflows/ci.yml)

The workflow contains two independent jobs that run on GitHub-hosted Ubuntu runners using Node.js 22.

### Backend Install and Syntax Check

1. Checks out the repository.
2. Sets up Node.js 22 and enables npm dependency caching.
3. Installs the exact dependencies from `backend/package-lock.json` using `npm ci`.
4. Checks the backend entry-point syntax using `node --check server.js`.

### Frontend Lint and Build

1. Checks out the repository.
2. Sets up Node.js 22 and enables npm dependency caching.
3. Installs the exact dependencies from `frontend/package-lock.json` using `npm ci`.
4. Runs ESLint using `npm run lint`.
5. Generates the production build using `npm run build`.

### Workflow Triggers

- **Push:** Runs when commits are pushed to `main`.
- **Pull request:** Runs for pull requests targeting `main`.
- **Manual run:** Can also be started from the GitHub Actions tab using `workflow_dispatch`.

Both jobs run independently. A successful workflow run means the backend dependency installation and syntax check passed, and the frontend dependency installation, lint and production build passed. These checks do not replace integration tests or end-to-end tests.

## Project Structure

```text
apiwatch/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── backend/
│   ├── config/
│   │   └── db.js
│   ├── models/
│   │   ├── User.js
│   │   ├── Monitor.js
│   │   └── CheckResult.js
│   ├── utils/
│   │   └── ssrfProtection.js
│   ├── server.js
│   ├── test-db.js
│   ├── package.json
│   └── package-lock.json
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── index.css
│   │   └── main.jsx
│   ├── index.html
│   ├── vite.config.js
│   ├── eslint.config.js
│   ├── package.json
│   └── package-lock.json
│
├── .gitignore
└── README.md
```

Environment files containing credentials are intentionally not included in the repository. Create them locally as described below.

## Getting Started

### Prerequisites

- Node.js 22 or a compatible recent Node.js version.
- npm.
- A MongoDB Atlas account and database connection string.
- Gmail App Password credentials if you want to test email notifications.

### 1. Clone the repository

```bash
git clone https://github.com/immaabhishek/apiwatch.git
cd apiwatch
```

### 2. Set up the backend

Create a `.env` file inside the `backend` directory. Add the variables shown in the [Environment Variables](#environment-variables) section.

Install dependencies and start the backend:

```bash
cd backend
npm ci
npm run test-db
npm run dev
```

The backend runs at:

```text
http://localhost:5000
```

`npm run test-db` is an optional command to check the MongoDB connection. Keep this terminal running while using the frontend.

### 3. Set up the frontend

Open a second terminal from the project root and run:

```bash
cd frontend
npm ci
npm run dev
```

The Vite development server normally runs at:

```text
http://localhost:5173
```

The frontend uses `VITE_API_URL` to locate the backend. If it is not set, the application falls back to `http://localhost:5000` during local development.

### 4. Open the application

Visit `http://localhost:5173` in your browser, register an account and add a publicly accessible API endpoint to monitor.

> **Important:** APIWatch blocks localhost and private-network addresses as monitor targets by design. Use a publicly accessible endpoint when creating a monitor. This restriction applies to the URLs being monitored, not to opening your local APIWatch development app.

## Environment Variables

### Backend — `backend/.env`

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_long_random_secret

EMAIL_USER=your_gmail@gmail.com
EMAIL_PASS=your_gmail_app_password
```

- `PORT`: Port used by the backend server. The local default is `5000`.
- `MONGO_URI`: MongoDB Atlas connection string.
- `JWT_SECRET`: A long, random secret used to sign authentication tokens.
- `EMAIL_USER`: Gmail account used to send notifications.
- `EMAIL_PASS`: Gmail App Password. Do not use your regular Gmail password.

Keep real credentials private. Do not commit `.env` files or paste secrets into source code, README files, screenshots or issue reports.

### Frontend — optional `frontend/.env`

```env
VITE_API_URL=http://localhost:5000
```

For production, set `VITE_API_URL` in the Vercel project environment to the deployed backend URL. Vite exposes variables prefixed with `VITE_` to frontend code, so do not put secrets in frontend environment variables.

## API Endpoints

The following endpoints are exposed by the backend.

### Health

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health` | Checks whether the backend server is running. |

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Registers a new user. |
| POST | `/api/auth/login` | Logs in and returns a JWT. |
| GET | `/api/auth/me` | Gets the currently authenticated user. |

### Monitors

All monitor endpoints require authentication.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/monitors` | Gets the authenticated user's monitors. |
| POST | `/api/monitors` | Creates a monitor. |
| POST | `/api/monitors/:id/check` | Runs a manual check for a monitor. |
| DELETE | `/api/monitors/:id` | Deletes a monitor. |

### Dashboard and Analytics

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/dashboard/summary` | Gets dashboard statistics and recent check information. |
| GET | `/api/monitors/:id/history` | Gets the check history for a monitor. |
| GET | `/api/monitors/:id/stats` | Gets uptime and response-time statistics. |

## Known Limitations

- Scheduled checks currently run one after another. A slow endpoint can delay checks for other monitors.
- Check history is retained indefinitely. Data-retention and cleanup jobs are not implemented yet.
- The safe monitoring request helper currently permits only `GET` and `HEAD` requests. The frontend's additional method choices should be aligned with this restriction.
- All monitors use the same one-minute checking interval.
- The current CI workflow performs dependency installation, backend syntax validation, frontend linting and frontend build checks. Automated unit, integration and end-to-end tests are not yet configured.
- Production deployment is hosted on Render and Vercel; deployment is not currently performed by the GitHub Actions workflow.

## Planned Improvements

- [ ] Add rate limiting to authentication and monitor routes.
- [ ] Add latency charts to visualize response-time trends.
- [ ] Run scheduled monitor checks in parallel with controlled concurrency.
- [ ] Support configurable check intervals for individual monitors.
- [ ] Add a cleanup mechanism for old check history.
- [ ] Add automated backend tests and integration tests to the CI workflow.
- [ ] Explore Dockerizing the backend and adding a Docker image build to CI.

## Recently Completed

- [x] Added SSRF protection for monitor URLs and outbound HTTP requests.
- [x] Added UP, DOWN and UNKNOWN monitor status badges.
- [x] Improved the dashboard header and statistics cards.
- [x] Added a GitHub Actions CI workflow for backend dependency and syntax checks, plus frontend lint and production build checks.

## Feedback

APIWatch is a project I am continuing to learn from and improve. Suggestions, bug reports and contributions are welcome. Please open an issue in the [GitHub repository](https://github.com/immaabhishek/apiwatch) to share feedback.

**Built by [Abhishek Kumar](https://github.com/immaabhishek).**

[GitHub Repository](https://github.com/immaabhishek/apiwatch)
