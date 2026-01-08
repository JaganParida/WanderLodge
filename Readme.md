# WanderLodge

> A full-stack vacation rental platform connecting travelers with curated stays and giving hosts real-time booking analytics.

**WanderLodge** delivers an end-to-end hospitality workflow featuring interactive property discovery, dynamic per-night pricing, instant reservations, and a dedicated host management suite.

## 🛑 Copyright & Usage Notice
**STRICTLY CONFIDENTIAL AND PROPRIETARY**
Forking, cloning, copying, or distributing this repository in any form is **strictly prohibited**. All rights reserved.

---

## 🌟 Platform Features

### 🤵 For Users (Travelers)
* **Discover Unique Stays**: Browse properties globally with interactive mapping (Leaflet/OpenStreetMap).
* **Smart Category Filters**: Explore niche categories like Beachfront, Castles, Tiny Homes, and Trending.
* **WanderLodge AI Concierge**: Built-in intelligent chatbot assistant to help guests find properties, answer questions, and provide immediate support anywhere on the platform.
* **Dynamic Pricing Engine**: Accurate, real-time pricing calculated dynamically per-guest, per-night, inclusive of taxes and service fees.
* **Instant Booking System**: Select available dates, specify guests (respecting property capacity), and lock in reservations.
* **Digital Tickets & Invoices**: Access aesthetic, print-ready digital boarding passes (PNG) and professional invoices (PDF) directly from the user dashboard.
* **Wishlist Management**: Save favorite properties to revisit later.
* **Review & Rating System**: Leave reviews, rate stays, and view verified feedback from other guests.
* **User Dashboard**: A central hub to manage upcoming trips, past bookings, and account settings.

### 🏠 For Hosts
* **Comprehensive Analytics Dashboard**: Visualize property performance, total revenue, and booking trends through interactive charts and graphs.
* **Property Management**: Effortlessly create, update, or delete property listings. Upload high-quality images and manage amenities.
* **Reservation Control**: Full autonomy to Accept or Reject incoming booking requests.
* **Automated Calendar Management**: Dates are automatically blocked off once a booking is confirmed, preventing double-bookings.
* **Custom Confirmations**: Secure, custom-built confirmation modals replace native browser alerts for a premium feel.
* **Host Profile Setup**: Manage host identity to build trust with potential guests.

---

## 🛠️ Technology Stack

**Frontend**
* **React + Vite**: Lightning-fast UI rendering and module bundling.
* **Tailwind CSS**: Modern, utility-first styling for a sleek, responsive, and highly aesthetic design.
* **Lucide React**: Premium icon set for consistent visual language.
* **html2canvas & jsPDF**: Client-side generation of high-quality downloadable tickets and invoices.
* **Recharts**: Responsive charting library for host analytics.

**Backend**
* **Node.js & Express.js**: Robust API architecture.
* **MongoDB & Mongoose**: Flexible, schema-based NoSQL database for managing listings, users, and bookings.
* **JWT Authentication**: Secure, token-based user sessions.

---

## 🚀 Architectural Highlights
* **Responsive Layouts**: 100% mobile, tablet, and desktop friendly without layout breaks.
* **Optimized Image Handling**: Cross-origin anonymous image loading ensures stable PDF/Ticket exports.
* **State Management**: Complex, asynchronous React state handling using `useMemo`, `useEffect`, and Context API for peak performance.

---
*© WanderLodge Inc. All Rights Reserved.*
