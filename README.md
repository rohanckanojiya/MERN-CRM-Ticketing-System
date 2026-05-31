# MERN CRM Ticketing System

A full-stack **CRM Support Ticketing System** built using the **MERN Stack (MongoDB, Express.js, React.js, Node.js)**.

Users can create support tickets, search tickets, filter by status, update ticket status, and add notes.

---

## Features

* Create support tickets
* View all tickets
* Search tickets
* Filter tickets by status
* View ticket details
* Update ticket status
* Add notes to tickets
* REST API backend
* MongoDB database integration

---

## Tech Stack

### Frontend

* React.js
* React Router DOM
* Axios
* CSS

### Backend

* Node.js
* Express.js
* Mongoose
* Dotenv
* CORS

### Database

* MongoDB

---

## Project Structure

```txt
crm-ticketing-system
│
├── backend
│   ├── config
│   │   └── db.js
│   ├── controllers
│   │   └── ticketController.js
│   ├── models
│   │   └── Ticket.js
│   ├── routes
│   │   └── ticketRoutes.js
│   ├── server.js
│   └── package.json
│
└── frontend
    ├── src
    │   ├── api
    │   ├── components
    │   ├── pages
    │   ├── App.js
    │   └── index.js
    └── package.json
```

---

## Installation

### Clone Repository

```bash
git clone YOUR_GITHUB_REPO_URL
cd crm-ticketing-system
```

---

## Backend Setup

Go into backend folder:

```bash
cd backend
```

Install dependencies:

```bash
npm install
```

Create `.env` file:

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/supportCRM
```

Run backend server:

```bash
npm run dev
```

Backend runs on:

```txt
http://localhost:5000
```

---

## Frontend Setup

Open another terminal:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Run frontend:

```bash
npm start
```

Frontend runs on:

```txt
http://localhost:3000
```

---

## API Endpoints

### Create Ticket

```http
POST /api/tickets
```

### Get All Tickets

```http
GET /api/tickets
```

### Get Single Ticket

```http
GET /api/tickets/:id
```

### Update Ticket

```http
PUT /api/tickets/:id
```

---

## Example Ticket Object

```json
{
  "ticketId":"TKT-1",
  "customerName":"Rohan",
  "customerEmail":"rohan@email.com",
  "subject":"Login Issue",
  "description":"Cannot login to dashboard",
  "status":"Open"
}
```

---

## Deployment

### Frontend

Deploy using **Vercel**

### Backend

Deploy using **Render**

### Database

Use **MongoDB Atlas**

---

## Future Improvements

* JWT Authentication
* Role-Based Access
* Dashboard Analytics
* Email Notifications
* Delete Ticket Feature

---

## Author

**Roshan Kanojiya**

Built using MERN Stack.

