
# CodeRecall – Product Requirements

## 1. Product Overview

CodeRecall is a personal DSA revision platform that helps developers
organize coding problems, preserve solution approaches, and revise
previously solved problems using spaced repetition.

## 2. Problem Statement

Developers frequently forget problem-solving approaches after solving
DSA problems. Existing bookmarks and notes do not provide a structured
revision workflow.

CodeRecall aims to solve this problem through a centralized problem
library and scheduled revision system.

## 3. Core Features

### Problem Management
- Add, view, edit and delete problems.
- Store problem title, URL, platform, topic and difficulty.
- Track problem-solving status.

### Solution Management
- Store Java and Python solutions.
- Save approaches and explanations.
- Record time and space complexity.
- Maintain personal mistakes and notes.

### Revision Management
- Schedule revisions at Day 1, 3, 7 and 30.
- Track completed revisions.
- Display upcoming and overdue revisions.
- Maintain revision history.

### Dashboard
- Total problems solved.
- Easy, Medium and Hard distribution.
- Topic-wise progress.
- Revisions due today.

### Search and Filtering
- Search by problem title.
- Filter by topic, difficulty, platform and status.

## 4. Technology Stack

- Frontend: React, Vite, Tailwind CSS
- Backend: Node.js, Express
- Database: PostgreSQL
- ORM: Prisma
- Version Control: Git and GitHub

## 5. Quality Requirements

- Responsive user interface.
- Secure handling of credentials.
- Input validation and consistent error handling.
- Maintainable and modular architecture.
- Automated tests for important functionality.
- Reliable database persistence.
