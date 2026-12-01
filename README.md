<div align="center">

# 🌱 AgriConnect AI

### Connecting Farmers to Better Markets Through Intelligent Net-Return Insights

**More than market prices. Better decisions for farmers.**

<br/>

[![Project](https://img.shields.io/badge/Project-AgriTech-16a34a?style=for-the-badge)]()
[![Hackathon](https://img.shields.io/badge/LEAP-AgriTech%20Hackathon%202026-15803d?style=for-the-badge)]()
[![Team](https://img.shields.io/badge/Team-INFRAMIND-0d9488?style=for-the-badge)]()
[![Status](https://img.shields.io/badge/Status-Hackathon%20MVP-f59e0b?style=for-the-badge)]()

<br/>

*Built during a 24-hour AgriTech hackathon to explore a practical question:*

### "Which market actually gives a farmer the best return after expenses?"

<br/>

</div>

---

## 🌾 The Problem

A market displaying the highest crop price does not necessarily offer the highest profit.

For small and marginal farmers, selling agricultural produce involves several hidden costs:

- Transportation to distant markets.
- Labour, loading and unloading expenses.
- Sorting, grading and packaging costs.
- Spoilage and quality deterioration during transit.
- Limited access to reliable buyers and market information.
- Dependence on local intermediaries due to time-sensitive harvests.

Existing market-price information can help farmers understand prices, but price alone does not tell them how much money they may actually retain.

**AgriConnect AI addresses this gap by focusing on estimated net earnings rather than simply displaying the highest listed price.**

---

## 💡 Our Solution

AgriConnect AI is a farmer-to-market connectivity platform designed to help farmers compare nearby selling opportunities, understand associated expenses, and explore connections with buyers and agricultural service providers.

Instead of recommending a market based only on its listed price, the platform considers:

- Crop and harvest quantity.
- Market price.
- Distance from the farmer's location.
- Transportation expenses.
- Labour and handling costs.
- Sorting and packaging expenses.
- Estimated transit spoilage.

The system then calculates estimated net earnings and ranks market options.

### The Core Idea

<div align="center">

**Net Earnings = Gross Revenue − Total Estimated Costs**

</div>

Where:

- Gross Revenue = Market Price × Harvest Quantity
- Total Estimated Costs = Transportation + Labour + Sorting + Packaging + Estimated Spoilage

The recommendation engine helps compare the financial outcome of different market options.

---

## ✨ Key Features

### 1. AI-Assisted Net-Return Recommendation

A calculation-driven recommendation engine compares market options using estimated revenue and expenses.

- Crop-based market comparison.
- Custom harvest quantity.
- Configurable search radius.
- Transportation cost estimation.
- Labour, sorting and packaging cost inputs.
- Estimated spoilage deduction.
- Top-three market ranking.

> The current recommendation engine uses deterministic calculations and sample market data. It does not use an LLM to calculate financial results.

### 2. Nearby Market Comparison

Farmers can explore market options within a configurable distance.

The prototype includes market locations such as:

- Mandya APMC
- Maddur
- Malavalli
- Srirangapatna
- Mysuru
- Bengaluru
- Ramanagara

The available markets depend on the data used by the respective prototype component.

### 3. Multi-Role Platform

AgriConnect AI explores the agricultural supply chain through multiple user roles.

| Role | Purpose |
|---|---|
| 🌱 Farmer | Compare markets and manage harvest lots |
| 🛒 Buyer | Discover available produce and submit offers |
| 🌾 FPO | Coordinate aggregation and collection |
| 🚚 Logistics | Support transportation and pickup coordination |
| 🤝 Market Agent | Coordinate inspection and market activities |
| 🏛️ APMC | Publish and manage reference-price information |

### 4. Farmer-to-Buyer Marketplace

The backend includes marketplace APIs for:

- Creating harvest lots.
- Viewing open harvest lots.
- Submitting buyer offers.
- Viewing submitted offers.

This creates a foundation for connecting farmers and potential buyers.

### 5. APMC Reference Price Workflow

The backend provides separate endpoints for publishing and viewing APMC reference prices.

This separates reference-price publishing from ordinary farmer and buyer marketplace operations.

### 6. Bilingual Interface

The frontend includes English and Kannada interface text to make the prototype more accessible to local users.

### 7. Mobile Application Foundation

The project includes a Capacitor-based Android application structure.

The frontend can be built and synchronized into the Android project for APK generation.

---

## 📸 Application Showcase

AgriConnect AI is designed to simplify the journey from harvest planning to market selection. Explore the interface, recommendation workflow, and key application screens below.

### 🔐 01. Login & Role-Based Access

A role-based entry point for the different stakeholders in the agricultural supply chain.

\<p align="center">
&#x20; \<img src="assets/screenshots/01-login-page1.png" width="85%" alt="AgriConnect AI English Login"/>
&#x20; \<br/>
&#x20; \<b>English Interface\</b>
\</p>

\<p align="center">
&#x20; \<img src="assets/screenshots/01-login-page2.png" width="85%" alt="AgriConnect AI Kannada Login"/>
&#x20; \<br/>
&#x20; \<b>Kannada Interface\</b>
\</p>

---

### 🌱 02. Problem & Research

An overview of the challenges faced by smallholder farmers, including local market dependency, post-harvest spoilage, and limitations of existing agricultural platforms.

\<p align="center">
&#x20; \<img src="assets/screenshots/03-farmer-dashboard.png" width="100%" alt="Problem and Research Dashboard"/>
\</p>

---

### ⚙️ 03. AI Net-Return Engine

Farmers can enter their crop type, harvest quantity, location, transportation rate, and buyer trust threshold.

The application uses these inputs to estimate spoilage and calculate potential net returns.

\<p align="center">   \<img src="assets/screenshots/04-market-comparision.png" width="100%" alt="Net Return Calculation Engine"/> \</p>

---

### 🏆 04. Top 3 Market Recommendations

The recommendation interface presents ranked market options with details such as modal price, distance, estimated spoilage, buyer trust, and net take-home value.

\<p align="center">
&#x20; \<img src="assets/screenshots/03-market-recommendations.png" width="100%" alt="Top Three Market Recommendations"/>
\</p>

---

### 🗺️ 05. Google Maps Route & Navigation

A route visualization showing the selected market destination, estimated travel distance, travel time, and transit information.

\<p align="center">
&#x20; \<img src="assets/screenshots/05-maps-recommendation.png" width="100%" alt="Google Maps Route Recommendation"/>
\</p>

---

### 🌍 06. Impact & Team

AgriConnect AI focuses on economic, environmental, and social impact while bringing together the members of Team INFRAMIND.

\<p align="center">
&#x20; \<img src="assets/screenshots/06-teammembers.png" width="100%" alt="AgriConnect AI Impact and Team"/>
\</p>

---


## 🧠 How the Recommendation Engine Works

The recommendation process follows a simple calculation pipeline.

```text
          FARMER INPUT
               |
               v
       Select Crop & Quantity
               |
               v
       Choose Location & Radius
               |
               v
       Enter Estimated Expenses
               |
               v
       FETCH MARKET OPTIONS
               |
               v
       CALCULATE GROSS REVENUE
               |
               v
       DEDUCT ESTIMATED COSTS
               |
               v
       CALCULATE NET EARNINGS
               |
               v
       RANK MARKET OPTIONS
               |
               v
       DISPLAY TOP 3 MARKETS
```

### Example Calculation

Suppose a farmer has 10 quintals of produce.

| Component | Example Value |
|---|---:|
| Market price | ₹2,500 / quintal |
| Gross revenue | ₹25,000 |
| Transportation | ₹1,000 |
| Labour | ₹500 |
| Sorting | ₹200 |
| Packaging | ₹300 |
| Estimated spoilage | ₹500 |
| **Estimated net earnings** | **₹22,500** |

*Illustrative calculation only. Actual values depend on crop, market, quantity and expenses.*

The market with the highest listed price may not always provide the highest estimated net return.

---

## 🏗️ System Architecture

AgriConnect AI follows a frontend–backend architecture.

```text
       ┌───────────────────────────────┐
       │          USERS                │
       │ Farmer | Buyer | FPO          │
       │ Logistics | Agent | APMC      │
       └───────────────┬───────────────┘
                       |
                       v
       ┌───────────────────────────────┐
       │       REACT FRONTEND          │
       │                               │
       │ Market Comparison             │
       │ Net-Return Interface          │
       │ Marketplace                   │
       │ Role-Based Screens            │
       │ English / Kannada             │
       └───────────────┬───────────────┘
                       |
                       v
       ┌───────────────────────────────┐
       │         FASTAPI               │
       │                               │
       │ Authentication API            │
       │ Recommendation API             │
       │ Market API                     │
       │ Marketplace API                │
       │ APMC API                       │
       │ Role API                       │
       └───────────────┬───────────────┘
                       |
             ┌─────────┴─────────┐
             v                   v
     ┌───────────────┐   ┌────────────────┐
     │   SQLite DB   │   │ Recommendation │
     │               │   │ Engine         │
     │ Users         │   │                │
     │ Market Prices │   │ Net Earnings  │
     │ Harvest Lots  │   │ Cost Analysis │
     │ Offers        │   │ Market Ranking│
     │ Transactions  │   └────────────────┘
     │ Audit Logs    │
     └───────────────┘
```

### Technology Flow

- **Frontend:** React + Vite
- **Backend:** FastAPI
- **Database:** SQLite
- **Validation:** Pydantic
- **Mobile:** Capacitor + Android
- **Icons:** Lucide React

---

## 🛠️ Tech Stack

<div align="center">

| Category | Technologies |
|---|---|
| Frontend | React, JavaScript, Vite, CSS |
| UI & Icons | Tailwind CSS CDN, Lucide React |
| Backend | Python, FastAPI |
| API Validation | Pydantic |
| Database | SQLite |
| Mobile | Capacitor, Android |
| Development | VS Code, Git, GitHub |

</div>

---

## 📁 Project Structure

```text
hackathon/
│
├── backend/
│   ├── app/
│   │   ├── auth.py
│   │   ├── config.py
│   │   ├── database.py
│   │   ├── main.py
│   │   │
│   │   ├── routers/
│   │   │   ├── apmc.py
│   │   │   ├── marketplace.py
│   │   │   ├── markets.py
│   │   │   ├── recommendations.py
│   │   │   └── roles.py
│   │   │
│   │   ├── services/
│   │   │   └── recommendation.py
│   │   │
│   │   └── schemas.py
│   │
│   ├── tests/
│   │   └── test_recommendation.py
│   │
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   │   ├── main.jsx
│   │   └── styles.css
│   │
│   ├── android/
│   ├── package.json
│   ├── capacitor.config.json
│   └── vite.config.js
│
├── mobile/
│   ├── package.json
│   ├── capacitor.config.json
│   └── sync-web.mjs
│
├── docs/
│   ├── ARCHITECTURE.md
│   └── DEMO_FLOW.md
│
├── APK_BUILD.md
├── DEPLOYMENT.md
├── INSTALL_MANUAL.md
├── MENTOR_ANSWERS.md
└── README.md
```

---

## ⚙️ Getting Started

### Prerequisites

Make sure you have installed:

- Python 3.10+
- Node.js and npm
- Git
- VS Code or another code editor

### 1. Clone the Repository

```bash
git clone https://github.com/varshiniv-dev/hackathon.git
cd hackathon
```

### 2. Set Up the Backend

```bash
cd backend
```

Create a virtual environment:

**Windows PowerShell**

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create the environment file:

```powershell
Copy-Item .env.example .env
```

Start the FastAPI server:

```bash
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

Backend:

```text
http://127.0.0.1:8000
```

Interactive API documentation:

```text
http://127.0.0.1:8000/docs
```

### 3. Set Up the Frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Vite will display the local development URL in the terminal.

### 4. Build the Frontend

```bash
npm run build
```

The production build is generated inside:

```text
frontend/dist/
```

The FastAPI application is configured to serve the built frontend when that directory exists.

---

## 🔌 Backend API Overview

The FastAPI backend exposes the following API groups:

| Endpoint | Method | Purpose |
|---|---|---|
| `/health` | GET | Check backend status |
| `/meta` | GET | Retrieve application metadata |
| `/auth/login` | POST | Authenticate demo users |
| `/recommendations` | POST | Generate market recommendations |
| `/markets` | GET | Retrieve market information |
| `/markets/prices` | GET | Retrieve market prices |
| `/marketplace/lots` | GET | View open harvest lots |
| `/marketplace/lots` | POST | Create a harvest lot |
| `/marketplace/offers` | GET | View offers |
| `/marketplace/offers` | POST | Submit a buyer offer |
| `/apmc/prices` | GET | View APMC reference prices |
| `/apmc/prices` | POST | Publish an APMC reference price |
| `/roles` | GET | Retrieve available platform roles |

Explore the full request and response schemas through:

`http://127.0.0.1:8000/docs`

---

## 📱 Android Application

The repository includes a Capacitor-based Android project.

To prepare the mobile build:

```bash
cd frontend
npm install
npm run build
```

Then:

```bash
cd ../mobile
npm install
npm run sync
npx cap add android
npx cap sync android
npx cap open android
```

Android Studio can then be used to generate an APK.

**Important:** A mobile device cannot access your laptop's `127.0.0.1:8000` backend. For real-device use, configure a deployed HTTPS backend URL before building the application.

More details: [`APK_BUILD.md`](APK_BUILD.md)

---

## 🌍 Real-World Relevance

AgriConnect AI explores several practical agricultural challenges:

| Challenge | Project Approach |
|---|---|
| Farmers compare prices without knowing actual expenses | Net-return calculations |
| Distant markets may reduce profits | Configurable market radius |
| Transportation affects selling decisions | Transport cost estimation |
| Produce requires handling and grading | Labour, sorting and packaging inputs |
| Farmers need buyer connections | Harvest lots and offers |
| Market information needs trusted publishing | APMC reference-price workflow |
| Agricultural services involve multiple stakeholders | Multi-role platform design |

The goal is not simply to display information, but to help farmers evaluate their selling options with more context.

---

## 🚧 Current Scope & Limitations

This repository represents a hackathon MVP and development prototype, not a production agricultural trading platform.

Current implementation notes:

- The frontend contains a sample market dataset for its demonstration interface.
- The backend recommendation engine uses predefined sample prices and market distances.
- The backend and frontend data flows are not yet fully unified.
- Government market-price API integration is not configured as a live production feed.
- Authentication currently uses a basic demo implementation and requires security improvements.
- Role-specific screens and backend authorization need stronger enforcement.
- External routing and live traffic integrations require configuration.
- The Android project provides a mobile build foundation; production deployment requires a reachable HTTPS backend.

These are important next steps for taking the prototype beyond its hackathon scope.

---

## 🔭 Future Improvements

- Integrate verified live market-price data from government sources.
- Unify frontend and backend market datasets.
- Add secure authentication, password hashing and role-based authorization.
- Introduce verified buyer and trader profiles.
- Improve nearby-market filtering using accurate geolocation.
- Integrate live maps, distance and route information.
- Add crop grading and sorting workflows, including tomato classification by colour and size.
- Include middleman commissions and additional handling expenses in net-return calculations.
- Add notifications for offers, price changes and pickup coordination.
- Expand Kannada support and accessibility.
- Add automated tests and production deployment.

---

## 🏆 Hackathon Journey

**LEAP AgriTech Hackathon 2026**

- 📍 Venue: G Madegowda Institute of Technology, Mandya
- 📅 Dates: 2–3 November 2026
- 🌾 Theme: Agriculture
- 👥 Team: INFRAMIND

The project was developed as part of a 24-hour innovation challenge focused on applying technology to real-world agricultural problems.

Our team was shortlisted among **137+ participating teams**.

The experience involved understanding the problem, designing a solution, building a working prototype, integrating frontend and backend components, and presenting the idea.

---

## 👩‍💻 Team INFRAMIND

Built with curiosity, collaboration and a focus on practical problem-solving.

**Project Contributor:** Varshini V

- GitHub: [@varshiniv-dev](https://github.com/varshiniv-dev)
- LinkedIn: [Varshini V](https://www.linkedin.com/in/varshini-v-cs)
- Portfolio: [varshiniv.dev](https://varshiniv.dev)

---

<div align="center">

### 🌱 Better Information. Smarter Market Decisions. Stronger Farmer Connections.

**AgriConnect AI — Technology with an agricultural purpose.**

<br/>

⭐ If you find this project interesting, consider giving the repository a star!

</div>
