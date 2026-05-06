# Team Task Manager (Full-Stack)

A Cloud-Based Task Manager web application designed to streamline team task management, assign tasks, and track progress with role-based access.

## 🚀 Submission Links
- **Live URL**: `[INSERT RAILWAY URL HERE]`
- **GitHub Repo**: `[INSERT GITHUB REPO URL HERE]`
- **Demo Video**: `[INSERT DEMO VIDEO URL HERE]` (2-5 min demo video)

---

## 📌 Assignment Details
**Goal:** Build a web app where users can create projects, assign tasks, and track progress with role-based access (Admin/Member).
**Timeline:** 1-2 days (8-12 hours)

### 🚀 Key Features

*   **Authentication (Signup/Login):** Secure user login and newly added self-registration process to allow new members to sign up.
*   **Project & Team Management:** Admin accounts can manage team members, change roles, activate/deactivate accounts, and oversee user activity. 
*   **Task Creation, Assignment & Status Tracking:** Create comprehensive tasks with priority levels, tracking stages (todo, in progress, completed), sub-tasks, and asset attachments. Users can modify task statuses and add comments.
*   **Dashboard:** Provides visual summaries of tasks, their individual statuses, priority distribution, and alerts.

### ⚙️ Requirements Met

*   **REST APIs + Database:** Implemented with Node.js, Express.js, and MongoDB (NoSQL) for highly efficient, scalable JSON storage.
*   **Proper Validations & Relationships:** Mongoose schemas enforce data integrity, type checking, and map complex relationships between Users, Tasks, and Notifications.
*   **Role-based Access Control:** Strict authorization middleware differentiating Admin controls (team modification, deleting tasks) and standard Member interactions (updating assigned tasks, reading notifications).

### 🌐 Deployment (Mandatory)
Built to be deployed and hosted using **Railway** ensuring a fully functional live application (App must be live and fully functional for selection).

---

## 🛠️ Technologies Used

### Frontend
- **React (Vite)**
- **Redux Toolkit** for robust state management
- **Tailwind CSS** & **Headless UI** for responsive, modern design

### Backend
- **Node.js** & **Express.js** for building fast REST APIs
- **MongoDB** & **Mongoose** for data storage and validation
- **JWT & bcryptjs** for secure, persistent authentication

---

## 📦 How to Run Locally

1. **Clone the repository**
2. **Setup Server:**
   ```bash
   cd server
   npm install
   # Add your .env file with MONGO_URI, JWT_SECRET, PORT
   npm run server
   ```
3. **Setup Client:**
   ```bash
   cd client
   npm install
   npm run dev
   ```
4. Access the development build at the displayed Vite localhost port (Ensure server is running on port 5000 to match API proxy).
