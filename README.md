# Communication Tracker

A React app for tracking professional communications with partner companies. Admins manage companies and communication methods. Users see which companies are due or overdue for contact, log interactions, and view everything on a calendar.

**Live demo:** https://comtrackin.netlify.app

Demo logins, pre-configured for the public demo:

| Role | Email | Password |
| :--- | :--- | :--- |
| Admin | `admin@example.com` | `admin1234` |
| User | `user@example.com` | `user1234` |

## Features

**Admin**
- Add, edit and delete companies (name, location, LinkedIn profile, contact details)
- Configure communication methods (email, phone call, LinkedIn post) with their sequence and description

**User**
- Dashboard grid of companies with recent communications and next steps
- Color-coded highlights for overdue communications, with tooltips
- Log a communication with a date, method and notes
- Calendar view of past and upcoming communications (FullCalendar)

## Screenshots

| Admin login | Admin dashboard |
| :---: | :---: |
| ![Admin login](public/AdminLogin.png) | ![Admin dashboard](public/AdminDashboard.png) |

| User login | User dashboard |
| :---: | :---: |
| ![User login](public/UserLogin.png) | ![User dashboard](public/UserDashboard.png) |

## Tech stack

- **Frontend:** React 19, React Router 7, React Bootstrap, FullCalendar, Framer Motion, React Tooltip, Moment, Axios
- **Backend (in progress):** Node.js, Express, Mongoose; Sequelize/MySQL config
- **Hosting:** Netlify (frontend)

## Project structure

```text
Communication-Tracker/
├── public/                 # static assets, screenshots, companies.json seed data
├── src/
│   ├── components/
│   │   ├── Admin/          # AdminDashboard, CompanyForm, CommunicationMethod
│   │   ├── User/           # Dashboard
│   │   └── Shared/         # Header, Footer, Tooltip
│   ├── pages/              # LoginPage, AdminPage, UserPage
│   ├── styles/             # component CSS
│   └── App.js              # routes
└── backend/
    ├── app.js              # Express entry point
    ├── config/database.js  # Sequelize (MySQL) config
    └── src/                # controllers, models, routes, services
```

## Run locally

**Frontend**

```bash
git clone https://github.com/Chandu0394/Communication-Tracker.git
cd Communication-Tracker
npm install
npm start          # http://localhost:3000
```

**Backend (optional)**

```bash
cd backend
npm install
```

Create `backend/.env`. It is in `.gitignore`, so never commit it.

```env
MONGO_URI=mongodb://localhost:27017/communication_tracker
```

```bash
node app.js        # http://localhost:5000
```

The deployed demo runs on the frontend alone, using the seed data in `public/companies.json`. The backend API is still in progress.

## Routes

| Path | Page |
| :--- | :--- |
| `/` | Login |
| `/admin`, `/admin-dashboard` | Admin login and dashboard |
| `/company-form` | Add or edit a company |
| `/communication-method-form` | Manage communication methods |
| `/user-dashboard` | User dashboard and calendar |
