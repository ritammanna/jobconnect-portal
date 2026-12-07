# JobConnect 🚀 – Dynamic MERN Stack Job Portal

A full-stack, multi-role Job Portal built with the **MERN Stack (MongoDB, Express.js, React, Node.js)**, **Tailwind CSS**, and **Lucide Icons**, supporting end-to-end hiring workflows across Job Seekers, Recruiters, and Super Admins.

🔗 **Live Demo:** [jobconnect-portal-m6nc.vercel.app](https://jobconnect-portal-m6nc.vercel.app/)  
> **Tip for Reviewers:** Use the **1-click demo login buttons** on the Login page to test the **Job Seeker**, **Recruiter**, and **Super Admin** dashboards instantly without typing credentials. *(The backend is hosted on Render's free tier, so the first API request may take ~30–50 seconds to wake up.)*

---

## 🌟 Key Highlights & Features

### 🎭 Multi-Role System (RBAC — 3 User Roles)
- **👤 Job Seeker:** Dynamic profile with PDF resume upload, multi-filter job search, 1-click apply with cover note, live application lifecycle tracking (`Applied ➔ Under Review ➔ Shortlisted ➔ Interview Scheduled ➔ Accepted/Rejected`), interview meeting links, and saved/bookmarked jobs.
- **💼 Recruiter / Employer:** Company profile management with logo, post jobs with requirements and salary ranges, applicant review pipeline with resume preview, 1-click candidate shortlisting/rejection, and interview scheduling with Google Meet/Zoom links and in-app candidate notifications.
- **🛡️ Super Admin:** Platform analytics (seekers, recruiters, companies, applications, interview metrics), user management (search, filter, block/unblock, delete), job moderation (feature/delete listings), and company verification badges.

### ⚡ End-to-End Dynamic Architecture
- Every listing, stat, filter, application status, and notification is persisted in **MongoDB** via **Express REST APIs** with JWT authentication and role-based access control (`RBAC`).
- Instant **1-click test login** buttons on the login screen for quick evaluation across all roles.

---

## 📁 Project Structure

```text
jobconnect-portal/
├── backend/
│   ├── config/
│   │   └── db.js                    # MongoDB connection (Atlas Cloud & local support)
│   ├── controllers/
│   │   ├── adminController.js       # Admin platform statistics and moderation
│   │   ├── applicationController.js # Application lifecycle & interview scheduling
│   │   ├── authController.js        # JWT registration, login, and role checks
│   │   ├── companyController.js     # Company profile & directory
│   │   ├── jobController.js         # Multi-filter search & job CRUD
│   │   └── profileController.js     # Candidate profile, skills & resume uploads
│   ├── middleware/
│   │   ├── auth.js                  # JWT token verification
│   │   ├── role.js                  # RBAC (Seeker, Recruiter, Admin)
│   │   └── upload.js                # Multer file upload for resumes
│   ├── models/
│   │   ├── Application.js           # Application schema with status tracking
│   │   ├── Company.js               # Company details & verification
│   │   ├── Job.js                   # Job postings with search indexes
│   │   ├── Notification.js          # In-app notification events
│   │   ├── Profile.js               # Seeker profile, skills & resume
│   │   ├── SavedJob.js              # Bookmarked jobs
│   │   └── User.js                  # User authentication schema
│   ├── routes/
│   ├── seed/
│   │   └── seedData.js              # Demo database seeder
│   ├── server.js                    # Express app entrypoint
│   ├── .env.example
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   └── common/
│   │   │       ├── Footer.jsx       # Footer component
│   │   │       ├── JobCard.jsx      # Job listing card
│   │   │       ├── Modal.jsx        # Accessible dialog modal
│   │   │       ├── Navbar.jsx       # Dynamic navigation with role badges
│   │   │       └── Toast.jsx        # Notification alert banners
│   │   ├── context/
│   │   │   └── AuthContext.jsx      # Global authentication & user state
│   │   ├── pages/
│   │   │   ├── admin/
│   │   │   │   └── AdminDashboard.jsx
│   │   │   ├── recruiter/
│   │   │   │   └── RecruiterDashboard.jsx
│   │   │   ├── seeker/
│   │   │   │   └── SeekerDashboard.jsx
│   │   │   ├── Companies.jsx        # Verified hiring companies directory
│   │   │   ├── Home.jsx             # Landing page & quick search
│   │   │   ├── JobDetail.jsx        # Detailed job view & application modal
│   │   │   ├── Jobs.jsx             # Dynamic multi-filter search feed
│   │   │   ├── Login.jsx            # Sign in with 1-click demo logins
│   │   │   └── Register.jsx         # Seeker / Recruiter registration
│   │   ├── services/
│   │   │   └── api.js               # Axios instance with JWT interceptor
│   │   ├── App.jsx                  # Protected routes & layout
│   │   ├── index.css                # Tailwind base styles
│   │   └── main.jsx
│   ├── .env.example
│   ├── tailwind.config.js
│   ├── vite.config.js
│   └── package.json
└── README.md
```

---

## 🛠️ Technology Stack

- **Frontend:** React.js, Vite, Tailwind CSS, Lucide Icons, Axios, React Router
- **Backend:** Node.js, Express.js, JWT Authentication, bcryptjs, Multer
- **Database:** MongoDB Atlas Cloud
- **Deployment:** Vercel (Frontend), Render (Backend API)
