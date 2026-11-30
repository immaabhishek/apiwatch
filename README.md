# APIWatch -- Secure Real-Time API Monitoring and Alert System

[![APIWatch
CI](https://github.com/immaabhishek/apiwatch/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/immaabhishek/apiwatch/actions/workflows/ci.yml)
![Node.js](https://img.shields.io/badge/Node.js-22-339933?style=flat-square&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?style=flat-square&logo=express&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
![Security](https://img.shields.io/badge/Security-SSRF%20Protection-D73A49?style=flat-square)

[![Live
Demo](https://img.shields.io/badge/Live-Demo-success?style=for-the-badge)](https://apiwatch-chi.vercel.app/)
[![GitHub
Repository](https://img.shields.io/badge/GitHub-Repository-black?style=for-the-badge&logo=github)](https://github.com/immaabhishek/apiwatch)

APIWatch is a full-stack API uptime monitoring application that allows
users to monitor publicly accessible API endpoints, track their
availability, measure response times, and receive email alerts when a
monitored service goes down.

Users can register, log in, create monitors, manually trigger checks,
and view monitoring statistics through a dashboard. Background jobs
automatically check active monitors every 60 seconds.

The project is built with React, Node.js, Express, and MongoDB. It also
includes JWT-based authentication, SSRF protection, Docker
containerization, and a GitHub Actions CI pipeline.

## Live Demo

-   **Application:** https://apiwatch-chi.vercel.app/
-   **Backend API:** https://apiwatch-wfeq.onrender.com/
-   **GitHub Repository:** https://github.com/immaabhishek/apiwatch

## Features

### Authentication and User Management

-   User registration and login.
-   JWT-based authentication.
-   Password hashing using bcryptjs.
-   Protected routes and user-specific monitor data.

### API Monitoring

-   Create and manage API monitors.
-   Configure monitor name, URL, HTTP method, and expected status code.
-   Automatically check active monitors every 60 seconds.
-   Trigger checks manually from the dashboard.
-   Track UP and DOWN service status.
-   Measure API response time and HTTP status codes.

### Dashboard and Analytics

-   View total monitors and their current status.
-   Track UP and DOWN monitor counts.
-   View total checks and uptime percentage.
-   Monitor average response time.
-   Access historical check results.
-   View individual monitor statistics.

### Email Notifications

-   Email notifications when a monitored service transitions from UP to
    DOWN.
-   Notifications are sent using Nodemailer and Gmail SMTP.

### Security

-   SSRF protection for user-supplied monitoring URLs.
-   Validation of hostnames and resolved IP addresses.
-   Blocking of private and restricted IP ranges.
-   Redirects disabled for monitoring requests.
-   Request timeout and response-size limits.
-   JWT authentication for protected endpoints.

### DevOps and Deployment

-   Dockerized frontend and backend.
-   Docker Compose for local multi-container setup.
-   Container health checks and service networking.
-   GitHub Actions CI pipeline.
-   Automated dependency installation, linting, syntax validation,
    production build, and Docker image build validation.
-   Frontend deployed on Vercel.
-   Backend deployed on Render.
-   MongoDB Atlas used as the production database.

## Tech Stack

  Category              Technologies
  --------------------- ----------------------------
  Frontend              React 19, Vite, CSS
  Backend               Node.js 22, Express 5
  Database              MongoDB Atlas, Mongoose
  Authentication        JWT, bcryptjs
  HTTP Client           Axios
  Background Jobs       node-cron
  Email Notifications   Nodemailer, Gmail SMTP
  Security              ipaddr.js, SSRF Protection
  Containers            Docker, Docker Compose
  CI                    GitHub Actions
  Frontend Hosting      Vercel
  Backend Hosting       Render

## System Architecture

``` text
                 USER
                   |
                   v
          React Frontend
              (Vercel)
                   |
                   | REST API Requests
                   v
          Express Backend
              (Render)
                   |
          +--------+---------+
          |        |         |
          v        v         v
       MongoDB  Scheduler  Email
       Atlas    node-cron  Nodemailer
                   |
                   v
             API Endpoints
             (Monitored URLs)
```

### Application Flow

1.  A user registers or logs in.
2.  The frontend communicates with the backend through REST APIs.
3.  The backend validates requests and authenticates users using JWT.
4.  Users create monitors for publicly accessible endpoints.
5.  The scheduler checks active monitors every 60 seconds.
6.  The backend records status codes, response times, and check results
    in MongoDB.
7.  The dashboard displays monitoring data and statistics.
8.  Email alerts are sent when a monitor changes from UP to DOWN.

## Security: SSRF Protection

An API monitoring application makes HTTP requests to URLs supplied by
users. Without proper validation, malicious URLs could cause the backend
to access internal services, private IP addresses, or cloud metadata
endpoints.

This vulnerability is known as **Server-Side Request Forgery (SSRF)**.

APIWatch implements URL validation and a safe HTTP request helper in
`backend/utils/ssrfProtection.js`.

### Implemented Protections

  Protection                 Purpose
  -------------------------- ----------------------------------------------
  Protocol validation        Allows HTTP and HTTPS only
  Credential validation      Rejects URLs containing embedded credentials
  Hostname filtering         Blocks localhost and internal hostnames
  DNS and IP validation      Rejects private and restricted IP addresses
  IP pinning                 Uses the validated IP for outbound requests
  Redirect blocking          Prevents redirects to internal destinations
  HTTP method restrictions   Allows GET and HEAD requests
  Request timeout            Limits requests to 10 seconds
  Response-size limit        Limits response size to 1 MB

Monitor URLs are validated when created and before scheduled or manual
checks.

The backend safe request helper is the enforcement point for HTTP method
restrictions. Although the frontend may display additional method
choices, the current backend implementation permits only GET and HEAD.

> SSRF protection reduces the risk of server-side request forgery but
> does not replace continuous security testing and review.

## Docker Setup

APIWatch uses Docker to run the frontend and backend in separate
containers. Docker Compose manages the services, networking, port
mappings, health checks, and container lifecycle.

### Docker Configuration

-   Backend runs in a Node.js 22 Alpine container.
-   Frontend uses a multi-stage Docker build: Vite builds the
    application and Nginx serves the production files.
-   Docker Compose creates a dedicated bridge network named
    `apiwatch-network`.
-   Frontend startup depends on the backend passing its health check.
-   Both containers have health checks and `unless-stopped` restart
    policies.
-   Backend environment variables are loaded from `backend/.env` through
    the Compose `env_file` setting.
-   The frontend build receives `VITE_API_URL` as a build argument.

### Prerequisites

-   Docker Desktop
-   Docker Compose

### Run with Docker Compose

Clone the repository:

``` bash
git clone https://github.com/immaabhishek/apiwatch.git
cd apiwatch
```

Create `backend/.env` and configure the required backend environment
variables as described in the Environment Variables section. Docker
Compose expects this file to exist.

Build and start the containers:

``` bash
docker compose up --build -d
```

Check running containers and their health:

``` bash
docker compose ps
```

View backend logs:

``` bash
docker compose logs -f backend
```

View frontend logs:

``` bash
docker compose logs -f frontend
```

Stop the containers:

``` bash
docker compose down
```

### Local Docker URLs

  Service          URL
  ---------------- ----------------------------------
  Frontend         http://localhost:8080
  Backend          http://localhost:5000
  Backend Health   http://localhost:5000/api/health

The frontend container is configured with
`VITE_API_URL=http://localhost:5000` for local Docker usage.

## Continuous Integration -- GitHub Actions

APIWatch uses GitHub Actions to validate changes automatically.

Workflow file: `.github/workflows/ci.yml`

The workflow runs on: - Pushes to the `main` branch. - Pull requests
targeting `main`. - Manual execution through `workflow_dispatch`.

### CI Pipeline

The workflow contains three independent jobs.

#### 1. Backend Check

-   Checks out the repository.
-   Sets up Node.js 22.
-   Installs dependencies using `npm ci`.
-   Validates backend JavaScript syntax using `node --check server.js`.

#### 2. Frontend Check

-   Checks out the repository.
-   Sets up Node.js 22.
-   Installs dependencies using `npm ci`.
-   Runs ESLint using `npm run lint`.
-   Creates the production build using `npm run build`.

#### 3. Docker Build

-   Builds the backend Docker image.
-   Builds the frontend Docker image.
-   Validates that both application images can be built.

### CI Pipeline Overview

``` text
       Push / Pull Request
                |
                v
          GitHub Actions
                |
       +--------+--------+
       |        |        |
       v        v        v
    Backend  Frontend  Docker
     Check    Check    Build
       |        |        |
       +--------+--------+
                |
                v
          CI Validation
```

A successful CI run confirms that dependency installation, backend
syntax validation, frontend linting, frontend production build, and
Docker image builds have passed.

These checks do not replace automated integration or end-to-end testing.

### Deployment

-   Frontend production hosting is managed through Vercel.
-   Backend production hosting is managed through Render.
-   Render auto-deployment is configured to deploy after CI checks pass.
-   GitHub Actions currently validates code and builds Docker images; it
    does not itself publish Docker images or perform application
    deployment.

## Local Development Setup

### Prerequisites

-   Node.js 22 or a compatible recent version.
-   npm.
-   MongoDB Atlas account or a compatible MongoDB instance.
-   Gmail App Password credentials if you want to test email
    notifications.

### 1. Clone the Repository

``` bash
git clone https://github.com/immaabhishek/apiwatch.git
cd apiwatch
```

### 2. Backend Setup

Create a `.env` file inside the `backend` directory.

Install dependencies:

``` bash
cd backend
npm ci
```

Test the MongoDB connection:

``` bash
npm run test-db
```

Start the backend development server:

``` bash
npm run dev
```

Backend runs locally at `http://localhost:5000`.

### 3. Frontend Setup

Open another terminal from the project root:

``` bash
cd frontend
npm ci
npm run dev
```

Frontend runs locally at `http://localhost:5173`.

### 4. Open the Application

Visit `http://localhost:5173`.

Register an account, log in, and create a monitor using a publicly
accessible API endpoint.

> APIWatch intentionally blocks localhost and private-network addresses
> as monitoring targets. This restriction applies to monitored URLs, not
> to accessing your local application.

## Environment Variables

### Backend -- `backend/.env`

``` env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_long_random_secret

EMAIL_USER=your_gmail@gmail.com
EMAIL_PASS=your_gmail_app_password
```

  Variable     Description
  ------------ --------------------------------------
  PORT         Backend server port
  MONGO_URI    MongoDB connection string
  JWT_SECRET   Secret used for signing JWT tokens
  EMAIL_USER   Gmail account used for notifications
  EMAIL_PASS   Gmail App Password

### Frontend -- `frontend/.env`

``` env
VITE_API_URL=http://localhost:5000
```

`VITE_API_URL` specifies the backend API URL.

For production, configure this variable in the Vercel project
environment settings.

**Important:** Vite exposes variables prefixed with `VITE_` to frontend
code. Never store passwords, database credentials, JWT secrets, or other
sensitive values in frontend environment variables.

Never commit real `.env` files or expose credentials in public
repositories.

## API Endpoints

### Health

  Method   Endpoint        Description
  -------- --------------- -----------------------------
  GET      `/api/health`   Checks backend availability

### Authentication

  Method   Endpoint               Description
  -------- ---------------------- ----------------------------------------
  POST     `/api/auth/register`   Registers a new user
  POST     `/api/auth/login`      Authenticates a user and returns a JWT
  GET      `/api/auth/me`         Retrieves the authenticated user

### Monitors

All monitor endpoints require authentication.

  Method   Endpoint                    Description
  -------- --------------------------- -------------------------------
  GET      `/api/monitors`             Retrieves the user's monitors
  POST     `/api/monitors`             Creates a monitor
  POST     `/api/monitors/:id/check`   Runs a manual monitor check
  DELETE   `/api/monitors/:id`         Deletes a monitor

### Dashboard and Analytics

  -----------------------------------------------------------------------------
  Method                  Endpoint                      Description
  ----------------------- ----------------------------- -----------------------
  GET                     `/api/dashboard/summary`      Retrieves dashboard
                                                        statistics

  GET                     `/api/monitors/:id/history`   Retrieves monitor check
                                                        history

  GET                     `/api/monitors/:id/stats`     Retrieves monitor
                                                        uptime and
                                                        response-time
                                                        statistics
  -----------------------------------------------------------------------------

## Project Structure

``` text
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
├── docker-compose.yml
├── .gitignore
└── README.md
```

## Known Limitations

-   Scheduled checks currently execute sequentially, so a slow endpoint
    can delay subsequent checks.
-   Check history is retained indefinitely; automated cleanup is not
    implemented.
-   All monitors currently use the same one-minute checking interval.
-   The backend monitoring helper currently permits only GET and HEAD
    requests.
-   The current CI workflow does not include automated unit,
    integration, or end-to-end tests.
-   Email recovery notifications for UP transitions are not currently
    implemented.
-   Production deployment depends on the configured Vercel and Render
    integrations.

## Future Improvements

-   [ ] Add rate limiting to authentication and monitor routes.
-   [ ] Add automated backend unit and integration tests.
-   [ ] Introduce controlled parallel execution for scheduled checks.
-   [ ] Support configurable monitoring intervals.
-   [ ] Add automated cleanup for old monitoring history.
-   [ ] Add response-time and uptime trend charts.
-   [ ] Add recovery email notifications when a service returns UP.
-   [ ] Improve monitoring scalability and reliability.

## Recently Completed

-   [x] Implemented JWT-based user authentication.
-   [x] Added API monitoring and scheduled background checks.
-   [x] Implemented dashboard statistics and monitoring history.
-   [x] Added email alerts for UP-to-DOWN transitions.
-   [x] Implemented SSRF protection for outbound monitoring requests.
-   [x] Added monitor status badges and dashboard improvements.
-   [x] Containerized frontend and backend using Docker.
-   [x] Added Docker Compose networking and health checks.
-   [x] Implemented GitHub Actions CI for backend and frontend
    validation.
-   [x] Added Docker image build validation to CI.
-   [x] Deployed frontend on Vercel.
-   [x] Deployed backend on Render.
-   [x] Connected production database using MongoDB Atlas.

## Feedback and Contributions

APIWatch is an ongoing learning and development project.

Suggestions, bug reports, and contributions are welcome. Feel free to
open an issue in the GitHub repository.

**Built by [Abhishek Kumar](https://github.com/immaabhishek)**

[GitHub Repository](https://github.com/immaabhishek/apiwatch) \| [Live
Demo](https://apiwatch-chi.vercel.app/)
