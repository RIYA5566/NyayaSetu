<p align="center">
  <h1 align="center">⚖️ NyayaSetu — Justice with Dignity</h1>
  <p align="center">
    A digital platform for transparent and efficient disbursement of relief funds to victims under the <strong>Prevention of Atrocities Act (PoA)</strong> &amp; related legislations via <strong>Direct Benefit Transfer (DBT)</strong>.
  </p>
  <p align="center">
    <img src="https://img.shields.io/badge/SIH_2025-Grand_Finale-orange?style=for-the-badge" alt="SIH 2025" />
    <img src="https://img.shields.io/badge/React_18-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" />
    <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js" />
    <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
    <img src="https://img.shields.io/badge/License-Apache_2.0-blue?style=for-the-badge" alt="License" />
  </p>
</p>

---

## 🎯 Problem Statement

Victims under the **SC/ST Prevention of Atrocities Act** and the **Protection of Civil Rights Act** often face significant delays in receiving relief and rehabilitation funds. The current manual process suffers from:

- ❌ Lack of transparency in fund tracking
- ❌ Multi-level bureaucratic delays
- ❌ No real-time status updates for victims
- ❌ Fragmented data across departments

**NyayaSetu** solves this by digitizing the entire workflow — from case registration to fund disbursement — ensuring speed, accountability, and dignity for every victim.

---

## ✨ Key Features

### 👤 Victim Portal
- Online relief fund application with guided form wizard
- Document upload with secure cloud storage (Google Drive integration)
- Real-time case status tracking
- Emergency fund request capability

### 👮 Officer Portal
- Comprehensive case review & management dashboard
- Document verification workflow
- Case approval / escalation pipeline
- Workload analytics

### 🏛️ Ministry Dashboard
- Bird's-eye view analytics & KPIs
- State/district-wise performance metrics
- Fund utilization reports with interactive charts (Recharts)
- Policy compliance monitoring

### 📢 Grievance Management
- File & track complaints against delays
- Grievance ticket system with status tracking
- Escalation matrix for unresolved issues

### 💰 Financial Portal
- End-to-end fund disbursement tracking
- DBT integration for direct bank transfers
- Audit trail for every transaction

### 🔍 Transparency Hub
- Public access to anonymized case statistics
- Fund utilization dashboards
- Performance scorecards by region

### 🤖 AI Chatbot
- Built-in conversational assistant for legal guidance
- FAQ support for victims navigating the system

### 🔐 Authentication & Security
- JWT-based authentication
- Role-based access control (Victim / Officer / Ministry)
- Password recovery via email (SendGrid)

---

## 🛠️ Tech Stack

| Layer          | Technology                                                                 |
|----------------|---------------------------------------------------------------------------|
| **Frontend**   | React 18, Vite 5, TailwindCSS 3, Shadcn/UI, Radix UI, Lucide Icons      |
| **Backend**    | Node.js, Express.js 4, Mongoose ODM                                       |
| **Database**   | MongoDB                                                                   |
| **Auth**       | JSON Web Tokens (JWT), bcrypt.js                                          |
| **File Storage** | Google Drive API, Multer                                                |
| **Email**      | SendGrid                                                                  |
| **Charts**     | Recharts                                                                  |
| **Routing**    | React Router DOM v6                                                       |
| **State Mgmt** | TanStack React Query                                                     |

---

## 📁 Project Structure

