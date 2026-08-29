# 🚀 Job Portal Platform

![React](https://img.shields.io/badge/React-18.x-blue?logo=react)
![Vite](https://img.shields.io/badge/Vite-6.x-646CFF?logo=vite)
![Node.js](https://img.shields.io/badge/Node.js-18+-339933?logo=node.js)
![Express](https://img.shields.io/badge/Express-4.x-000000?logo=express)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript)
![License](https://img.shields.io/badge/License-MIT-green)

A modern, full-stack **Job Portal & Career Management System** built with React, Vite, Node.js, and Express. The platform connects job seekers with hiring companies, featuring an interactive candidate application portal, an admin & recruiter management dashboard, and robust backend RESTful web services.

---

## 🌟 Key Features

### 👤 Candidate Web Application (`/frontend`)
- **Job Discovery & Search**: Filter jobs by role, company, location, salary range, and job type.
- **Detailed Job Pages**: In-depth job descriptions, requirements, perks, and direct application workflows.
- **Interview Preparation Bank**: Curated technical and HR interview questions organized by target company and job role.
- **Bookmark & Save Jobs**: Save top job listings for later review and easy application.
- **User Profile Management**: View and edit user details, qualifications, and saved preferences.
- **Responsive UI**: Sleek, mobile-friendly interface powered by custom CSS & React icons.

### 🛡️ Admin & Recruiter Dashboard (`/admin`)
- **Dashboard Metrics**: Real-time overview of active job listings, total applications, and registered companies.
- **Job Postings Management**: Create, edit, publish, and delete job openings with structured details.
- **Applicant Tracking System (ATS)**: Review candidate applications, status updates, and candidate profiles.
- **Company Management**: Onboard new hiring companies, maintain company profiles, and brand assets.
- **Interview Q&A Management**: Add and maintain interview question banks for candidates.

### ⚙️ Backend REST API (`/backend`)
- **User & Authentication Controllers**: Secure user registration, authentication, and role routing.
- **Job Controllers**: Full CRUD operations for job posts, category filtering, and search queries.
- **Interview Question Controllers**: Endpoints for company-wise and role-wise question retrieval.
- **Email Service Utility**: Email notifications for application updates and candidate alerts.

---

## 🏗️ Project Architecture & Structure

```
Job_Portal/
├── 📁 admin/                  # Admin & Recruiter Portal (Vite + React)
│   ├── 📁 public/            # Admin static assets
│   └── 📁 src/
│       ├── 📁 assets/        # Styles, icons, and hero illustrations
│       └── 📁 components/    # AddJobs, Companies, ListJobs, ViewApplicants, Question Manager
├── 📁 backend/                # RESTful API Backend (Node.js + Express)
│   ├── 📁 controllers/       # user, job, and interview controllers
│   ├── 📁 models/            # Database schemas & data models
│   └── 📁 utils/             # emailService, helpers, and test data
└── 📁 frontend/               # Candidate Web App (Vite + React)
    ├── 📁 public/            # Public media & logo assets
    └── 📁 src/
        ├── 📁 assets/        # Banner videos, company logos, style modules
        └── 📁 components/    # Banner, FindJob, JobDetails, InterviewQuestion, Auth, Profile
```

---

## 🛠️ Tech Stack

- **Frontend & Admin**: React 18, Vite, React Router DOM, Lucide React / React Icons, Vanilla CSS
- **Backend API**: Node.js, Express.js, Cors, Nodemailer / Email Utilities
- **Data & Storage**: MongoDB Schemas / JSON Data Models

---

## ⚡ Getting Started

### Prerequisites
Make sure you have Node.js (v18 or higher) and npm installed.

```bash
node -v
npm -v
```

---

### 1️⃣ Backend Setup

```bash
cd backend
npm install
npm start
```
> The backend server starts listening for API requests on the designated port (default: `5000` or `8000`).

---

### 2️⃣ Admin Dashboard Setup

```bash
cd admin
npm install
npm run dev
```
> Access the Admin Dashboard at `http://localhost:5174` (or port specified by Vite).

---

### 3️⃣ Candidate Frontend Setup

```bash
cd frontend
npm install
npm run dev
```
> Access the Candidate Web Portal at `http://localhost:5173`.

---

## 📡 API Endpoints Overview

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/v1/user/register` | Register a new job seeker or recruiter |
| `POST` | `/api/v1/user/login` | Authenticate user and issue session token |
| `GET` | `/api/v1/job/get` | Retrieve all job listings with filters |
| `POST` | `/api/v1/job/post` | Post a new job (Admin/Recruiter) |
| `GET` | `/api/v1/interview/questions` | Fetch curated interview questions |

---

## 🤝 Contributing

Contributions are welcome! Feel free to open an Issue or submit a Pull Request.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for details.
