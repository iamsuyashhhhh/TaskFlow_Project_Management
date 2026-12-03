# 🚀 TaskFlow — Project Management System

<p align="center">
  <b>A full-stack project management platform for organizing projects, managing tasks, and tracking progress.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Frontend-React-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React"/>
  <img src="https://img.shields.io/badge/Backend-Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js"/>
  <img src="https://img.shields.io/badge/API-Express.js-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express.js"/>
  <img src="https://img.shields.io/badge/Database-MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB"/>
  <img src="https://img.shields.io/badge/Language-JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"/>
</p>

<p align="center">
  📋 Project Management &nbsp; • &nbsp;
  ✅ Task Tracking &nbsp; • &nbsp;
  📊 Progress Monitoring &nbsp; • &nbsp;
  🔌 REST API
</p>

---

## 📌 Overview

**TaskFlow** is a full-stack Project Management System developed during a **hackathon** to help teams organize projects, manage tasks, and track progress efficiently.

The application follows a **separated frontend and backend architecture**, making the system easier to maintain, develop, and extend.

Users can create projects, manage tasks, update task statuses, and monitor project progress through a centralized interface.

### 🎯 What This Project Demonstrates

* Full-stack web application development
* React frontend development
* Node.js and Express.js backend development
* RESTful API architecture
* MongoDB database integration
* Client–server separation
* CRUD-based project and task management
* Team collaboration and rapid development during a hackathon

---

## ✨ Features

### 📁 Project Management

* Create and manage multiple projects
* Organize tasks within individual projects
* Track project-related activity

### ✅ Task Management

* Create and manage tasks
* Assign tasks to users
* Update task information
* Track task status
* Manage tasks across different projects

### 📊 Progress Tracking

Tasks can be tracked through different states:

```text
Pending → In Progress → Completed
```

This provides a simple way to understand the current state of project work.

---

## 🏗️ Application Architecture

TaskFlow uses a separated frontend and backend architecture:

```text
                    ┌─────────────────────┐
                    │     React Client    │
                    │                     │
                    │    User Interface   │
                    └──────────┬──────────┘
                               │
                               │ REST API
                               ▼
                    ┌─────────────────────┐
                    │   Node.js + Express │
                    │                     │
                    │ Routes / Controllers│
                    │       / Models      │
                    └──────────┬──────────┘
                               │
                               │
                               ▼
                    ┌─────────────────────┐
                    │       MongoDB       │
                    │                     │
                    │   Application Data  │
                    └─────────────────────┘
```

---

## 🛠️ Tech Stack

| Layer                 | Technologies                 |
| --------------------- | ---------------------------- |
| **Frontend**          | React, JavaScript, HTML, CSS |
| **Backend**           | Node.js, Express.js          |
| **Database**          | MongoDB                      |
| **API**               | REST API                     |
| **Development Tools** | npm, Git, GitHub             |
| **Configuration**     | dotenv                       |

---

## 📂 Project Structure

```text
project-management-main/
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── server.js
│   └── package.json
│
├── client/
│   ├── public/
│   ├── src/
│   └── package.json
│
├── .gitignore
└── README.md
```

The backend is organized into separate modules for:

* Routes
* Controllers
* Database models
* Configuration
* Server initialization

This structure helps keep the application modular and easier to maintain.

---

# 🖥️ Application Preview

## 📊 Dashboard

![Dashboard](Teams.jpeg)

## 📈 Project Analytics

![Project Analytics](project_analytics.jpeg)

## ✅ Project Tasks

![Project Tasks](projects_tasks.jpeg)

---

# ⚙️ Getting Started

## Prerequisites

Make sure the following are installed:

* Node.js
* npm
* MongoDB
* Git

---

## 1. Clone the Repository

```bash
git clone https://github.com/iamsuyashhhhh/TaskFlow_Project_Management.git
cd TaskFlow_Project_Management
```

---

## 2. Install Backend Dependencies

```bash
cd backend
npm install
```

---

## 3. Install Frontend Dependencies

Open a separate terminal:

```bash
cd client
npm install
```

---

