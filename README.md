# AI Smart Complaint Management System

## Project Overview
AI Smart Complaint Management System is a MERN stack application that allows users to register complaints, track complaint status, search complaints by location, and analyze complaints using AI.

---

## Features

- User Authentication (JWT + bcrypt)
- Register Complaint
- View Complaint List
- Update Complaint Status
- Search Complaint by Location
- AI Complaint Analysis
- AI-generated response and summary

---

## Tech Stack

### Frontend
- React.js
- Axios
- CSS

### Backend
- Node.js
- Express.js

### Database
- MongoDB Atlas

### AI Integration
- OpenRouter API
- GPT-3.5 Turbo

---

## Installation Steps

### Backend Setup

```bash
cd backend
npm install
npm run dev
```

### Frontend Setup

```bash
cd frontend
npm install
npm start
```

---

## Environment Variables

Create `.env` file in backend folder:

```env
MONGO_URI=your_mongodb_connection
OPENROUTER_API_KEY=your_api_key
```

---

## API Endpoints

### Complaint APIs

- POST /api/complaints
- GET /api/complaints
- PUT /api/complaints/:id
- GET /api/complaints/search

### Auth APIs

- POST /api/auth/signup
- POST /api/auth/login

---

## Author

Mandira Nirankari