# Students App

Simple student records app built with React Native, Expo, Node.js, Express, and MySQL.

This project demonstrates my ability to build a full-stack mobile application that reads academic data from a relational database and presents it through a clean API and UI.

## Why This Project Matters

- Built a complete full-stack app with mobile, API, and database layers
- Queried student data from MySQL with a lightweight Express backend
- Displayed student ID, name, and marks in a clear mobile interface
- Prioritized simplicity, clarity, and working software

## Project Structure

- `../students-frontend` - Expo React Native mobile UI
- `./` - Express and MySQL API layer
- `../../db/schema.sql` - shared MySQL schema and seed data

## What It Does

- Reads student records from MySQL
- Exposes them through `GET /students`
- Displays student ID, name, and marks in the mobile app

## API

- Port: `4006`
- Endpoint: `GET /students`

## Tech Stack

- Frontend: React Native, Expo
- Backend: Node.js, Express
- Database: MySQL
- Connection layer: `mysql2`

## Run It

1. Import `../../db/schema.sql` into MySQL
2. Add database values in `.env`
3. Start backend:

```bash
npm install
npm start
```

4. Start frontend from `../students-frontend`:

```bash
npm install
npm start
```

## Recruiter Note

This app reflects strong fundamentals: clean API work, database integration, and a usable mobile frontend. I build with clarity first so teams can move fast without confusion.
