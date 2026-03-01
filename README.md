# Express Blog API

A RESTful Blog API built using Node.js and Express.js that supports full CRUD operations (Create, Read, Update, Delete) using an in-memory data store.

---

## 🚀 Features

- Get all blog posts
- Get a single post by ID
- Create a new post
- Update a post (partial update using PATCH)
- Delete a post
- JSON-based request & response handling

---

## 🛠 Tech Stack

- Node.js
- Express.js
- Body-Parser

---

## 📂 API Endpoints

### GET all posts
GET /posts

### GET single post
GET /posts/:id

### Create new post
POST /posts

### Update post
PATCH /posts/:id

### Delete post
DELETE /posts/:id

---

## ▶️ How to Run Locally

1. Clone the repository
2. Install dependencies:

   npm install

3. Start the server:

   node index.js

4. Open in browser or Postman:
   
   http://localhost:4000/posts

---

## 📌 Status

This project is built for learning and practicing REST API fundamentals.