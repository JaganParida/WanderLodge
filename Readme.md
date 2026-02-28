# WanderLodge

> A full-stack vacation rental platform connecting travelers with curated stays and giving hosts real-time booking analytics.

**WanderLodge** delivers an end-to-end hospitality workflow featuring interactive property discovery, dynamic per-night pricing, instant reservations, and a dedicated host management suite.

## 🛑 Copyright & Usage Notice

> **Strictly Confidential & Proprietary** — Forking, cloning, copying, or distributing this repository in any form is strictly prohibited. All rights reserved.

---

## 🌟 Platform Features

### 🤵 For Users (Travelers)
- **Discover Unique Stays:** Browse global listings on interactive maps powered by Leaflet and OpenStreetMap.
- **Smart Category Filters:** Explore curated categories including Beachfront, Castles, Tiny Homes, and Trending.
- **WanderLodge AI Concierge:** Built-in assistant helping guests discover properties and get instant answers across the platform.
- **Dynamic Pricing Engine:** Real-time calculation per guest and per night, automatically accounting for taxes and service fees.
- **Instant Booking System:** Date selection and capacity-aware guest validation to confirm reservations smoothly.
- **Digital Tickets & Invoices:** Downloadable, print-ready boarding passes (PNG) and itemized invoices (PDF) from the traveler dashboard.
- **Wishlist Management:** Bookmark favorite stays for quick comparison and future trip planning.
- **Review & Rating System:** Submit stay ratings, write reviews, and browse feedback from previous guests.
- **User Dashboard:** Centralized hub to track upcoming trips, past reservations, and account preferences.

### 🏠 For Hosts
- **Comprehensive Analytics Dashboard:** Track property performance, total revenue, and booking trends with interactive charts.
- **Property Management:** Create, edit, or remove listings with image uploads and structured amenity controls.
- **Reservation Control:** Review incoming guest requests with one-click Accept and Reject actions.
- **Automated Calendar Management:** Confirmed bookings automatically block occupied dates to prevent double-booking.
- **Custom Confirmations:** Dedicated in-app confirmation modals replace native browser dialogs for clearer actions.
- **Host Profile Setup:** Manage verified host details to build confidence with prospective travelers.

---

## 🛠️ Technology Stack

| Layer | Technologies & Purpose |
| :--- | :--- |
| **Frontend Core** | React + Vite for fast UI rendering and module bundling |
| **Styling & Icons** | Tailwind CSS and Lucide React for responsive, consistent UI |
| **Exports & Charts** | html2canvas, jsPDF (tickets/invoices), and Recharts (host analytics) |

| **Backend API** | Node.js & Express.js REST architecture |
| **Database** | MongoDB & Mongoose schemas for listings, users, and bookings |
| **Authentication** | JWT-based sessions and Passport authentication |

---

## 🚀 Architectural Highlights

- **Responsive Layouts:** Adapted cleanly across mobile, tablet, and desktop viewports.
- **Optimized Image Handling:** Cross-origin anonymous image loading for reliable PDF and PNG ticket exports.
- **State Management:** Asynchronous React state coordinated via `useMemo`, `useEffect`, and the Context API.

---

## 📁 Project Structure

- `api/` — Serverless entrypoints for production deployment
- `backend/` — Express API server, models, controllers, and middleware
- `frontend/` — React + Vite client application
- `scripts/` — Unified monorepo build helpers

---

*© 2026 WanderLodge. All Rights Reserved.*
