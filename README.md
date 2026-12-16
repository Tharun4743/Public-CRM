# 🏛️ Public-CRM (`ps-crm`) — Smart Public Services CRM

**Citizen relationship management & public grievance redressal portal with AI triage, municipal issue ticketing, automated SLA tracking, and real-time analytics.**

[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Node.js](https://img.shields.io/badge/Node.js-Express_4-339933?style=flat-square&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Socket.IO](https://img.shields.io/badge/Socket.IO-4.8-010101?style=flat-square&logo=socketdotio&logoColor=white)](https://socket.io/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose_9-47A248?style=flat-square&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Render](https://img.shields.io/badge/Deploy-Render-46E3B7?style=flat-square&logo=render&logoColor=black)](render.yaml)
[![License](https://img.shields.io/badge/License-Proprietary-DC2626?style=flat-square)](LICENSE.md)

---

## 🖼️ Visual Preview & System Architecture

> **Architecture Note:** `Public-CRM` follows a modular client-server architecture separating a multilingual, offline-capable React PWA frontend from an Express + Socket.IO backend backed by MongoDB, scheduled SLA/anomaly cron workers, and multi-channel intake pipelines. Additional engineering documentation is available in the [Technical Report](REPORT.pdf).

```mermaid
graph TD
    Client["React 19 + Vite PWA (IndexedDB Offline Queue + Recharts + jsPDF)"] -->|REST & WebSockets| Server["Node.js + Express 4 + Socket.IO"]
    Intake["WhatsApp (Twilio) & Email (IMAP)"] --> Server
    Server --> Mongo[("MongoDB (Mongoose 9)")]
    Server --> Workers["node-cron (15m SLA Engine & 1h Anomaly Scan)"]
    Server --> Services["AI Triage (OpenRouter / Ollama) & SMTP Notifications"]
```

---

## Existing Solutions & Critical Gaps

- **Fragmented Grievance Channels**: Traditional municipal portals rely on isolated web forms or manual phone/email intake, leaving citizens without unified tracking across WhatsApp, email, and web submissions.
- **No Offline Resilience**: Field reports and citizen submissions fail in low-connectivity areas when portals lack client-side offline queuing and background synchronization.
- **Manual Triage & Duplicate Overload**: Support teams manually read, categorize, and route incoming tickets, leading to slow response times, misrouted departments, and duplicate tickets for the same civic issue.
- **Reactive SLA Management**: Without automated SLA state transitions and anomaly detection, overdue grievances and localized infrastructure spikes go unnoticed until escalated manually.

---

## Proposed Solution

`Public-CRM` (`ps-crm`) unifies citizen grievance redressal into an omnichannel, AI-assisted civic platform:

- **Unified Omnichannel & Offline-First Intake**: Combines a multilingual (`en`, `hi`, `ta`) React 19 + Vite PWA backed by an IndexedDB (`idb`) offline queue with automated Twilio WhatsApp webhooks and IMAP email polling (`imapflow`).
- **Automated AI Triage & Deduplication**: Uses OpenRouter and local Ollama LLM pipelines (`aiService`, `duplicateService`) to classify urgency, score citizen sentiment, recommend target departments, suggest resolution steps, and flag semantic duplicates within a 7-day window.
- **Proactive SLA & Anomaly Engines**: Runs `node-cron` background workers every 15 minutes for SLA state transitions (`On Track`, `At Risk`, `Breached`) and every hour for statistical infrastructure anomaly detection (`anomalyService`).
- **Role-Based Portals & Real-Time Updates**: Provides JWT-protected portals for Citizens, Department Officers, and Administrators with Socket.IO room notifications, audit logging, and `jsPDF` complaint receipts.

---

## Technical Approach & System Architecture

The system separates a multilingual, offline-capable React 19 PWA frontend from an Express 4 + Socket.IO 4.8 backend connected to MongoDB (Mongoose 9), scheduled `node-cron` workers, and external AI/messaging services.

```mermaid
flowchart TD
    Citizen["Citizen / Officer / Admin (React 19 + Vite PWA)"] -->|"REST & Socket.IO"| API["Express 4 + Socket.IO 4.8 Server"]
    Citizen -->|"Offline Queue"| IDB["IndexedDB (idb)"]
    WA["Twilio WhatsApp Webhook"] --> API
    Email["IMAP Email Polling (imapflow)"] --> API
    API --> DB[("MongoDB (Mongoose 9)")]
    API --> AI["AI Triage & Deduplication (OpenRouter / Ollama)"]
    API --> Cron["node-cron Workers (15m SLA & 1h Anomaly Scan)"]
    API --> Mail["SMTP Notifications (Nodemailer)"]
```

---

## Impact

- **Faster Routing & Reduced Backlog**: Automated AI classification, department recommendation, and 7-day semantic duplicate detection cut manual triage overhead for municipal staff.
- **Zero-Loss Field Reporting**: Offline IndexedDB queuing and multi-channel intake (PWA, WhatsApp, Email) ensure grievances are captured reliably regardless of connectivity.
- **Accountable SLA Governance**: Automated 15-minute SLA tracking, multi-level escalations, public transparency dashboards, and `jsPDF` receipts improve resolution visibility for both citizens and administrators.

---

## ✨ Key Features

- **Omnichannel Grievance Intake & Offline PWA Sync**: Citizens can file geotagged complaints with photo evidence through a multilingual (`en`, `hi`, `ta`) React + Vite PWA backed by an IndexedDB (`idb`) offline submission queue, alongside automated complaint intake via Twilio WhatsApp webhooks and IMAP email polling (`imapflow`).
- **AI-Powered Triage & Duplicate Detection**: Analyzes incoming complaints via OpenRouter and local Ollama LLM pipelines to classify urgency, score citizen sentiment, recommend target departments, suggest resolution steps, and detect semantically duplicate complaints within a 7-day window.
- **Automated SLA Monitoring & Anomaly Detection**: Executes scheduled `node-cron` background jobs every 15 minutes to transition tickets across `On Track`, `At Risk`, and `Breached` SLA states with multi-level escalations, paired with hourly statistical spike detection for infrastructure anomalies.
- **Role-Based Portals & Real-Time Notifications**: Enforces JWT-based access control across dedicated Citizen, Department Officer, and Administrator portals with live Socket.IO room notifications, audit logging, and downloadable `jsPDF` complaint tracking receipts.
- **Governance Analytics, Reports & Civic Rewards**: Provides interactive Recharts performance dashboards, configurable multi-dimension governance reporting, a public integrity transparency portal, and a civic points & department leaderboard system.

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend & PWA** | React 19, TypeScript, Vite 6, Tailwind CSS 4, React Router 7, Motion, Lucide React, `vite-plugin-pwa`, IndexedDB (`idb`) |
| **Data Viz & Export** | Recharts, `jspdf`, `html2canvas` |
| **Backend & Realtime** | Node.js, Express 4, Socket.IO 4.8, `node-cron`, JWT (`jsonwebtoken`), `bcryptjs`, `compression`, `cors` |
| **Database** | MongoDB with Mongoose 9 |
| **AI & Messaging** | OpenRouter API / Ollama LLM (`aiService`, `duplicateService`, `anomalyService`), Twilio WhatsApp, Nodemailer (SMTP), ImapFlow (IMAP) |
| **Deployment** | Render (`render.yaml`) |

---

## 👤 Author & Links

<table border="0" itemscope itemtype="https://schema.org/Person">
  <tr>
    <td width="130" align="center" valign="middle">
      <img src="https://github.com/Tharun4743.png" width="105" style="border-radius: 6px;" alt="Tharunkumar K — Full Stack Developer & AI Systems Engineer at V.S.B. Engineering College" title="Tharunkumar K — V.S.B. Engineering College (VSBEC)" itemprop="image" />
    </td>
    <td>
      <h3 itemprop="name">Tharunkumar K</h3>
      <p>
        <b itemprop="jobTitle">Full-Stack Systems Engineer &amp; AI/ML Developer</b> | <b>V.S.B. Engineering College (VSBEC)</b><br/>
        🎓 <b>B.Tech in Information Technology</b> — <b>V.S.B. Engineering College, Karur</b> (Batch 2024–2028)<br/>
        💼 <b>Full-Stack Engineering Intern</b> — <b>Neura Global</b> (Certificate ID: <code>NG/SIP/2026/015</code>) · <b>Software Intern</b> — <b>Infosys Springboard</b><br/>
        🏆 <b>1st Place Winner</b> — <b>Code Thugs 2K26</b> | 🥉 <b>3rd Prize</b> — <b>Neural Minds AI/ML Hackathon</b><br/>
        🇮🇳 <b>National Finalist</b> — <b>Odoo × NMIT 2026 &amp; India Innovates 2026</b> | 🚀 <b>SIH 2025 &amp; 2026 Top 50 Nominee</b>
      </p>
      <p>
        🚀 <b>Flagship Engineering Systems:</b><br/>
        • ⚡ <b>GOAT Code Editor (GOAT-CE)</b> — Real-Time Collaborative Web IDE, WebRTC Voice Mesh &amp; AI &nbsp;<a href="https://github.com/Tharun4743/GOAT-CE"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://goatcode-editor.onrender.com"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        • 🏛️ <b>VSBEC IT Vault (TaskManager)</b> — Institutional Task Governance, Coding Sandbox &amp; LeetCode/GitHub Sync &nbsp;<a href="https://github.com/Tharun4743/taskmanager"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://taskmanagervsbec.vercel.app/"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        <a href="https://tharunkumark4743.netlify.app/"><img src="https://img.shields.io/badge/Portfolio-0284c7?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>&nbsp;
        <a href="https://github.com/Tharun4743"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>&nbsp;
        <a href="https://www.linkedin.com/in/tharunkumark4743"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>&nbsp;
        <a href="https://leetcode.com/u/Tharunkumar__K/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=white" alt="LeetCode" /></a>&nbsp;
        <a href="mailto:tharunkumark42007@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
      </p>
    </td>
  </tr>
</table>

---

## 🔒 License

This repository is governed by a Proprietary and Strictly Restricted Software License. See [LICENSE.md](LICENSE.md) for full terms and [REPORT.pdf](REPORT.pdf) for the technical report.

<!--
SEO & Recruiter Metadata:
Project: Public-CRM (Smart Public Services CRM / ps-crm)
Author: Tharunkumar K (V.S.B. Engineering College, Karur | B.Tech IT 2024-2028)
Category: CivicTech, Public Grievance Redressal, Citizen Relationship Management, Municipal Issue Ticketing, SLA Tracking
Core Technologies: React 19, TypeScript, Vite PWA, IndexedDB, Tailwind CSS, Recharts, jsPDF, Node.js, Express, Socket.IO, MongoDB, Mongoose, node-cron, JWT RBAC, Twilio WhatsApp, ImapFlow, Nodemailer, OpenRouter, Ollama
Key Capabilities: Omnichannel Grievance Intake, Offline PWA Synchronization, AI Sentiment & Priority Triage, Semantic Duplicate Detection, Automated SLA Escalation, Anomaly Spike Detection, Multi-Role Dashboards, Public Transparency Portal
-->
