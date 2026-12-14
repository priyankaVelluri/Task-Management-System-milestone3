# Task Management System (Node.js & MongoDB)

A beginner-friendly Task Management REST API built for Milestone Project 3 using Node.js, Express.js, MongoDB and Mongoose.

## Features

- Create, retrieve, update and delete tasks (CRUD)
- Validate task title, status, priority and due date
- Filter by status and priority
- Search tasks by title (case-insensitive)
- Sort by creation date or due date
- Task statistics: total, pending, in-progress and completed
- JSON responses and centralized error handling
- MongoDB persistence

## Technology stack

Node.js, Express.js, MongoDB Atlas, Mongoose, dotenv, cors, Nodemon and Postman.

## Requirements

- Node.js and npm installed
- MongoDB Atlas account (or a local MongoDB server)
- Postman for API testing

## Setup

1. Download and extract the project.
2. Open the extracted `task-management-system` folder in VS Code.
3. Open the VS Code terminal in that folder.
4. Install dependencies:

   ```bash
   npm install
   ```

5. Create a file named `.env` in the project root. Copy the contents of `.env.example` and replace the connection string with your own MongoDB connection string:

   ```env
   PORT=5000
   NODE_ENV=development
   MONGODB_URI=mongodb+srv://YOUR_USERNAME:YOUR_PASSWORD@YOUR_CLUSTER.mongodb.net/task_management?retryWrites=true&w=majority
   ```

   Do not share your `.env` file or commit it to GitHub. If your MongoDB password contains special characters, URL-encode them in the connection string.

6. Start the development server:

   ```bash
   npm run dev
   ```

7. Open `http://localhost:5000` in your browser. You should receive a JSON message confirming that the API is running.

## API endpoints

Base URL: `http://localhost:5000`

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Check server status |
| POST | `/api/tasks` | Create a task |
| GET | `/api/tasks` | Get all tasks |
| GET | `/api/tasks/:id` | Get one task |
| PATCH | `/api/tasks/:id` | Update a task |
| DELETE | `/api/tasks/:id` | Delete a task |
| GET | `/api/tasks?status=Pending` | Filter by status |
| GET | `/api/tasks?priority=High` | Filter by priority |
| GET | `/api/tasks?search=assignment` | Search title |
| GET | `/api/tasks?sort=latest` | Sort newest first |
| GET | `/api/tasks?sort=oldest` | Sort oldest first |
| GET | `/api/tasks?sort=dueDate` | Sort by nearest due date |
| GET | `/api/tasks/stats` | Get task counts |

Allowed status values: `Pending`, `In Progress`, `Completed`.

Allowed priority values: `Low`, `Medium`, `High`.

## Example create request

POST `/api/tasks` with Body → raw → JSON:

```json
{
  "title": "Complete Node.js Assignment",
  "description": "Build a REST API using Express",
  "priority": "High",
  "status": "Pending",
  "dueDate": "2026-12-20"
}
```

A title is required. Status defaults to `Pending` and priority defaults to `Medium`.

## Example update request

PATCH `/api/tasks/YOUR_TASK_ID`:

```json
{
  "status": "In Progress",
  "priority": "High"
}
```

## HTTP status codes

- `200` – Request successful
- `201` – Task created
- `400` – Invalid input or ID
- `404` – Task or route not found
- `500` – Internal server error

## Postman collection

Import `postman/Task-Management-System.postman_collection.json` into Postman. Set the collection variable `baseUrl` to `http://localhost:5000`. Create a task first, then copy its returned `_id` into the `taskId` collection variable before testing the single-task, update and delete requests.

## GitHub

Initialize Git and make meaningful commits as you complete each part. The milestone brief asks for at least 12 meaningful commits. Never commit `.env` or `node_modules`.

## Deployment

For deployment, create a MongoDB Atlas database, deploy this Node.js project on Render, Railway or another suitable host, and configure `MONGODB_URI`, `PORT` (if required by the host) and `NODE_ENV=production` as environment variables in the hosting dashboard. Add your live API URL here after deployment.

**Live API URL:** Not deployed yet.

## AI usage note

AI assistance was used to help draft and debug parts of the project. Review, test and understand every file before submission, and update this note to accurately describe the assistance used.

## Important

This is the backend REST API milestone. A frontend and user authentication are not mandatory according to the supplied project brief.
