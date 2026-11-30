
# CodeRecall – System Architecture

## 1. Architecture Overview

CodeRecall follows a modular client-server architecture.

The React frontend communicates with the Express backend through REST APIs.
The backend handles business logic and interacts with PostgreSQL through Prisma.

## 2. System Components

### Frontend
- Built using React and Vite.
- Displays dashboard, problems, solutions and revision schedules.
- Communicates with backend APIs using HTTP requests.

### Backend
- Built using Node.js and Express.
- Exposes REST API endpoints.
- Validates requests and executes business logic.
- Handles problem management and revision scheduling.

### Database
- PostgreSQL stores application data.
- Prisma ORM manages database access and migrations.

## 3. High-Level Request Flow

1. User performs an action in the React application.
2. Frontend sends an HTTP request to the Express API.
3. Express route passes the request to the appropriate controller.
4. Controller invokes the relevant service.
5. Service interacts with PostgreSQL through Prisma.
6. Backend returns a response to the frontend.
7. Frontend updates the user interface.

## 4. Main Data Domains

- Problems
- Solutions
- Topics
- Revision schedules
- Revision history

## 5. Revision Scheduling

The initial revision intervals are:

- Day 1
- Day 3
- Day 7
- Day 30

The backend will calculate upcoming revision dates and track completed revisions.

## 6. Engineering Principles

- Separation of concerns.
- Modular code organization.
- Input validation.
- Centralized error handling.
- Secure configuration management.
- Database migrations.
- Automated testing.
