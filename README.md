# To-Do App Backend (English)

Simple REST API built with **Node.js, Express, and MongoDB (Mongoose)**.

## Endpoints
- `GET  /api/tasks` – list all tasks
- `POST /api/tasks` – create a new task
- `PUT  /api/tasks/:id` – update a task (e.g., toggle `completed`)
- `DELETE /api/tasks/:id` – delete a task

## Quickstart

1) Copy `.env.example` to `.env` and set your **MongoDB Atlas** URI:
```
MONGODB_URI=your_mongodb_atlas_connection_string
PORT=4000
```

2) Install and run:
```bash
npm install
npm run dev
```

> The server runs on http://localhost:4000
