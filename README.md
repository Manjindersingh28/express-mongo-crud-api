# 🚀 Express MongoDB CRUD API

A simple RESTful API built using **Node.js**, **Express**, and **MongoDB (Mongoose)**.  
This project demonstrates full **CRUD operations (Create, Read, Update, Delete)** for managing user data.  
It uses **Nodemon** for automatic server restarts during development.

---

## 🛠 Tech Stack

- **Node.js** – Runtime environment
- **Express.js** – Web framework
- **MongoDB** – NoSQL database
- **Mongoose** – ODM for MongoDB
- **Nodemon** – Development tool for auto-restart

---

## 📦 Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/Manjindersingh28/express-mongo-crud-api.git
   cd express-mongo-crud-api
   ```
2. **Install dependencies**
   npm install nodemon dotenv mongoose express
3. **Create a .env file**
   MONGO_URI=mongodb://127.0.0.1:27017/crud_practice
   PORT=3000
4. **Run the server**
   npm start # Starts normally
   npm run dev # Starts with Nodemon (recommended for development)

| Method     | Endpoint         | Description       |
| ---------- | ---------------- | ----------------- |
| **POST**   | `/api/users`     | Create a new user |
| **GET**    | `/api/users`     | Get all users     |
| **PUT**    | `/api/users/:id` | Update a user     |
| **DELETE** | `/api/users/:id` | Delete a user     |
