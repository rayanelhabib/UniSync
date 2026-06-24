<div align="center">
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge&logo=checkmark" alt="Status" />
  <img src="https://img.shields.io/badge/License-Proprietary_Strict-red?style=for-the-badge&logo=law" alt="License" />
  <img src="https://img.shields.io/badge/Platform-Web_Application-blue?style=for-the-badge&logo=googlechrome" alt="Platform" />
  <img src="https://img.shields.io/badge/Version-1.0.0-purple?style=for-the-badge" alt="Version" />

  <br><br>

  <h1 align="center">🚗 Vehicle Rental Platform & Integrated ERP/CRM</h1>
  <h3 align="center">Graduation Project (PFE) 2026</h3>
  
  <p align="center">
    <b>An ultra-modern "All-in-One" (Omnichannel) platform combining a complete client reservation system and an advanced business ERP for internal fleet management.</b>
  </p>

  <p align="center">
    <a href="#-about-the-project">About</a> •
    <a href="#-how-does-it-work-the-workflow">Workflow</a> •
    <a href="#-main-features">Features</a> •
    <a href="#-tech-stack--architecture">Tech Stack</a> •
    <a href="#-repository-structure--deliverables">Deliverables</a> •
    <a href="#-license--copyright">License</a> •
    <a href="#-contact--socials">Contact</a>
  </p>
</div>

---

## 🔑 Keywords & Technologies

