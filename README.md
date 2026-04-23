# MilkTrack: Smart GPS-Based Dairy Management System

![Project Status](https://img.shields.io/badge/Status-Development-orange)
![License](https://img.shields.io/badge/License-MIT-blue)
![Local First](https://img.shields.io/badge/Cloud-Offline--First-green)

MilkTrack is a localized, full-stack management system designed to empower small-scale dairy societies in rural areas. It bridges the gap between traditional manual record-keeping and modern digital efficiency without requiring expensive cloud infrastructure.

## 🐄 Problem Statement
Small-scale dairy societies in rural sectors face significant hurdles:
- **Fragmented Collection**: Manual logs leading to errors and disputes.
- **Opacity**: Lack of real-time visibility for farmers into Fat % and earnings.
- **Logistics Blind Spots**: No way to track collection vans in transit.
- **Quality Disputes**: Inconsistent pricing for different milk qualities.
- **Financial Barriers**: Limited access to quick loans or digital financial logs.

## 🚀 Proposed Solution
MilkTrack provides a **Local-First Architecture** that functions entirely on a society's local area network (LAN).

### Core Features
1.  **📍 Real-time GPS Van Tracking**: Monitor collection vans via mobile GPS coordinates using the Driver Console.
2.  **🥛 Smart Quality-Tiering**: Automated classification (Premium, Standard, Rejected) based on Fat % to ensure fair payouts.
3.  **💳 Digital Financial Services**: Built-in wallet for farmers and a seamless loan/advance request system based on production records.
4.  **📦 Automated Inventory**: Real-time tracking of cattle feed, cans, and storage tank capacity with smart alerts.
5.  **🌐 Multilingual Support**: Fully localized interface in **English and Kannada** to ensure accessibility for semi-literate users.
6.  **🤖 AI Insights**: Simulated production forecasting to help managers anticipate supply fluctuations.

---

## 🏗️ System Architecture

The project follows a decentralized local-central model where data is stored on a central PC within the society, accessible by any device on the network.

```mermaid
graph TD
    subgraph "Farmers & Drivers (Mobile Web)"
        A[Farmer Dashboard]
        B[Van Driver Console]
    end

    subgraph "Local Society Server (Central PC)"
        C[Flask API Server]
        D[(Local MongoDB Database)]
        C <--> D
    end

    subgraph "Operational Dashboards (Admin PC)"
        E[Admin Command Center]
        F[Milk Collection Interface]
        G[Inventory & Loan Manager]
    end

    A <--> C
    B -->|GPS & Collection Logs| C
    C <--> E
    C <--> F
    C <--> G
```

---

## 🔁 Project Flow Diagrams

### 1. Milk Collection Process
This diagram illustrates the journey of milk from the farmer to the society storage.

```mermaid
sequenceDiagram
    participant F as Farmer
    participant V as Van Driver/Collector
    participant S as Flask Server
    participant DB as MongoDB
    
    F->>V: Handover Milk
    V->>V: Test Fat % & Quantity
    V->>S: POST /api/milk/collect (Data: Fat, Qty, FarmerID)
    S->>S: Pricing Engine: Calculate Tier & Fair Price
    S->>DB: Save Record & Update Farmer Wallet
    S-->>V: Return Success (Tier: Premium/Standard)
    V-->>F: Issue Digital/Paper Receipt
```

### 2. Loan Request & Approval Flow
```mermaid
graph LR
    A[Farmer] -->|Request Loan| B(Flask API)
    B -->|Store Pending| C[(Database)]
    D[Society Admin] -->|Review Dashboard| B
    B -->|Fetch History| C
    D -->|Approve/Reject| B
    B -->|Update Status| C
    B -->|Notify| A
```

---

## 🛠️ Tech Stack

- **Frontend**: 
  - **Framework**: React.js (Vite)
  - **Styling**: Vanilla CSS (Tailwind-Ready)
  - **Icons**: Lucide-React
  - **Data Viz**: Recharts
  - **Localization**: i18next

- **Backend**: 
  - **Language**: Python 3.10+
  - **Framework**: Flask
  - **Auth**: JWT (JSON Web Tokens) & Bcrypt
  - **ORM/DB**: PyMongo / MongoDB

- **Database**: 
  - **Local Instance**: MongoDB Community Edition

---

## 📂 Project Structure

```text
Gps-milk-tracking/
├── backend/                # Flask API Server
│   ├── models/             # Schema Definitions
│   ├── routes/             # API Endpoints
│   ├── controllers/        # Business Logic
│   ├── utils/              # Pricing Engine & AI Logic
│   └── app.py              # Entry Point
├── frontend/               # React Vite Application
│   ├── src/
│   │   ├── components/     # UI Components (Admin, Farmer, Driver)
│   │   ├── context/        # State Management
│   │   ├── i18n/           # Translation Files (EN/KN)
│   │   └── App.jsx
│   └── index.html
└── README.md
```

---

## ⚙️ Installation & Setup

### Prerequisites
- Python 3.10+
- Node.js (v18+)
- MongoDB installed locally

### Step 1: Backend Setup
1. Navigate to the backend folder:
   ```bash
   cd backend
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Create a `.env` file:
   ```env
   MONGODB_URI=mongodb://localhost:27017/milk_dairy_db
   JWT_SECRET=your_secret_key
   ```
4. Start the server:
   ```bash
   python app.py
   ```

### Step 2: Frontend Setup
1. Navigate to the frontend folder:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the dev server:
   ```bash
   npm run dev
   ```

---

## 👥 Team
- **Project Lead**: Kanyashree C J
- **Development**: Powered by **Antigravity** (Google DeepMind)

---

## 📄 License
This project is licensed under the MIT License - see the LICENSE file for details.