# 🔐 Environment Setup

Create a `.env` file inside the `backend` directory:

```env
PORT=5000
MONGO_URI=your_database_connection_string
```

If the frontend requires an API URL, configure it according to the environment configuration used by the project.

> ⚠️ **Important:** Never commit your `.env` file, database credentials, API keys, or other secrets to GitHub.

---

# ▶️ Running the Application

## Start Backend

```bash
cd backend
npm start
```

The backend will run on the configured port.

## Start Frontend

In a separate terminal:

```bash
cd client
npm start
```

The frontend will start using the configured development server.

---

# 🧭 How It Works

```text
1. Start the backend server
          ↓
2. Start the React frontend
          ↓
3. Create a project
          ↓
4. Add and assign tasks
          ↓
5. Update task status
          ↓
6. Track project progress
```

---

# 🧠 Key Learning Outcomes

Building TaskFlow provided hands-on experience with:

* Full-stack application development
* React-based frontend development
* REST API development
* Express.js application structure
* MongoDB database integration
* Client–server communication
* CRUD operations
* Environment-based configuration
* Modular code organization
* Collaborative software development
* Rapid development and delivery in a hackathon environment

---

# 🏆 Hackathon Project

TaskFlow was developed as a **collaborative hackathon project** by a four-member development team.

The project involved working together under a limited timeline to design, develop, integrate, and present a functional full-stack application.

## 👥 Team

| Member             | Role                                                  |
| ------------------ | ----------------------------------------------------- |
| **Suyash Saxena**  | 🏆 Team Lead • Full-Stack Developer                   |
| **Tarun Chauhan**  | 💻 Full-Stack Developer                               |
| **Suraj Singh**    | 💻 Full-Stack Developer                               |
| **Shyam Vaderiya** | 💻 Full-Stack Developer • 🔐 Cybersecurity Enthusiast |

---

# 👨‍💻 Team Lead

### Suyash Saxena

**Team Lead • Full-Stack Developer • Computer Engineering Student**

As the **Team Lead**, I helped coordinate the development process and contributed to the technical implementation of the application throughout the hackathon.

### Responsibilities

* 🏆 Led the development team during the hackathon
* 🏗️ Contributed to the application architecture
* 💻 Contributed to frontend and backend development
* 🔗 Helped coordinate frontend, backend, and database integration
* 🤝 Collaborated with team members throughout development
* 🚀 Helped coordinate project delivery within the hackathon timeline

<p>
  <a href="https://github.com/iamsuyashhhhh">
    <img src="https://img.shields.io/badge/GitHub-Profile-181717?style=for-the-badge&logo=github" alt="GitHub"/>
  </a>
</p>

---

# 🔮 Future Improvements

Potential improvements for future versions include:

* 🔐 Authentication and authorization
* 👥 Role-based access control
* 🖱️ Drag-and-drop task management
* ☁️ Production deployment
* 🔔 Notifications and activity updates
* 📱 Further responsive UI improvements

---

# 🤝 Contributing

Contributions and suggestions are welcome.

```bash
# Fork the repository

# Create a feature branch
git checkout -b feature/your-feature

# Commit your changes
git commit -m "Add your feature"

# Push your branch
git push origin feature/your-feature
```

Then open a Pull Request.

---

# 📄 License

This project was developed as a hackathon project and is available for educational and portfolio purposes.

---

# ⭐ Support

If you found **TaskFlow** interesting, consider giving the repository a ⭐ on GitHub.

<p align="center">
  <b>Built with React, Node.js, Express.js & MongoDB</b>
  <br/>
  <sub>Hackathon Project • Team Collaboration • Full-Stack Development</sub>
</p>


## Screenshots

![Dashboard](Teams.jpeg)
![Projects](project_analytics.jpeg)
![Tasks](projects_tasks.jpeg)


---

## Future Improvements

- Authentication & authorization
- Role-based access
- Drag-and-drop task board
- Deployment support

---

## Contributors

suraj kumar singh(backend developer)
suyash saxena(database manager)
tarun chauhan(frontend)
shyam vaderiya(frontend)
---


