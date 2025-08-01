DigitalBrain 🧠
A full‑stack MERN (MongoDB • Express • React • Node.js) note‑taking application built by following the freeCodeCamp tutorial (YouTube video ID: F9gB5b4jgOI).

DigitalBrain helps users create, view, edit, and delete notes using a clean React frontend and Node.js/Express backend with MongoDB persistence.


Motivation & Purpose
Built as a hands‑on practice project following the freeCodeCamp MERN stack tutorial, focusing on building a notes app from scratch.

The goal: apply core CRUD operations, connect a React UI with an Express/MongoDB backend, and experience full‑stack workflow firsthand.

What it solves: provides a simple yet complete notes interface to reinforce understanding of REST APIs, frontend/backend communication, and state management.

Tech Stack
Frontend: React (Create React App or Vite)

Backend: Node.js with Express.js

Database: MongoDB (Atlas or local) via Mongoose

API requests via Axios or native fetch

Optional: Nodemon for development, CORS, dotenv for environment variables

Features
Create new notes with title & content

Read and display all notes in a grid layout

Update existing notes inline or via a form

Delete notes

Form validation (title/content required)

Responsive and mobile‑friendly UI

(Optional) Deployment scripts for hosting on platforms like Heroku, Vercel, or Render

Installation & Setup
Backend
bash
Copy
Edit
cd server
npm install
cp .env.example .env
# update .env with your MongoDB connection string
npm run dev  # or nodemon index.js
Frontend
bash
Copy
Edit
cd client
npm install
npm start
To deploy (optional)
Build client: npm run build

Serve via Express or host separately on frontend hosting (e.g. Vercel, Netlify)

Backend deployment to platforms like Heroku or Render with environment variables

Project Structure
pgsql
Copy
Edit
DigitalBrain/
├── client/             # React frontend
│   ├── src/
│   │   ├── components/
│   │   └── App.jsx
│   └── package.json
└── server/             # Express backend
    ├── models/         # Mongoose schemas
    ├── routes/
    ├── controllers/
    ├── index.js
    └── package.json
client/ contains React UI: form components, note list, routing

server/ contains Express server, note routes (GET, POST, PUT, DELETE), and DB connection

Usage
Navigate to project root and start server and client

On the frontend, use the form on the left to add notes

Notes display in grid; click a note to edit or hit delete

All actions sync in real‑time with MongoDB

API Endpoints
Method	Endpoint	Description
GET	/api/notes	Retrieve all notes
POST	/api/notes	Create a new note
PUT	/api/notes/:id	Update existing note
DELETE	/api/notes/:id	Delete a note


Future Improvements
Add user authentication (login/signup) so notes are user-specific

Implement tokens/JWT and protected routes

Add tests (Jest, React Testing Library, Postman/Newman tests)

Feature for attaching images or tagging notes
