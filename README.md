# Hostel Management System

A lightweight, single-file, browser-based **Hostel Management System** built with pure HTML, CSS, and Vanilla JavaScript. It runs completely offline using `localStorage` and `sessionStorage` with no backend or database setup required.

---

## Features

- **Admin Authentication:** Secure first-run password setup and login using SHA-256 hashing via the Web Crypto API.
- **Dashboard:** Overview cards for active students, total rooms, vacant seats, monthly collection, total due, and open complaints, plus a 6-month Income vs. Expense bar chart.
- **Student Management:** Add, edit, search, filter (Active/Left), and transfer students between rooms with guardian details and phone number validation (`01[3-9]xxxxxxxx`).
- **Room Management:** Track room numbers, floors, capacities (1–50), visual seat occupancy (`●`/`○`), and monthly rent. Prevents deleting occupied rooms or reducing capacity below current occupancy.
- **Fees & Billing:**
  - Automatically generate monthly rent bills for active students.
  - Record full or partial payments via Cash, bKash, Nagad, or Bank.
  - View payment history and print payment receipts.
- **Meal Management:**
  - Track daily Breakfast, Lunch, and Dinner per student.
  - Bulk-add daily meals for all active students.
  - Calculate running meal rates from monthly Bazar expenses.
  - Finalize completed months to automatically generate meal bills and lock entries.
- **Expense Tracking:** Log and filter expenses by month across categories (`Bazar`, `Electricity`, `Water`, `Gas`, `Internet`, `Salary`, `Repair`, `Other`).
- **Complaints:** Record and track student complaints with statuses (`Pending`, `In Progress`, `Solved`).
- **Monthly Reports:** View and print monthly summaries including income received, categorized expenses, net balance, and dues.
- **Backup & Sample Data:** Export all data to a `.json` file, import validated backups, and load/remove sample data for testing.

---

## How to Run

1. Download or clone this repository.
2. Open `index.html` in any modern web browser (Chrome, Firefox, Edge, etc.).
3. On your first visit, set an **Admin Password** (at least 6 characters).
4. Log in to start managing the hostel.

> **Note:** No server, Node.js, or database installation is required.

---

## Usage Tips

- **Try with Sample Data:** Go to the **Backup** page and click **Load sample data** (works only when the system is empty). You can remove it anytime with **Remove sample data**.
- **Regular Backups:** Since data is stored inside the browser's `localStorage` (under the `hms_` prefix), clearing browser data will delete your records. Use **Backup → Export data** regularly to save a `.json` copy.
- **Currency & Locale:** Formatted for Bangladeshi Taka (`৳`) and local Bangladesh timezone dates.

---

## Tech Stack

- **Frontend:** HTML5, CSS3 (Responsive Grid/Flexbox, CSS Animations, Print Styles), Vanilla JavaScript (ES6+)
- **Storage:** Browser `localStorage` & `sessionStorage`
- **Security:** Web Crypto API (`SHA-256` with random salt)

---

## Project Structure

Everything is bundled cleanly into a single `index.html` file with modular script sections:

- `storage.js` – Data persistence, ID counters, import/export
- `utils.js` – Currency, date, phone validation, HTML escaping
- `ui.js` – Toast notifications and confirmation dialogs
- `auth.js` – Password hashing, login, and logout
- `crud.js` – Reusable table, search, filter, and modal form engine
- `rooms.js`, `students.js`, `fees.js`, `meals.js`, `expenses.js`, `complaints.js` – Core management modules
- `dashboard.js`, `reports.js`, `backup.js`, `app.js` – Analytics, printing, backup, and hash routing
```[cite: 1]
