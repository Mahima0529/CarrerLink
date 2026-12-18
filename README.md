<div align="center">

# CarrerLink

### Find the right role. Hire the right talent.

A full-stack MERN job portal connecting job seekers with employers through
profile-driven matching, smart job filters, application tracking, and automated
niche email alerts.

[![Live Demo](https://img.shields.io/badge/Live-Demo-2563eb?style=for-the-badge&logo=netlify&logoColor=white)](https://career-link-mahifoundation.netlify.app/)
[![React](https://img.shields.io/badge/React-19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)

[Live website](https://career-link-mahifoundation.netlify.app/) ·
[Report a bug](https://github.com/Mahima0529/CarrerLink/issues) ·
[Request a feature](https://github.com/Mahima0529/CarrerLink/issues)

</div>

---

## Screenshot

<div align="center">

<img src="https://kommodo.ai/i/YycNl6FXNe0A6HR95fkO" alt="CarrerLink jobs search and filtering page" width="900">

<strong>Browse jobs, search by keyword, and filter by city or niche.</strong>

</div>

---

## What you can do

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>🔎 Job Seekers</h3>
      <ul>
        <li>Search jobs by keyword, city, and niche</li>
        <li>Create a role-specific profile</li>
        <li>Upload a resume to Cloudinary</li>
        <li>Apply and track applications</li>
        <li>Receive matching niche job alerts</li>
      </ul>
    </td>
    <td width="33%" valign="top">
      <h3>🏢 Employers</h3>
      <ul>
        <li>Post detailed job listings</li>
        <li>Manage active job posts</li>
        <li>Review received applications</li>
        <li>Open candidate resumes and profiles</li>
        <li>Update account and password details</li>
      </ul>
    </td>
    <td width="33%" valign="top">
      <h3>⚙️ Automation</h3>
      <ul>
        <li>Match jobs to saved niches</li>
        <li>Run a scheduled newsletter cron</li>
        <li>Send personalized email alerts</li>
        <li>Prevent repeated job notifications</li>
      </ul>
    </td>
  </tr>
</table>

---

## Built with

| Area | Technology |
| --- | --- |
| Frontend | React 19, Vite, Redux Toolkit, React Router, Axios |
| Backend | Node.js, Express 5 |
| Database | MongoDB, Mongoose |
| Authentication | JWT cookies, bcrypt |
| Media | Cloudinary, Express File Upload |
| Email | Nodemailer, Node Cron |
| UI | CSS, React Icons, React Toastify |

<details>
<summary><strong>Show the application flow</strong></summary>

```mermaid
flowchart LR
    A[Visitor] --> B{Choose role}
    B -->|Job Seeker| C[Profile + Resume]
    B -->|Employer| D[Employer Account]
    C --> E[Search and Apply]
    D --> F[Post and Manage Jobs]
    E --> G[MongoDB]
    F --> G
    G --> H[Application Dashboard]
    G --> I[Job Niche Match]
    I --> J[Scheduled Email Alerts]
```

</details>

---

## Explore the app

<details open>
<summary><strong>Job Seeker journey</strong></summary>

1. Register with a name, email, role, address, and three preferred niches.
2. Upload a resume during registration or update it from the dashboard.
3. Browse jobs and filter by city, niche, or search keyword.
4. Open a listing and submit an application.
5. Review submitted applications from **My Applications**.

</details>

<details>
<summary><strong>Employer journey</strong></summary>

1. Register with the **Employer** role.
2. Open the dashboard and choose **Post New Job**.
3. Add the title, company, location, salary, niche, and hiring details.
4. Manage listings from **My Jobs**.
5. Review candidate applications and resume links.

</details>

<details>
<summary><strong>Automated job alerts</strong></summary>

The backend runs a cron task every minute. For every unsent job, it finds users
whose first, second, or third niche matches the job niche, sends a personalized
email, and marks the job as notified so it is not sent repeatedly.

</details>

---

## Quick start

### Prerequisites

- Node.js 18 or newer
- npm
- MongoDB Atlas or a local MongoDB instance
- Cloudinary account
- SMTP account for email automation

### 1. Clone the project

```bash
git clone https://github.com/Mahima0529/CarrerLink.git
cd CarrerLink
```

### 2. Configure the backend

Create `Backend/config/config.env`:

```env
PORT=4000
MONGO_URI=mongodb://localhost:27017

JWT_SECRET_KEY=replace-with-a-long-random-secret
JWT_EXPIRE=7d
COOKIE_EXPIRE=7

CLOUDINARY_CLOUD_NAME=your-cloud-name
CLOUDINARY_API_KEY=your-cloudinary-key
CLOUDINARY_API_SECRET=your-cloudinary-secret

SMTP_HOST=smtp.example.com
SMTP_SERVICE=example
SMTP_PORT=587
SMTP_MAIL=your-email@example.com
SMTP_PASSWORD=your-email-app-password

FRONTEND_URL=http://localhost:5173
```

### 3. Install and run

**Terminal 1 — backend**

```bash
cd Backend
npm install
npm run dev
```

**Terminal 2 — frontend**

```bash
cd Frontend
npm install
npm run dev
```

Open `http://localhost:5173`. The API runs at `http://localhost:4000`.

> The frontend currently uses `http://localhost:4000` in its Redux slices. When
> deploying, replace those API URLs with the deployed backend URL or introduce a
> shared `VITE_API_URL` base URL.

---

## API overview

<details>
<summary><strong>View available routes</strong></summary>

### Users — `/api/v1/user`

| Method | Route | Access |
| --- | --- | --- |
| `POST` | `/register` | Public |
| `POST` | `/login` | Public |
| `GET` | `/logout` | Authenticated |
| `GET` | `/getuser` | Authenticated |
| `PUT` | `/update/profile` | Authenticated |
| `PUT` | `/update/password` | Authenticated |

### Jobs — `/api/v1/job`

| Method | Route | Access |
| --- | --- | --- |
| `POST` | `/post` | Employer |
| `GET` | `/getall` | Public |
| `GET` | `/get/:id` | Public |
| `GET` | `/getmyjobs` | Employer |
| `DELETE` | `/delete/:id` | Employer |

### Applications — `/api/v1/application`

| Method | Route | Access |
| --- | --- | --- |
| `POST` | `/post/:id` | Job Seeker |
| `GET` | `/jobseeker/getall` | Job Seeker |
| `GET` | `/employer/getall` | Employer |
| `DELETE` | `/delete/:id` | Authenticated |

</details>

---

## Project structure

```text
CarrerLink/
├── Backend/
│   ├── app.js
│   ├── server.js
│   ├── automation/       # Newsletter cron job
│   ├── controllers/      # Request handlers
│   ├── database/         # MongoDB connection
│   ├── middlewares/      # Auth and error handling
│   ├── models/           # User, Job, and Application schemas
│   ├── routes/           # REST API routes
│   └── utils/            # JWT and email helpers
└── Frontend/
    ├── index.html
    └── src/
        ├── components/   # Dashboard and shared UI
        ├── pages/        # Route-level pages
        ├── store/        # Redux slices and store
        └── App.jsx
```

---

## Frontend commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build |
| `npm run lint` | Run ESLint |
| `npm run preview` | Preview the production build locally |

## Backend commands

| Command | Purpose |
| --- | --- |
| `npm start` | Start the API server |
| `npm run dev` | Start with Nodemon |

---

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a focused feature branch.
3. Make and test your changes.
4. Open a pull request describing the problem and solution.

---

<div align="center">

**Built by [Mahima Patel](https://github.com/Mahima0529)**

</div>
