# Public-CRM (`ps-crm`) — Public Service CRM

[![React](https://img.shields.io/badge/Frontend-React_%2B_Vite_PWA_%2B_Leaflet-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![MongoDB](https://img.shields.io/badge/Database-MongoDB_Mongoose_9-47A248?style=flat-square&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Render](https://img.shields.io/badge/Deploy-Render-46E3B7?style=flat-square&logo=render&logoColor=black)](render.yaml)

A **Public Service CRM (`ps-crm`)** combining **MongoDB / Mongoose (`^9.3.1`)**, **Socket.IO**, **Leaflet / React-Leaflet** mapping, **Google Gemini (`@google/genai`)**, **Twilio**, **IMAP/SMTP (`imapflow`, `nodemailer`)**, and an offline-capable **Vite PWA (`vite-plugin-pwa`, `idb`)**, configured for Render (`render.yaml`).

---

## ⚙️ Technical Approach & System Architecture

```mermaid
graph TD
    PWA["React + Vite PWA + Leaflet + idb"] --> Server["Node.js + Express + Socket.IO"]
    Server --> Mongo[("MongoDB (Mongoose 9.3)")]
    Server --> Comms["Gemini AI + Twilio + IMAP/SMTP"]
```

---

## 🔒 License

Governed by [LICENSE.md](LICENSE.md). • [Technical Report](REPORT.pdf)