```
NyayaSetu/
├── NyayaSetu-main/
│   ├── frontend/                   # React + Vite SPA
│   │   ├── src/
│   │   │   ├── components/         # Reusable UI components
│   │   │   │   ├── ui/             # Shadcn/Radix primitives
│   │   │   │   ├── Navbar.jsx
│   │   │   │   ├── Footer.jsx
│   │   │   │   ├── ChatbotWindow.jsx
│   │   │   │   ├── DocumentUpload.jsx
│   │   │   │   └── ...
│   │   │   ├── pages/              # Route-level pages
│   │   │   │   ├── Index.jsx           # Landing page
│   │   │   │   ├── VictimPortal.jsx    # Victim dashboard
│   │   │   │   ├── OfficerPortal.jsx   # Officer dashboard
│   │   │   │   ├── MinistryDashboard.jsx
│   │   │   │   ├── Grievances.jsx
│   │   │   │   ├── FinancialPortal.jsx
│   │   │   │   ├── Transparency.jsx
│   │   │   │   └── ...
│   │   │   ├── contexts/           # React context (Auth)
│   │   │   ├── services/           # API service layer
│   │   │   ├── hooks/              # Custom React hooks
│   │   │   └── lib/                # Utility functions
│   │   ├── index.html
│   │   ├── tailwind.config.js
│   │   ├── vite.config.js
│   │   └── package.json
│   │
│   ├── backend/                    # Express.js REST API
│   │   ├── server.js               # Entry point
│   │   ├── src/
│   │   │   ├── config/             # DB & app configuration
│   │   │   ├── controllers/        # Route handlers
│   │   │   ├── models/             # Mongoose schemas
│   │   │   │   ├── User.js
│   │   │   │   ├── Grievance.js
│   │   │   │   ├── GrievanceTicket.js
│   │   │   │   └── Document.js
│   │   │   ├── routes/             # API route definitions
│   │   │   ├── middleware/         # Auth & validation middleware
│   │   │   ├── services/           # Business logic (Google Drive, email)
│   │   │   └── utils/              # Helper utilities
│   │   ├── .env.example
│   │   └── package.json
│   │
│   ├── LICENSE                     # Apache 2.0
│   ├── SETUP.md                    # Quick setup guide
│   └── README.md                   # Inner README
│
└── README.md                       # ← You are here
```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** ≥ 18 LTS — [Download](https://nodejs.org/)
- **MongoDB** — [Install](https://www.mongodb.com/try/download/community) or use [MongoDB Atlas](https://www.mongodb.com/atlas)
- **Git** — [Download](https://git-scm.com/)

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/RIYA5566/NyayaSetu.git
cd NyayaSetu/NyayaSetu-main
```

### 2️⃣ Backend Setup

```bash
cd backend
cp .env.example .env        # Create your environment file
# Edit .env with your MongoDB URI, JWT secret, SendGrid key, etc.
npm install
npm run dev                  # Starts on http://localhost:5000
```

### 3️⃣ Frontend Setup

```bash
cd frontend
npm install
npm run dev                  # Starts on http://localhost:5173
```

### 4️⃣ Environment Variables

Create a `.env` file in `backend/` using the provided `.env.example`:

| Variable        | Description                        | Default                     |
|-----------------|------------------------------------|-----------------------------|
| `PORT`          | Backend server port                | `5000`                      |
| `MONGODB_URI`   | MongoDB connection string          | `mongodb://localhost:27017/nyayasetu` |
| `JWT_SECRET`    | Secret key for JWT signing         | —                           |
| `JWT_EXPIRE`    | Token expiration duration          | `7d`                        |
| `CORS_ORIGIN`   | Allowed frontend origin            | `http://localhost:5173`     |
| `MAX_FILE_SIZE` | Max upload size in bytes           | `5242880` (5 MB)            |
| `LOG_LEVEL`     | Logging verbosity                  | `debug`                     |

---

## 🏗️ Architecture

```
┌─────────────┐       HTTP/REST       ┌─────────────────┐       ┌───────────┐
│             │ ◄───────────────────► │                 │ ◄────►│  MongoDB  │
│   React     │                       │  Express.js     │       └───────────┘
│   Frontend  │                       │  Backend API    │
│   (Vite)    │                       │                 │ ◄────►┌───────────┐
│             │                       │  • Auth (JWT)   │       │  Google   │
└─────────────┘                       │  • File Upload  │       │  Drive    │
                                      │  • Grievances   │       └───────────┘
                                      │  • DBT Logic    │
                                      └─────────────────┘ ◄────►┌───────────┐
                                                                │ SendGrid  │
                                                                │  (Email)  │
                                                                └───────────┘
```

---

## 📜 API Endpoints

| Method   | Endpoint                     | Description                  | Auth     |
|----------|------------------------------|------------------------------|----------|
| `POST`   | `/api/auth/register`         | Register a new user          | Public   |
| `POST`   | `/api/auth/login`            | Login & receive JWT          | Public   |
| `POST`   | `/api/auth/forgot-password`  | Request password reset email | Public   |
| `GET`    | `/api/grievances`            | List grievances              | Protected|
| `POST`   | `/api/grievances`            | File a new grievance         | Protected|
| `GET`    | `/api/grievances/:id`        | Get grievance details        | Protected|
| `PATCH`  | `/api/grievances/:id`        | Update grievance status      | Officer  |
| `POST`   | `/api/documents/upload`      | Upload case documents        | Protected|
| `GET`    | `/api/documents/:id`         | Retrieve a document          | Protected|

---

## 🧪 Scripts Reference

### Frontend (`/frontend`)

| Script           | Command            | Description                |
|------------------|--------------------|----------------------------|
| Development      | `npm run dev`      | Start Vite dev server      |
| Production Build | `npm run build`    | Build for production       |
| Preview Build    | `npm run preview`  | Preview production build   |
| Lint             | `npm run lint`     | Run ESLint checks          |

### Backend (`/backend`)

| Script           | Command            | Description                |
|------------------|--------------------|----------------------------|
| Development      | `npm run dev`      | Start with nodemon (HMR)  |
| Production       | `npm start`        | Start production server    |

---

## 🤝 Contributing

Contributions are welcome! Here's how to get started:

1. **Fork** the repository
2. **Create** your feature branch: `git checkout -b feature/amazing-feature`
3. **Commit** your changes: `git commit -m "Add amazing feature"`
4. **Push** to the branch: `git push origin feature/amazing-feature`
5. **Open** a Pull Request

Please ensure your PR:
- Follows the existing code style
- Includes relevant documentation updates
- Doesn't break existing functionality

---

## 📄 License

This project is licensed under the **Apache License 2.0** — see the [LICENSE](./NyayaSetu-main/LICENSE) file for details.

---

## 🏆 Acknowledgements

- Developed for the **Smart India Hackathon (SIH) 2025 — Grand Finale**
- Built to support victims under the **SC/ST (Prevention of Atrocities) Act** and the **Protection of Civil Rights Act**
- Powered by the vision of **Digital India** for transparent governance

---

<p align="center">
  Made with ❤️ for <strong>Justice & Dignity</strong>
</p>
