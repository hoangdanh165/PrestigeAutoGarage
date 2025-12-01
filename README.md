# 🚗 Prestige Auto Garage

_A modern web application for car maintenance, repair service booking, and real-time customer–garage communication._

Prestige Auto Garage is a full-stack web application designed to streamline automotive service operations — from customer appointment booking to internal staff management and real-time messaging.  
It enhances both customer experience and garage workflow efficiency with automation, AI-assisted consulting, and seamless communication.

---

## ✨ Key Features

### 👨‍💼 For Customers

- **Online appointment booking** for car maintenance or repair
- **Smart chatbot assistant** for service consultation
  - Understands customer concerns
  - Suggests suitable services
  - Auto-redirects customers to booking page with **pre-filled information**
- **Appointment notifications** (status updates, reminders, confirmations)
- **View service details**, pricing, and garage info

---

### 🛠️ For Admin / Staff

- **Manage appointments**
  - View pending, upcoming, ongoing, completed bookings
  - Modify appointment time, status, or assigned technician
- **Manage service catalog**
  - Add/Edit/Delete maintenance or repair services
  - Configure pricing, duration, and descriptions
- **Real-time internal messaging system**
  - Staff ↔ Customer communication
  - Built using Node.js + WebSockets
- **Customer management**
- **Admin Dashboard for quick overview**

---

## 🧰 Tech Stack

### Backend (Django)

- Django REST Framework
- Authentication & authorization
- Services & appointment API
- ORM models with PostgreSQL
- Business logic for bookings & notifications
- Integration with chatbot module (optional future expansion)

### Frontend (React)

- Modern, responsive UI
- Booking workflow
- Service listing pages
- Real-time chat interface
- Admin dashboard & management pages

### Database

- **PostgreSQL**

### Real-Time Messaging (Node.js)

- Socket server using **WebSocket / Socket.IO**
- Staff ↔ Customer instant communication
- Conversation history stored in database

---

## 🏗️ System Architecture

```mermaid
flowchart LR
    User((Customer))
    Staff((Admin/Staff))

    React[React Frontend]
    Django[Django REST API]
    NodeWS[Node.js WebSocket Server]
    DB[(PostgreSQL)]

    User --> React
    Staff --> React

    React --> Django
    React <-- NodeWS

    Django --> DB
    NodeWS --> DB
```

---

## 🔧 Local Development Setup

Prestige Auto Garage is split into **three separate repositories**:

- Backend (Django + PostgreSQL)
- Frontend (React)
- WebSocket Server (Node.js, for real-time messaging)

You can run them all locally on your machine.

---

### 1️⃣ Backend – Django API

Clone and set up the backend API:

```bash
git clone https://github.com/yourname/GP-BE.git
cd backend
```

Install dependencies and configure environment:

```bash
pip install -r requirements.txt
cp .env.example .env
```

Apply migrations and start the server:

```bash
python manage.py migrate
python manage.py runserver 0.0.0.0:8000
```

### 2️⃣ Frontend – React App

Clone and set up the frontend:

```bash
git clone https://github.com/yourname/prestige-auto-garage-frontend.git
cd prestige-auto-garage-frontend
```

Install dependencies:

```bash
npm install
```

Configure environment (pointing to the backend & websocket URLs), e.g. in .env:

```bash
VITE_API_BASE_URL=http://localhost:8000
VITE_APP_WS_URL=http://localhost:8001
...
```

Start the development server

```bash
npm run dev
```

### 3️⃣ WebSocket Server – Node.js (Real-Time Messaging)

Clone and set up the WebSocket (messaging) server:

```bash
git clone https://github.com/yourname/prestige-auto-garage-websocket.git
cd prestige-auto-garage-websocket
```

Install dependencies:

```bash
npm install
```

Configure environment (e.g. .env):

```bash
PORT=4000
DB_URL=postgres://user:password@localhost:5432/prestige_auto_garage_db
```

Start the WebSocket server:

```bash
npm run dev
```

After all three are running:

```bash
Backend (Django API): http://localhost:8000

Frontend (React): http://localhost:3000

WebSocket Server (Node.js): ws://localhost:4000
```
