🚀 Placement Tracker Backend

A backend API for a Placement Tracker application with secure user authentication using JWT.

---

📌 Features

* 🔐 User Registration with password hashing (bcrypt)
* 🔑 Secure Login with JWT Authentication
* 🛡️ Protected Routes (only accessible with valid token)
* 🌐 RESTful API built with Express.js
* ☁️ MongoDB Atlas for cloud database

---

🛠️ Tech Stack

* Node.js
* Express.js
* MongoDB (Mongoose)
* JSON Web Token (JWT)
* bcryptjs

---

📂 Project Structure

backend/
│── config/          # Database connection
│── controllers/     # Business logic
│── middleware/      # Auth middleware
│── models/          # Mongoose schemas
│── routes/          # API routes
│── server.js        # Entry point
│── .env             # Environment variables (not uploaded)
│── package.json

---

⚙️ Installation & Setup

 1️⃣ Clone the repository

```bash
git clone https://github.com/your-username/placement-tracker-backend.git
cd placement-tracker/backend
```

 2️⃣ Install dependencies

```bash
npm install
```

 3️⃣ Create `.env` file

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

 4️⃣ Run the server

```bash
npm run dev
```

Server will run on:

```text
http://localhost:5000
```

---

📡 API Endpoints

 📝 Register User

```http
POST /api/auth/register
```

 🔐 Login User

```http
POST /api/auth/login
```

 🔒 Protected Route

```http
GET /api/protected
```

---

🔑 Authentication

* After login, a JWT token is returned
* Pass token in headers:

```http
Authorization: Bearer <your_token>
```

---

🧠 Learning Highlights

* Built secure authentication system
* Implemented JWT-based authorization
* Structured backend using MVC pattern
* Connected Node.js app to cloud database (MongoDB Atlas)

---

📌 Future Improvements

* Add frontend (React)
* Add role-based authentication
* Add company tracking features
* Deploy to cloud (Render / Railway)

---

👨‍💻 Author

**Yashwanth Paidimarri**

---

⭐ If you like this project, consider giving it a star!
