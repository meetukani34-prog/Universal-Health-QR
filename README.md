<div align="center">

<img src="public/logo.png" alt="Sarvam logo" width="110" />

# Sarvam — Universal Health QR

**One QR identity for faster, safer access to a patient's essential health information.**

A digital healthcare identity system that connects patients, doctors, and hospitals through a secure QR-based medical profile, real-time bed availability, and AI-assisted health support.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-universal--health--qr.vercel.app-0f766e?style=for-the-badge)](https://universal-health-qr.vercel.app/)
[![Version](https://img.shields.io/badge/version-1.0.0-blue?style=for-the-badge)](#)
[![License](https://img.shields.io/badge/license-ISC-green?style=for-the-badge)](#license)

![Node.js](https://img.shields.io/badge/Node.js-26.x-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-4.x-000000?logo=express&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?logo=sqlite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)

</div>

---

## Overview

In an emergency, the first few minutes matter — but a patient's blood group, allergies, medication history, and reports are usually scattered across paper files and different hospitals.

**Sarvam** solves this with a **Universal Health QR**: a single digital identity that gives authorised medical staff instant access to a patient's critical health profile, while keeping sensitive records protected behind OTP verification and audit logging.

The platform serves three groups:

| User | What Sarvam gives them |
| --- | --- |
| **Patients** | A QR health identity, a secure medical vault, appointment tracking, and AI health assistance |
| **Doctors** | Verified access to patient history and digital prescriptions linked to the patient's QR |
| **Hospitals** | Real-time bed management, staff and department management, and access audit trails |

## Key Features

### For Patients

- **Universal Health QR** — A unique digital identity carrying critical data such as blood group, allergies, and vitals, so paramedics can act quickly in an emergency.
- **Secure Medical Vault** — Clinical records, prescriptions, and reports stored with a privacy-first design and protected by OTP verification.
- **AI Health & Wellness Assistant** — Explains medical terms in simple language, helps understand symptoms, and calculates BMI.
- **Anonymous Mental Health Support** — A private space for mental-health tracking, self-assessment, and empathetic AI support.
- **Appointment Tracking** — Real-time view of doctor visits and upcoming appointments.

### For Hospitals & Doctors

- **Real-Time Bed Management** — Live availability of ICU, Emergency, and General ward beds.
- **Digital Prescriptions** — Prescriptions issued digitally and linked directly to the patient's QR identity.
- **Access Audit Logs** — A transparent record of who accessed patient data, when, and for what purpose.
- **Staff & Inventory Management** — Tools for hospital heads to manage departments and medical staff.

## How It Works

1. **Register** — The patient creates a profile with essential health details.
2. **Get a Health QR** — Sarvam generates a unique QR identity for the patient.
3. **Scan in an emergency** — Medical staff scan the QR to view critical information instantly.
4. **Verify for full records** — Complete medical history opens only after OTP verification, and every access is logged.

## System Architecture

```mermaid
flowchart LR
    P[Patient] -->|Registers / manages vault| UI[Web App<br/>Vanilla JS SPA]
    D[Doctor / Paramedic] -->|Scans Health QR| UI
    H[Hospital Admin] -->|Beds, staff, audits| UI
    UI --> API[Express API<br/>server.js]
    API --> DB[(SQLite<br/>AES-256-GCM encrypted PHI)]
    API --> AI[AI Assistant<br/>OpenAI-compatible API · Llama 3.1 via NVIDIA]
    API --> MAIL[Email / OTP<br/>SMTP · Nodemailer · Resend]
```

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | Vanilla JavaScript (SPA architecture), Vanilla CSS, Material Symbols |
| Backend | Node.js, Express |
| Database | SQLite (`better-sqlite3`, `sql.js`) with AES-256-GCM encryption for PHI |
| AI | OpenAI-compatible API (Llama 3.1 via NVIDIA) for health and mental-wellness assistance |
| QR | `qrcode` for generation, `html5-qrcode` for scanning |
| Documents & Charts | `pdf.js`, `html2pdf.js`, Chart.js |
| Email / OTP | Nodemailer (SMTP), Resend |
| Security utilities | `bcryptjs` password hashing, `express-rate-limit`, CORS |

## Security & Privacy

- **Encryption at rest** — Sensitive medical data (PHI) is encrypted using AES-256-GCM.
- **OTP-gated access** — A patient's full medical history requires time-sensitive OTP verification before a doctor can view it.
- **Audit trails** — Every data-access event is logged to discourage and detect unauthorised access.
- **Hashed passwords & rate limiting** — Credentials are hashed with bcrypt and API routes are rate-limited.

> **Note:** Sarvam is currently a working prototype built for demonstration and learning. It is not a certified medical product, and the AI assistant does not replace professional medical advice. Real patient data should only be handled after a full security and healthcare-compliance review.

## Getting Started

### Prerequisites

- Node.js `26.x` (as specified in `package.json`)
- npm

### Installation

```bash
git clone https://github.com/meetukani34-prog/Universal-Health-QR.git
cd Universal-Health-QR
npm install
```

### Environment Variables

Create a `.env` file in the project root:

```env
# AI configuration
OPENAI_API_KEY=your_key_here
OPENAI_API_BASE_URL=https://integrate.api.nvidia.com/v1
OPENAI_MODEL=your_model_name

# SMTP configuration (for OTP emails)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASS=your_app_password

# Security
CRYPTO_SECRET=your_32_character_secret_key
```

| Variable | Purpose |
| --- | --- |
| `OPENAI_API_KEY` | API key for the AI health assistant |
| `OPENAI_API_BASE_URL` | OpenAI-compatible endpoint (NVIDIA by default) |
| `OPENAI_MODEL` | Model used for AI completions |
| `SMTP_HOST` / `SMTP_PORT` | Mail server for sending OTPs |
| `SMTP_USER` / `SMTP_PASS` | Mail account credentials (use an app password) |
| `CRYPTO_SECRET` | Secret key used for encrypting sensitive health data |

Never commit your `.env` file or real API keys to GitHub.

### Run Locally

```bash
npm run dev
```

The application will be available at `http://localhost:3000`.

## Project Structure

```text
Universal-Health-QR/
├── public/             # Frontend: SPA pages, styles, and assets
│   ├── index.html
│   ├── app.js
│   ├── pages.js
│   └── styles.css
├── prototype-abha/     # ABHA-related prototype work
├── server.js           # Express server, API routes, and business logic
├── firebase.json       # Firebase hosting configuration
├── package.json
└── README.md
```

## Roadmap

- [ ] ABHA / ABDM-aligned health ID integration
- [ ] Verified hospital onboarding workflow
- [ ] Multilingual interface for wider accessibility
- [ ] Printable offline emergency card generated from the Health QR
- [ ] Expanded analytics for hospital bed demand

## Author

**Meet Ukani** — Data Science student, Rathinam Institute of Technology, Bengaluru

- GitHub: [@meetukani34-prog](https://github.com/meetukani34-prog)
- LinkedIn: [Meet Ukani](https://www.linkedin.com/in/meet-ukani-0146a7383/)
- Portfolio: [meet-ivory-psi.vercel.app](https://meet-ivory-psi.vercel.app/)

## License

This project is licensed under the ISC License.
