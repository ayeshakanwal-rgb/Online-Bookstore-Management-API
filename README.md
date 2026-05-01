# 📚 Online Bookstore Management API

A RESTful API built using Node.js, Express, and MongoDB to manage an online bookstore. This API allows users to perform CRUD operations on books, along with search and pagination features.

---

## 🚀 Tech Stack

- Node.js
- Express.js
- MongoDB (Local)
- Mongoose
- Postman (for API testing)
- dotenv

---

## 📌 Features

- ✅ Create, Read, Update, Delete (CRUD) operations
- 🔍 Search books by author and genre
- 📄 Pagination support for large datasets
- ⚙️ Middleware for request logging
- ❌ Global error handling
- 📊 Proper HTTP status codes (200, 201, 400, 404)

---

## 📂 Project Structure
├── models/
│ └── Book.js
├── routes/
│ └── books.js
├── .env
├── server.js
├── package.json

## 🗃️ MongoDB Schema

Each book contains the following fields:

| Field           | Type    | Description                  |
|----------------|--------|------------------------------|
| title          | String | Required                     |
| author         | String | Required                     |
| genre          | String | Optional                     |
| price          | Number | Required                     |
| publishedDate  | Date   | Optional                     |
| inStock        | Boolean| Default: true                |

---

##  API Endpoints

###  Get All Books

GET /api/books
- Supports search & pagination:
  /api/books?author=J.K. Rowling&genre=Fantasy&page=1&limit=2
---
###  Get Single Book
GET /api/books/:id

###  Add New Book
POST /api/books

###  Update Book
PUT /api/books/:id
###  Delete Book
DELETE /api/books/:id

### Testing
All API endpoints were tested using Postman.

###  Installation & Setup
### Clone the repository:
- git clone https://github.com/ayeshakanwal-rgb/Online-Bookstore-Management-API.git
### Navigate to the project folder:
 - cd Online-Bookstore-Management-API
### Install dependencies:
- npm install
### Create a .env file:
   - PORT=5000
   - MONGO_URI=your_mongodb_connection_string
### Run the server:
- npm start

### or (for development):
- nodemon server.js

  ### API Base URL
  http://localhost:5000/api/books

 ###  Deployment Status
✅ Fully functional on local environment
❌ Not deployed yet (can be deployed on Vercel/Render)

### 👩‍💻 Author
Ayesha Kanwal
BS Computer Science – UET Peshawar

### Conclusion
This project demonstrates backend development skills including RESTful API design, database integration, middleware usage, and error handling using Node.js and MongoDB.
