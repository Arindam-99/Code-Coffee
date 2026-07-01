<div align="center">

# ☕ Smart Café Management System

### Scan. Order. Enjoy. Repeat.

A contactless, full-stack café management platform that turns any table into a smart ordering station — powered by QR codes, real-time updates, and a slick admin dashboard.

<p>
  <img src="https://img.shields.io/badge/status-active-brightgreen?style=for-the-badge" alt="status"/>
  <img src="https://img.shields.io/badge/license-MIT-blue?style=for-the-badge" alt="license"/>
  <img src="https://img.shields.io/badge/PRs-welcome-orange?style=for-the-badge" alt="PRs welcome"/>
</p>

<p>
  <img src="https://img.shields.io/badge/React.js-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React"/>
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white" alt="Node"/>
  <img src="https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white" alt="Express"/>
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB"/>
  <img src="https://img.shields.io/badge/Socket.io-010101?style=flat-square&logo=socket.io&logoColor=white" alt="Socket.io"/>
  <img src="https://img.shields.io/badge/JWT-black?style=flat-square&logo=JSON%20web%20tokens" alt="JWT"/>
  <img src="https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white" alt="Bootstrap"/>
</p>

</div>

---

## 📖 Table of Contents

- [Overview](#-overview)
- [Live Demo Flow](#-live-demo-flow)
- [Features](#-features)
- [System Architecture](#-system-architecture)
- [Tech Stack](#-tech-stack)
- [Folder Structure](#-folder-structure)
- [Getting Started](#-getting-started)
- [Environment Variables](#-environment-variables)
- [API Overview](#-api-overview)
- [Screenshots](#-screenshots)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🧭 Overview

Traditional cafés rely on paper menus, manual order-taking, and error-prone billing. **Smart Café Management System** replaces all of that with a single contactless experience:

> A customer sits down, scans the QR code on their table, and instantly sees a live digital menu. They order, customize, add more items mid-session, call a waiter if needed, play a quick game while waiting, and pay — all without a single physical touchpoint besides their own phone.

On the other side, café staff get a real-time command center: incoming orders pop up instantly, kitchen status updates propagate live, and admins get full visibility into sales, feedback, and table activity.

---

## 🔄 Live Demo Flow

```
📲 Scan QR  →  🍽️ Browse Menu  →  🛒 Add to Cart  →  ✏️ Customize / Modify
     ↓                                                        ↓
🔔 Call Waiter                                        🧾 Live Bill Updates
     ↓                                                        ↓
🎮 Play Mini-Game (while waiting)  ←——————————————→  💳 Pay Digitally
                                                              ↓
                                                     ⭐ Rate & Give Feedback
```

Meanwhile, on the staff side:

```
🔔 New Order Alert (WebSocket) → 👨‍🍳 Kitchen Marks "Preparing" → 🍳 "Ready" → 🧑‍💼 "Served"
                                                                          ↓
                                                            📊 Synced to Analytics Dashboard
```

---

## ✨ Features

### 🧑‍🤝‍🧑 For Customers

| Feature | Description |
|---|---|
| 📱 QR Table Access | Scan → land directly on your table's live session, no app install needed |
| 🍔 Interactive Digital Menu | Categorized items with images, descriptions, pricing, and availability |
| 🛒 Smart Cart | Add, remove, or edit items anytime before the bill is finalized |
| 🧾 Live Bill Calculator | Auto-computed subtotal, tax, and service charge — updated in real time |
| 💳 Digital Payments | Secure, integrated checkout — no cash, no card machine queue |
| ⭐ Feedback & Ratings | Rate your meal and service right after payment |
| 🔔 Silent Waiter Call | Tap a button instead of waving your hand across the room |
| 🎮 Mini-Games | Bite-sized games to pass the time while your order is prepared |

### 🧑‍💼 For Café Staff & Admins

| Feature | Description |
|---|---|
| 📋 Menu Control Center | Add/edit categories, prices, images, and toggle item availability instantly |
| 👨‍🍳 Real-Time Order Feed | New orders push live to the kitchen via WebSockets — zero refresh needed |
| 📦 Order Status Pipeline | Track every order through Received → Preparing → Ready → Served |
| 📊 Analytics Dashboard | Visualize sales trends, popular items, peak hours, and feedback scores |
| 👥 Table & Customer Management | View active sessions, order history, and table-wise activity |
| 🔐 Role-Based Access | Separate permissions for admins, staff, and kitchen roles |

---

## 🏗️ System Architecture

```
┌────────────────────┐         REST API / WebSocket        ┌────────────────────┐
│   Customer Client   │ ───────────────────────────────────▶│    Express Server   │
│  (React + Bootstrap)│ ◀───────────────────────────────────│      (Node.js)      │
└────────────────────┘                                      └─────────┬──────────┘
        ▲                                                              │
        │ QR Scan → Table Session Token                               │
        │                                                              ▼
┌────────────────────┐                                      ┌────────────────────┐
│   Admin Dashboard   │ ◀────────── Real-time Sync ─────────▶│      MongoDB        │
│   (React + Charts)  │           (Socket.io Events)         │  (Orders, Menu,     │
└────────────────────┘                                       │   Users, Feedback)   │
                                                              └────────────────────┘
                                                                        │
                                                              ┌─────────▼──────────┐
                                                              │  Payment Gateway     │
                                                              │   (Stripe / Razorpay)│
                                                              └────────────────────┘
```

**Flow in short:** QR code encodes a table ID → client fetches a session-scoped menu → orders flow through REST endpoints → live status and notifications sync over WebSockets → payments settle through a gateway → everything logs to MongoDB for analytics.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | React.js, Bootstrap, HTML5, CSS3, JavaScript (ES6+) |
| **Backend** | Node.js, Express.js |
| **Database** | MongoDB (Mongoose ODM) |
| **Real-Time** | Socket.io (WebSockets) |
| **Authentication** | JWT, OAuth 2.0 |
| **Payments** | Stripe / Razorpay (pluggable gateway) |
| **QR Generation** | `qrcode` npm package |
| **Deployment** | Docker-ready, deployable on Render / Vercel / AWS |

---

## 📁 Folder Structure

```
smart-cafe-management/
├── client/                     # React frontend
│   ├── src/
│   │   ├── components/         # Reusable UI components
│   │   ├── pages/              # Menu, Cart, Bill, Feedback, Dashboard pages
│   │   ├── context/            # Auth & Cart context providers
│   │   ├── services/           # API & socket service layers
│   │   └── App.jsx
│   └── public/
│
├── server/                     # Node/Express backend
│   ├── controllers/            # Route logic (orders, menu, auth, payments)
│   ├── models/                 # Mongoose schemas
│   ├── routes/                 # API route definitions
│   ├── middleware/              # Auth guards, error handlers
│   ├── sockets/                 # WebSocket event handlers
│   ├── utils/                   # QR generator, bill calculator, helpers
│   └── server.js
│
├── docs/                        # Architecture notes & API docs
├── .env.example
├── docker-compose.yml
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- Node.js ≥ 18.x
- MongoDB (local or Atlas)
- npm or yarn

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/smart-cafe-management.git
cd smart-cafe-management

# 2. Install backend dependencies
cd server
npm install

# 3. Install frontend dependencies
cd ../client
npm install

# 4. Set up environment variables (see below)
cp .env.example .env

# 5. Run backend
cd ../server
npm run dev

# 6. Run frontend (in a new terminal)
cd ../client
npm start
```

The app should now be running at `http://localhost:3000` (client) and `http://localhost:5000` (server).

### Optional: Run with Docker

```bash
docker-compose up --build
```

---

## 🔐 Environment Variables

Create a `.env` file inside `server/` with the following:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
OAUTH_CLIENT_ID=your_oauth_client_id
OAUTH_CLIENT_SECRET=your_oauth_client_secret
PAYMENT_GATEWAY_KEY=your_payment_gateway_key
PAYMENT_GATEWAY_SECRET=your_payment_gateway_secret
CLIENT_URL=http://localhost:3000
```

---

## 🔌 API Overview

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/menu/:tableId` | Fetch categorized menu for a table session |
| `POST` | `/api/orders` | Place a new order |
| `PUT` | `/api/orders/:id` | Update/modify an existing order |
| `DELETE` | `/api/orders/:id/items/:itemId` | Remove an item from an order |
| `GET` | `/api/bill/:tableId` | Get live bill with tax & service charge |
| `POST` | `/api/payments/checkout` | Initiate payment |
| `POST` | `/api/feedback` | Submit rating & feedback |
| `POST` | `/api/waiter-call` | Trigger a waiter-call notification |
| `GET` | `/api/admin/analytics` | Sales & feedback analytics (admin only) |

> Full API documentation with request/response schemas lives in [`/docs`](./docs).

---

## 🖼️ Screenshots

<div align="center">

| Digital Menu | Live Bill | Admin Dashboard |
|---|---|---|
| _add screenshot_ | _add screenshot_ | _add screenshot_ |

</div>

> Replace the placeholders above with real screenshots or a short demo GIF once the UI is ready — it makes a huge difference on GitHub's project preview.

---

## 🗺️ Roadmap

- [x] QR-based table sessions
- [x] Real-time order sync via WebSockets
- [x] Digital bill & tax engine
- [ ] Multi-language menu support
- [ ] Loyalty points & rewards system
- [ ] Kitchen display system (KDS) view
- [ ] Offline-first PWA support
- [ ] Multi-branch / multi-café tenancy

---

## 🤝 Contributing

Contributions are welcome and appreciated!

1. Fork the project
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

Please open an issue first for major changes so we can discuss what you'd like to add.

---

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](./LICENSE) for details.

---

<div align="center">

Made with ☕, code, and a genuine dislike for paper menus.

If this project helped you, consider giving it a ⭐ — it really helps!

</div>
