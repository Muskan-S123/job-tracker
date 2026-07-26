# Job Tracker

A full-stack MERN application to track job applications which add, edit, and manage your job search in one place.

Live demo: job-tracker-seven-beta.vercel.app

## Features
- User authentication with JWT
- Create, read, update, and delete job applications
- Edit application details after creation
- Secure, credential-based access (each user sees only their own data)

## Tech Stack
- Frontend: React
- Backend: Node.js, Express
- Database: MongoDB
- Auth: JSON Web Tokens (JWT)
- Deployment: Vercel

## Getting Started
Prerequisites
- Node.js 
- MongoDB instance

## Installation
git clone https://github.com/Muskan-S123/Job-tracker.git
cd Job-tracker

cd server
npm install

cd ../client
npm install

## Environment Variables

Create a .env file in the server directory with:

MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
PORT=5000



## Running Locally
cd server
npm start

cd client
npm start
