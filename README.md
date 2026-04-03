# Ledger — Finance Dashboard

A clean, interactive finance dashboard built with vanilla HTML, CSS, and JavaScript. No build tools, no dependencies — just open `finance-dashboard.html` in any browser.

---

## 🚀 Setup Instructions

1. **Download/Clone the Repository**: Ensure you have the project files on your local machine.
2. **Open in Browser**: Since this is a vanilla HTML/JS project without any build requirements, simply double-click the `finance-dashboard.html` file to open it in your default web browser (Chrome, Firefox, Safari, Edge, etc.).
3. **Optional (Local Server)**: If you prefer using a local development server, you can use tools like VS Code Live Server or Python's `http.server`. 

---

## 🧠 Overview of Approach

The application is structured as a single-page application (SPA) housed entirely within an HTML file to ensure maximum portability and ease of setup. 
- **Structure**: Vanilla HTML5 for semantic page layout.
- **Styling**: Vanilla CSS utilizing CSS variables for easy theming (e.g., Light/Dark mode) and responsive design principles (Flexbox/Grid).
- **Interactivity**: Vanilla JavaScript handles data manipulation, DOM updates, event listeners, and data persistence via browser `localStorage`.
- **Data Visualization**: Integrated with **Chart.js** to render dynamic data visualizations (Line, Doughnut, and Bar charts).
- **Animations**: **GSAP** (GreenSock Animation Platform) is utilized to add smooth entrance animations and state transitions for a premium UI feel.
- **Currency Format**: Fully localized to utilize Rupees (Rs) as the primary currency symbol for all financial metrics.
- **Mock API Architecture**: Simulates database interactions to mirror real-world data handling.

---

## ✨ Features

### Dashboard Overview
- **4 Summary Cards** — Total Balance, Monthly Income, Monthly Expenses, Net Savings, complete with percentage change badges indicating month-over-month performance.
- **Balance Trend** — A running net balance line chart mapped over the last 6 months.
- **Spending Breakdown** — A dynamic doughnut chart visualizing the current month's expenses across various categories.
- **Income vs Expenses** — A bar chart offering a clear, side-by-side comparison of monthly inflows and outflows.
- **Top Categories** — A horizontal bar list ranking all-time spending categories by volume.

### Transactions Management
- **Seed Data** — Pre-loaded mock transactions covering a 6-month period for immediate visualization.
- **Search & Filter** — Live text search across descriptions and categories, coupled with dropdown filters for transaction type, category, and month.
- **Sort & Pagination** — Clickable column headers for ascending/descending sorting, with smart pagination controls.
- **Full CRUD Operations** — Add, Edit, and Delete controls available via an intuitive modal form with input validation (Available in Admin mode).
- **Export Functionality** — One-click export feature allowing users to download all transaction data in CSV format.

### Role-Based Access Control (UI)
- **Role Toggle** — Switch effortlessly between **Admin** and **Viewer** roles via the sidebar toggle.
- **Admin Privileges** — Unlocks mutation controls: Add, Edit, Delete, and the Actions column in the data table.
- **Viewer Restrictions** — Enforces a read-only view interface, removing modification controls.
- **State Persistence** — The selected role state persists across page reloads using browser local storage.

### Smart Insights
- **Insight Cards** — Real-time metrics including top spending category, savings rate, MoM expense changes, and average transaction size.
- **Automated Observations** — Contextual, text-based financial observations dynamically generated based on the current dataset.

### Premium UX & Polish
- **Dark & Light Mode** — Seamless theme toggle, persistent via `localStorage`, transforming the entire dashboard aesthetic.
- **Responsive Design** — Transitions fluidly from desktop grid layouts to a mobile-friendly layout.
- **Data Persistence** — All transactions (including newly added, edited, or deleted ones) survive page refreshes thanks to `localStorage`.
- **Smooth Animations** — Staggered load-ins, smooth chart rendering, and interactive hover states powered by GSAP.

---

## 📁 File Structure

```
finance-dashboard.html   — single self-contained file with HTML, CSS, and JS
README.md                — project documentation
```

All CSS lives in a `<style>` block and all JS in a `<script>` block, within the same HTML file for quick evaluation and extreme portability.
