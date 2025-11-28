# AI-Powered Appointment Scheduling SaaS  
_Practical Skills Exam – AI-Business-Integrated Full Stack Developer_

This project is a front-end implementation of an AI-assisted appointment scheduling SaaS.  
It is built as part of the **KitGid Talent Hub – Onboarding Readiness Practical Assessment**.

The goal of the app is to simulate a real startup environment:

- Allow service-based businesses (salons, clinics, freelancers, etc.) to manage appointments
- Let end-users book time slots
- Use **AI prompting** to generate most of the React code and architecture
- Follow a **Canvas-Driven Architecture (CDA)** and **Component Relationship Diagram (CRD)** approach

---

## 🔹 Key Features (Planned)

- User authentication (login)
- Initial onboarding for business settings
- Dashboard with upcoming appointments overview
- Calendar view (day/week/month style)
- Appointment list (with CRUD operations on mock data)
- Create / Edit appointment screen
- Settings page for business profile, working hours and subscription
- Subscription model with **monthly plan + free trial**

_Current implementation uses mocked JSON data instead of a real backend API._

---

## 🔹 Tech Stack

- **Framework:** React + Vite
- **Language:** JavaScript (ESNext)
- **State Management:** Redux Toolkit
- **Routing:** React Router
- **Styling:** TailwindCSS
- **Utilities:** date-fns (for date/time operations)

---

## 🔹 Project Structure

The project is organized using a **Canvas-Driven Architecture (CDA)**, where each main UI “canvas” (page) is represented as its own logical unit and supported by shared components and data models.

```bash
root
├── public/
├── src/
│   ├── assets/         # Images, icons, static assets
│   ├── components/     # Reusable UI components (Button, Navbar, etc.)
│   ├── hooks/          # Custom React hooks
│   ├── pages/          # Page-level canvases (Login, Calendar, Appointments, Settings, etc.)
│   ├── services/       # Data access, mock API helpers
│   ├── styles/         # Global / Tailwind-related styles
│   ├── utils/          # Helper functions and utilities
│   ├── App.jsx         # Root app component
│   └── main.jsx        # Entry point
├── prompts/
│   └── master_prompt.json   # Appendix 4 – AI master prompt
├── docs/
│   └── crd-table.md         # Appendix 3 – Component Relationship Diagram (CRD)
├── package.json
├── vite.config.js
└── README.md
