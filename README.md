# KanMind Frontend Project

![KanMind Logo](assets/icons/logo_icon.svg)

KanMind Frontend is a lightweight Kanban project management interface built with **Vanilla JavaScript** (pure JavaScript without frameworks).

This frontend connects to the **KanMind REST API backend** built with Django and Django REST Framework. The application provides a simple and understandable user interface for managing boards, tasks, comments, and user interactions.

---

## Features

- **User Authentication**
  - User registration and login
  - Token-based authentication handling

- **Kanban Board Management**
  - View and manage project boards
  - Create and update board information

- **Task Management**
  - Create, edit, and delete tasks
  - Assign tasks to users
  - Manage task status, priority, and due dates

- **Comments**
  - Add and view comments on tasks

- **Responsive Interface**
  - Clean and simple layout
  - Designed for easy navigation and usability

---

## Tech Stack

- **Language:** JavaScript (Vanilla JS)
- **Markup:** HTML5
- **Styling:** CSS3
- **API Communication:** REST API
- **Backend Connection:** Django REST Framework API

---

## Requirements

Before running the frontend, make sure the following requirements are fulfilled:

- A running **KanMind Backend API**
- Visual Studio Code (recommended)
- Live Server extension or another local web server

The backend project is required because this frontend communicates with the KanMind REST API.

---

## Setup

### 1. Clone the Repository

```bash
git clone <repository-url>
cd KanMind_Frontend
```

### 2. Start the Backend

Make sure the KanMind Django backend is running.

Example:

```bash
python manage.py runserver
```

The API should be available at:

```
http://127.0.0.1:8000
```

### 3. Start the Frontend

Open the project in Visual Studio Code.

Start the application by opening the main `index.html` file with:

- Right click on `index.html`
- Select **Open with Live Server**

The frontend will now run in your browser.

---

## Project Structure

```
KanMind-Frontend/
│
├── assets/              # Images, icons and static files
├── pages/               # Application pages
├── shared/              # Shared CSS and JavaScript files
├── index.html           # Main entry point
└── README.md
```

---

## Backend Integration

The frontend communicates with the KanMind REST API.

The backend provides:

- Authentication and user management
- Board handling
- Task management
- Comment functionality
- Permission handling

Authentication requests use token-based authorization:

```http
Authorization: Token <your_token>
```

---

## Purpose of the Project

KanMind Frontend was created as a learning project to practice frontend development and API integration.

The project focuses on:

- Understanding frontend structure with Vanilla JavaScript
- Working with REST APIs
- Handling authentication flows
- Building interactive user interfaces without frameworks

---

## Disclaimer

This project is a private portfolio and learning project created for educational purposes only.

It is not intended for commercial use.

The developer does not assume any responsibility or liability for damages, data loss, or consequences resulting from the use of this project.

---

## Author

**KanMind Frontend Project**  

Created as part of the **Developer Akademie learning program**.
Developed for educational purposes to practice frontend development with Vanilla JavaScript and REST API integration.