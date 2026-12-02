# Schema Reference Project

A full-stack Express.js + MongoDB (Mongoose) + React application demonstrating a referenced relationship between User and Post documents.

## Features
- Connects to MongoDB with Mongoose.
- `User` schema: `name`, `email`.
- `Post` schema: `title`, `content`, and `user` reference to `User`.
- `POST /api/users` creates a user.
- `POST /api/posts` creates a post linked to a user.
- `GET /api/posts` returns posts with user information populated.
- React interface to create users, create posts, and view posts.

## Requirements
- Node.js 18 or newer
- A MongoDB database (MongoDB Atlas is easiest, or a local MongoDB server)

## 1. Configure MongoDB
For MongoDB Atlas:
1. Create a free cluster at https://www.mongodb.com/atlas.
2. Create a database user and password.
3. In Network Access, allow your current IP address.
4. Choose **Connect → Drivers** and copy the connection string.
5. Replace `<username>`, `<password>`, and the database name in the string.

In `backend/.env`, paste the connection string:
```env
PORT=5000
MONGODB_URI=mongodb+srv://YOUR_USERNAME:YOUR_PASSWORD@YOUR_CLUSTER/schema_reference?retryWrites=true&w=majority
```
Do not share your `.env` file or commit it to GitHub.

## 2. Start the backend
Open a terminal in the `backend` folder:
```bash
npm install
```
Copy `.env.example` to `.env` and add your MongoDB connection string. Then run:
```bash
npm run dev
```
The API runs at http://localhost:5000. Visit http://localhost:5000/api/health to check it.

## 3. Start the React frontend
Open a second terminal in the `frontend` folder:
```bash
npm install
npm run dev
```
Open the local URL printed by Vite (usually http://localhost:5173).

Keep both terminals running while using the application.

## API examples
Create user:
```http
POST http://localhost:5000/api/users
Content-Type: application/json

{"name":"Aarav Sharma","email":"aarav@example.com"}
```

Create post (use a real user `_id` returned by the create-user request):
```http
POST http://localhost:5000/api/posts
Content-Type: application/json

{"title":"My first post","content":"Hello from the Schema Reference app.","userId":"USER_ID_HERE"}
```

Get posts with populated user:
```http
GET http://localhost:5000/api/posts
```

## Project structure
```text
schema-reference-project/
├── backend/
│   ├── config/db.js
│   ├── controllers/
│   ├── models/User.js
│   ├── models/Post.js
│   ├── routes/
│   ├── .env.example
│   └── server.js
└── frontend/
    ├── src/
    │   ├── App.jsx
    │   ├── App.css
    │   └── main.jsx
    ├── index.html
    └── package.json
```

## Troubleshooting
- **MongoDB connection error:** check the URI, username/password, Atlas IP access list, and internet connection.
- **Invalid user ID:** create a user first, then select that user in the post form.
- **Port already in use:** change `PORT` in `backend/.env`, and update `VITE_API_URL` in `frontend/.env` if needed.
- This project requires a real MongoDB connection to save data. The ZIP does not contain database credentials.
