# User Management System (Express + MongoDB + EJS)

A full-stack Node.js web application for user management supporting full CRUD (Create, Read, Update, Delete) operations with MongoDB, Mongoose, Express, and EJS views.

## 🚀 Features

- **Create User**: Add new users with `name`, `email`, and an `image` URL.
- **Read Users**: Display all registered users in styled cards.
- **Update User**: Edit existing user details easily.
- **Delete User**: Remove users from the database.
- **Dynamic Views**: Rendered using EJS (Embedded JavaScript templates).

## 🛠️ Tech Stack

- **Backend**: Node.js, Express.js
- **Database**: MongoDB & Mongoose ORM
- **Frontend / Templating**: EJS, HTML5, Custom CSS
- **Dev Server**: Nodemon

## 📁 Project Structure

```text
proj/
├── models/
│   └── user.js         # Mongoose User schema & DB connection
├── public/             # Static files (CSS, client JS, assets)
├── views/              # EJS Templates
│   ├── index.ejs       # Home / Create User page
│   ├── read.ejs        # User listing page
│   └── edit.ejs        # Edit User page
├── app.js              # Express app configuration & routes
├── package.json        # Dependencies and scripts
└── README.md
```

## ⚙️ Prerequisites

Make sure you have the following installed on your machine:
- [Node.js](https://nodejs.org/) (v14 or higher)
- [MongoDB Community Server](https://www.mongodb.com/try/download/community) running locally on port `27017`

## 🏃 Getting Started

1. **Clone the repository**:
   ```bash
   git clone <YOUR_GITHUB_REPOSITORY_URL>
   cd proj
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Ensure MongoDB is running**:
   Make sure MongoDB service is active on `mongodb://127.0.0.1:27017`.

4. **Start the application**:
   - Using nodemon:
     ```bash
     npx nodemon app.js
     ```
   - Or standard node:
     ```bash
     node app.js
     ```

5. **Open in browser**:
   Navigate to `http://localhost:3000`

## 📄 License

This project is licensed under the ISC License.
