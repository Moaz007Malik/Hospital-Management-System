# Hospital Management System

**Angular 14 admin UI for hospital doctors and patients, with Firebase Authentication and Firestore.**

<p align="center">
  <img src="https://img.shields.io/badge/Angular-14-00ffc6?style=for-the-badge&logo=angular&logoColor=00ffc6&labelColor=0d1117" alt="Angular 14" />
  <img src="https://img.shields.io/badge/TypeScript-4.7-00ffc6?style=for-the-badge&logo=typescript&logoColor=00ffc6&labelColor=0d1117" alt="TypeScript 4.7" />
  <img src="https://img.shields.io/badge/Angular_Material-14-00ffc6?style=for-the-badge&logo=angular&logoColor=00ffc6&labelColor=0d1117" alt="Angular Material" />
  <img src="https://img.shields.io/badge/Firebase-Auth%20%2B%20Firestore-00ffc6?style=for-the-badge&logo=firebase&logoColor=00ffc6&labelColor=0d1117" alt="Firebase" />
</p>

## Overview

This is a frontend Angular app (`hospital-management`) generated with Angular CLI 14.2. It signs users in with Firebase email/password auth and stores doctor and patient records in Cloud Firestore. There is no custom backend in this repository. Firebase Hosting is configured to serve `dist/hospital-management`.

## Features

**Authentication**

- Login route (`/login`); unauthenticated users are redirected there
- `AuthguardGuard` protects the `/dashboard` tree
- Session presence is tracked in `localStorage` after a successful sign-in
- Logout clears that session and returns to login

**Doctors (`/dashboard/doctor`)**

- List doctors, add, edit, delete, and view a doctor by id (`/dashboard/doctor/:id`)
- Fields include name, mobile, email, qualification, gender, department, and birthdate
- Stored in the Firestore `Doctor` collection

**Patients (`/dashboard/patient`)**

- List patients, add, edit, delete, and view a patient by id (`/dashboard/patient/:id`)
- Fields include name, mobile, assigned doctor, gender, admission date, and prescription
- Stored in the Firestore `Patient` collection
- The empty `/dashboard` path redirects to patients

The dashboard uses a sidebar layout and Angular Material components. This repo does not implement appointments, wards, billing, or other hospital modules beyond doctors and patients.

## Tech stack

| Area | Technology |
|------|------------|
| UI | Angular 14, Angular Material 14, Angular CDK, RxJS |
| Language | TypeScript 4.7 |
| Auth / data | Firebase 9, AngularFire 7 (Auth + Firestore) |
| Hosting | Firebase Hosting (`firebase.json`) |

## Project structure

```
├── src/
│   ├── main.ts
│   ├── environments/            # Firebase config (do not commit secrets)
│   └── app/
│       ├── app-routing.module.ts
│       ├── component/
│       │   ├── auth/login/
│       │   └── dashboard/       # Sidebar, doctor + patient CRUD
│       ├── shared/
│       │   ├── service/         # AuthService, DataService
│       │   ├── model/           # Doctor, Patient
│       │   └── guard/
│       └── material/
├── firebase.json
├── firestore.rules
└── package.json
```

## Getting started

Requires **Node.js** and the Angular CLI (the project uses CLI ~14.2).

```bash
npm install
ng serve
```

Open `http://localhost:4200/`. You need a Firebase project with Email/Password authentication and Firestore. Put the Firebase web config in `src/environments/environment.ts` (and the production file) — `apiKey`, `authDomain`, `projectId`, `storageBucket`, `messagingSenderId`, and `appId`. **Do not commit those values** if the files are not already meant to be public.

```bash
ng build
```

Output goes to `dist/hospital-management`, which Firebase Hosting is set to publish.

```bash
ng test
```

## Environment variables

This app does not read `.env` files. Firebase settings live in `src/environments/environment.ts` and `environment.prod.ts`. Keep API keys and project IDs out of public commits whenever you can.

## Author

**Moaz Munawar**

- Portfolio: [moazmalik.com](https://moazmalik.com)
- GitHub: [@Moaz007Malik](https://github.com/Moaz007Malik)
- LinkedIn: [linkedin.com/in/moaz-munawar](https://www.linkedin.com/in/moaz-munawar/)
