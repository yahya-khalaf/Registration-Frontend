# TeleMed Registration Frontend

The patient sign-up page of a telemedicine web app, built with Next.js 14, TypeScript and Tailwind CSS. Patients enter their details, verify with a one-time code, and are registered through the [Registration-server](https://github.com/yahya-khalaf/Registration-server) API.

![Next.js](https://img.shields.io/badge/Next.js-14-black) ![TypeScript](https://img.shields.io/badge/TypeScript-blue) ![Tailwind](https://img.shields.io/badge/Tailwind-CSS-38B2AC)

Live demo: [student-name-student-id.vercel.app](https://student-name-student-id.vercel.app)

## Features

- Sign-up form with field validation (name, email, phone, gender, password rule).
- One-time code (OTP) dialog before the account is created.
- Toast messages for success and errors.
- Responsive layout with a navigation bar.

## Run locally

Requirements: Node.js 18 or newer.

```bash
git clone https://github.com/yahya-khalaf/Registration-Frontend.git
cd Registration-Frontend
npm install
echo 'NEXT_PUBLIC_SERVER_NAME=http://localhost:4000/' > .env.local
npm run dev        # http://localhost:3000
```

`NEXT_PUBLIC_SERVER_NAME` is the base URL of the registration API, ending with `/`.

## Project structure

```text
app/                     Next.js App Router (layout, page, styles)
components/auth/         SignupForm, OTPDialog, InputComponent
components/navbarComp/   Navigation bar
context/ToastContext.tsx Toast notifications
mocks/                   Sample data for development
public/assets/           Images and icons
```

## Scripts

| Command | What it does |
| :--- | :--- |
| `npm run dev` | Start the dev server |
| `npm run build` | Production build |
| `npm start` | Serve the production build |
| `npm run lint` | Lint the code |

## Developer

Developed by **Yahya Alariny**. Questions or collaboration: [yahya.alariny.org](https://yahya.alariny.org/).