![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=flat&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=flat&logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2CA5E0?style=flat&logo=docker&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat&logo=tailwind-css&logoColor=white)
![Redux](https://img.shields.io/badge/Redux-593D88?style=flat&logo=redux&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-626CD9?style=flat&logo=Stripe&logoColor=white)

> **Business Domains:** `ERP (Enterprise Resource Planning)`, `CRM (Customer Relationship Management)`, `Car Rental Platform`, `Fleet Management`, `Microservices`, `Premium UI/UX`.

---

## 📌 About the Project

This project was designed and architected as part of my **Graduation Project (PFE)**. 
The core objective is to fully **digitalize, centralize, and modernize** automotive fleet management. 

By replacing archaic management methods (paperwork, isolated spreadsheets), this platform:
- 🚫 Prevents double bookings through a real-time synchronized calendar.
- ⚙️ Automates accounting and billing.
- 🌉 Creates a seamless digital bridge between the client interface (Front-Office) and the internal administration (Back-Office).

---

## 💡 How Does It Work? (The Workflow)

The application is designed so that every action triggers an automated flow across all services. Here is how the ecosystem interacts:

1. **📱 Client Reservation:** A user browses the Front-Office, selects a vehicle, and completes the payment (e.g., Stripe). 
2. **🔄 ERP Synchronization:** Instantly, the reservation is recorded in the database. The vehicle's availability calendar is blocked (preventing overbooking).
3. **💼 CRM Processing:** The client's information is automatically added or updated in the CRM. The sales team receives a notification to prepare the vehicle.
4. **🧾 Automated Accounting:** The ERP automatically generates the invoice, calculates taxes and deposits, and adds it to the global financial flow.
5. **📈 Dashboard Vision:** The administrator watches the revenue increase in real-time on their dashboard and monitors the fleet's occupancy rate.

---

## 🚀 Main Features

The system is intelligently divided into several portals, each tailored to the specific needs of different business actors:

### 👤 Client Portal (Front-Office)
- **Advanced Search:** Dynamic filtering of available vehicles (dates, categories, prices).
- **Interactive Booking:** Online reservation process with an interactive calendar and conflict management.
- **Secure Payments:** Full integration of payment flows via **Stripe** and **PayPal**.

### 💼 Sales Portal (ERP & CRM)
- **Quote & Invoice Management:** Automated PDF generation and status tracking in a few clicks.
- **CRM Directory:** Detailed client history, interaction tracking, and dispute management.

### 📊 Accounting Portal
- **Financial Tracking:** Monitoring of financial flows, pending payments, and security deposits.
- **Automated Reports:** Generation of financial reports and tax calculations.

### 🛡️ Administrator Portal (Owner)
- **RBAC Security:** Ultra-granular access control based on roles (Role-Based Access Control).
- **Analytical Dashboard:** Ultra-modern dashboard with key real-time statistics.
- **Fleet Management:** Addition, modification, maintenance, and deletion of vehicles from the fleet.

---

## 💻 Tech Stack & Architecture

The architecture is built around **Microservices**, ensuring high scalability, facilitated maintenance, and perfect isolation of business processes.

| Layer | Technologies Used |
| :--- | :--- |
| **Database** | `MongoDB` (NoSQL) for schema flexibility and performance. |
| **Back-End (API)** | `Node.js` & `Express.js` (RESTful Architecture & Microservices). |
| **Front-End** | `React.js`, `Redux Toolkit` (Global state management). |
| **UI/UX Design** | `Tailwind CSS`, `Shadcn UI` components. |
| **Animations** | `Framer Motion` & `GSAP` for a premium and smooth experience. |
| **Deployment** | Full containerization with `Docker` & `Docker Compose`. |

---

## 📂 Repository Structure & Deliverables

This repository is the single source of truth for my project. It contains the source code for the microservices architecture as well as all academic deliverables:

### 💻 Source Code (Microservices)
- 📁 `service-location/`: Client front-office and vehicle reservation API.
- 📁 `service-erp/`: Planning system (quotes, invoicing, accounting).
- 📁 `service-crm/`: Customer relationship management (history, directory).
- 📁 `enterprise-portal/`: Unified portal for employee access to various services.

### 📄 Documentation & PFE Deliverables
- 📄 **`Rapportpfe2026locationVoit_2DAi.pdf`**: The complete final internship report.
- 📦 `Rapport_PFE_Complet.zip`: Source files and additional resources.
- 📄 `PLAN_RAPPORT_PFE.md`: Detailed academic structure of the report.
- 📄 `ServiceCrm_FInal.md`, `ServiceErp.md`, `ServiceLocation.md`: In-depth technical documentation.

### 🎓 Defense & Presentation
- 📄 **`PresentaionFinalLocatition2026.pptx`**: Official PowerPoint presentation for the jury.
- 📄 `ScriptLocationVOitSoutenance.pdf`: Speech and defense preparation script.

### 🖼️ UI & Screenshots
- 📁 `ScreenShotAllserviceLocationWeb/`, `images/`, `screenshot/`: Interface captures (Dashboards, client flows, etc.).

---

## ✅ Roadmap & Status

- [x] Architecture and development of MERN Microservices.
- [x] UI/UX Design with Framer Motion and Tailwind CSS.
- [x] Writing the complete PFE report and presentation.
- [x] DevOps configuration (Docker & docker-compose).
- [ ] Preparation of the defense speech for the jury.
- [ ] Cloud deployment of the production infrastructure (AWS / VPS).

---

## 🔒 License & Copyright

> [!CAUTION]
> **PROPRIETARY AND CONFIDENTIAL SOFTWARE**
> 
> The source code, documentation, and all deliverables of this project are **strictly proprietary** and protected by copyright laws.
> 
> This repository is made public on GitHub **exclusively for portfolio, technical demonstration, and academic evaluation purposes**. 
> - ❌ **No copying** (partial or total) is authorized.
> - ❌ **No commercial, academic, personal, or educational use** is permitted.
> - ❌ **No modification or distribution** is tolerated.
>
> For any authorization requests or partnerships, please contact me directly. Please read the [LICENSE](./LICENSE) file for the exact legal terms.

---

## 📞 Contact & Socials

This project was imagined, architected, and developed with passion by **Rayan El habib**. 

Are you a recruiter, a tech professional, or do you have questions about my work? Feel free to contact me:

<div align="center">
  <a href="https://github.com/rayanelhabib/">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
  <a href="https://www.linkedin.com/in/rayan-el-habib/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://www.instagram.com/skz_rayan23/">
    <img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram" />
  </a>
</div>

<br>

<div align="center">
  <i>"Innovation distinguishes between a leader and a follower."</i>
</div>
