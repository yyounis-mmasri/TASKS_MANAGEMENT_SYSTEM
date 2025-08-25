#  Task Management System

A **web-based platform** designed to help **administrators and students** manage projects, tasks, progress tracking, and messaging in a responsive and interactive interface.  
Built with **React, Vite, Node.js, Express.js, MongoDB, and GraphQL**, the system ensures secure role-based access, real-time updates, and a modern user experience:contentReference[oaicite:1]{index=1}.

---

##  Features

###  Authentication
- Secure **Sign Up / Sign In** with JWT & role-based control.
- Admin vs Student signup (student requires university ID).
- Stay-signed-in option for seamless sessions.

###  Dark / Light Theme
- Theme toggle using `ThemeContext` + TailwindCSS.  
- Full UI support for both modes.

###  Dashboard
- **Admin** view: statistics & charts (projects, tasks, students, completed projects).  
- **Student** view: personal projects, tasks, and completion tracking.

###  Projects Management
- Admin can **add, filter, and delete projects**.  
- Projects filterable by status (`pending`, `in progress`, `completed`).  
- Confirmation dialogs with **SweetAlert2**.

###  Task Management
- Admin can **assign, update, delete** tasks.  
- Students see their own tasks and progress.  
- Role-specific permissions (only admins can reassign).

###  Chat (Future)
- Real-time messaging interface for communication between users.  

---

##  Technology Stack

| Layer        | Technology |
|--------------|------------|
| **Frontend** | React + Vite + Tailwind CSS |
| **Backend**  | Node.js + Express.js |
| **Database** | MongoDB (Atlas) + Mongoose |
| **Auth**     | JWT + Role-based access |
| **UI Theme** | Tailwind CSS (Dark/Light mode) |
| **Extras**   | SweetAlert2, Chart.js, GraphQL, Context API |

---

##  Database & GraphQL

### MongoDB Collections
- **Users** → stores student/admin data (username, role, universityId, hashed password).  
- **Projects** → project info, assigned students, status.  
- **Tasks** → tasks per student/project.  
- **Messages** → chat messages, sender/receiver, timestamps:contentReference[oaicite:2]{index=2}.  

### GraphQL Schema
- **Types:** User, Project, Task, Message.  
- **Queries:** fetch users, projects, tasks, messages.  
- **Mutations:** register/login, create/update tasks & projects, send messages.  
- **Subscriptions:** real-time chat notifications.  

---

##  Installation & Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/Task-Management-System.git
   cd Task-Management-System
