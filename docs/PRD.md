# 🌱 Product Requirements Document (PRD)
## Farmers Rural Economic Ecosystem

> **Version:** 1.0.0  
> **Status:** Approved  
> **Target Audience:** Small-Scale Farmers, Industrial & Business Buyers, Transporters, Heavy Equipment Owners, Retail Consumers, Micro-Insurance Partners, Platform Administrators.

---

## 1. Problem Statement & Mission

Small-scale farmers and rural agricultural workers face critical structural vulnerabilities:
1. **Middleman Exploitation:** Intermediaries extract up to 40-60% of crop value due to fragmented market access.
2. **Capital & Logistics Bottlenecks:** Upfront transport costs block direct market access, forcing reliance on informal high-interest debt.
3. **Post-Harvest Waste & Burning:** Crop residues (stubbles, husks, bagasse) are burned due to lack of buyer access, releasing gigatons of CO₂.
4. **Safety & Fraud Vulnerabilities:** Fake harvest listings, non-payment, transit collisions, and uninsured heavy machinery rentals erode trust.

**Mission:** Build an open-source, multi-tenant digital infrastructure engineered to eliminate middleman exploitation, monetize agricultural waste into circular economy revenue, democratize heavy equipment access (Equipment-as-a-Service), and automate safe regional logistics.

---

## 2. Core Platform Actors

| Actor | Key Objectives & Functionality |
| :--- | :--- |
| **Farmer** | Publishes fresh produce & agri-waste listings with mandatory live video verification; rents machinery; books transport with deducted escrow. |
| **Business / Industrial Buyer** | Participates in dynamic B2B bidding for bulk produce and secures agricultural biomass for biofuel/paper production. |
| **Equipment Owner** | Lists heavy machinery (tractors, harvesters, seeders, drones) for hourly/daily Equipment-as-a-Service (EaaS) rentals. |
| **Transporter** | Manages freight transit, real-time GPS tracking, and receives instant freight payouts deducted automatically from buyer escrow. |
| **Retail Customer (D2C)** | Purchases farm-direct produce in household quantities at transparent fixed retail rates. |
| **Insurance Provider** | Issues automated API micro-insurance policies covering transit loss and equipment rental damages. |
| **Platform Admin** | Moderates user verification, oversees dispute resolution, monitors active GPS vehicle rerouting, and handles emergency SOS escalations. |

---

## 3. Architecture & Functional Specification

### A. Dynamic B2B Bidding & Agri-Waste Monetization
- **B2B Auction Engine:** Buyers place dynamic bids on fresh harvests and bulk agri-waste with minimum reserve prices.
- **Agri-Waste Monetization Formula:**
  $$\text{Monetization Value} = \text{Weight (kg)} \times \text{Market Rate per kg}$$
  Residual biomass (wheat straw, paddy stubble, sugarcane bagasse) is mapped directly to industrial paper and energy plant buyers.

### B. Secure Escrow & Deducted Freight System
- **Escrow Locking:** Total buyer payment is deposited safely into platform escrow upon order confirmation.
- **Deducted Freight Payout Math:**
  $$\text{Buyer Total} = \text{Crop Value} + \text{Freight Fare} + \text{Micro-Insurance Fee}$$
  $$\text{Farmer Net Payout} = \text{Buyer Escrow} - \text{Freight Fare} - (0.005 \times \text{Total}) - \text{Insurance Fee}$$
  $$\text{Transporter Payout} = \text{Freight Fare}$$
  $$\text{Platform Fee} = 0.01 \times \text{Total} \quad (0.5\% \text{ split between buyer and seller})$$
- Eliminates upfront cash requirements for smallholders.

### C. Trust, Safety & Anti-Fraud Architecture
- **Live In-App Farm Video Verification:** Restricts listing creation to live device camera feeds with GPS location and timestamp validation (gallery uploads blocked).
- **Delivery Proof Checkpoints:** Mandatory photo upload and GPS match before escrow release.
- **Automated SOS Crash & Fall Switch:** Continuous monitoring of mobile sensor data ($g$-force threshold $> 4.5g$). Triggers a 30-second warning prompt; if unacknowledged, automatically alerts admins, transmits emergency GPS coordinates, freezes order escrow, and triggers recovery dispatch.
- **Active Vehicle Tracking & Instant Rerouting:** Real-time GPS polling updates vehicle telemetry every 10 seconds. In case of transit breakdown or collision, system permits automated 100% buyer refund or instant rerouting to the nearest alternate verified supplier.

---

## 4. Technical Stack Summary

- **Backend API:** Python 3.11+ / FastAPI / SQLModel / Async SQLAlchemy / SQLite (dev) / PostgreSQL (prod).
- **Web Frontend:** React 18 / Vite / Tailwind CSS / Lucide Icons / Recharts.
- **Mobile Client:** React Native / Expo / Expo Camera / Expo Sensors / Expo Location.
- **Documentation & Assets:** Markdown PRD + Lifecycle Blueprint diagram.
