# FullStack Intern Coding Challenge

## Tech Stack
- Backend: Express.js
- Database: PostgreSQL
- Frontend: React.js

## Features
- User roles: Admin, User, Store Owner
- Authentication: JWT-based, single login system
- Admin dashboard: add/view users and stores, dashboard stats, sorting/filtering, user detail view
- User dashboard: view/search stores, submit/modify ratings, password update
- Store owner dashboard: view users who rated, average rating, password update
- Form validation for all fields
- Responsive, modern UI

## Setup Instructions

### 1. Backend
- Navigate to `/backend`
- Install dependencies:
  ```
  npm install
  ```
- Create `.env` file (see example in `/backend/.env`)
- Start server:
  ```
  npm start
  ```

### 2. Database
- Install PostgreSQL
- Run the SQL script in `/db/init.sql` to create tables

### 3. Frontend
- Navigate to `/frontend`
- Install dependencies:
  ```
  npm install
  ```
- Create `.env` file (see example in `/frontend/.env`)
- Start React app:
  ```
  npm start
  ```

## Usage
- Access the frontend at `http://localhost:3000`
- Register/login as user, owner, or admin
- Admin can add users/stores, view stats, sort/filter tables, and view user details
- Users and owners can update their password from their dashboard

## Notes
- All tables support sorting/filtering
- All forms have validation and error handling
- Follow best practices for deployment and environment configuration

---
For any issues, check your environment variables and database connection settings.
