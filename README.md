# neet-2028
A neet progress tracker 
# 🎯 NEET 2028 Command Center — Study Tracker & Class 11 Recovery Guide

A single-file, zero-dependency web application built for **Class 12 students preparing for NEET UG 2028** while systematically recovering a Class 11 backlog.

🌐 **Live Web App:** [https://zaqmlpxswnko.github.io/neet-2028/](https://zaqmlpxswnko.github.io/neet-2028/)

---

## ✨ Key Features

- **⏳ Live NEET 2028 Countdown & Command Dashboard:** Tracks days remaining until May 2028, monitors overall syllabus completion, separates **Class 12 (70% priority)** from **Class 11 (30% recovery)** progress, and surfaces an automated **Rescue Queue** of high-priority Class 11 prerequisite chapters.
- **📚 Complete Interactive NEET UG Syllabus Tracker:** Covers all Class 11 and Class 12 chapters across **Physics, Physical Chemistry, Organic Chemistry, Inorganic Chemistry, Botany, and Zoology** with 4-stage mastery checkboxes (*Lectures/NCERT*, *10Y PYQs*, *Short Notes*, *3x Revision*), confidence ratings, and instant subject/class/status filters.
- **⚖️ 70:30 Recovery Roadmap & Dynamic Timetable Builder:** Splits daily self-study hours into a 70% Class 12 mastery block and a 30% Class 11 backlog block alongside a structured 4-phase roadmap through May 2028.
- **🔗 Class 11 → Class 12 Prerequisite & Twin-Chapter Map:** Maps essential Class 11 foundations directly to dependent Class 12 chapters (e.g., *GOC → Haloalkanes*, *Chemical Bonding → Coordination Compounds*, *Gravitation ↔ Electrostatics*).
- **📊 Mock Test Tracker (720 Scale) & Mistake Notebook:** Logs subject-wise test scores (Physics, Chemistry, Biology) with a progression chart, paired with a digital error notebook for NCERT line misses, silly errors, and conceptual traps.
- **💾 Offline-First Persistence & JSON Backup:** Auto-saves all data in browser `localStorage` with one-click JSON export and import for cross-device backups.

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Structure** | Semantic HTML5 (Single-File Architecture) |
| **Styling** | Tailwind CSS (CDN) + Custom Dark/Light Theme Variables |
| **Logic & Charts** | Vanilla JavaScript (ES6+) & Canvas/SVG Data Visualization |
| **Storage** | Browser `localStorage` + JSON File Export/Import |
| **Hosting** | GitHub Pages (`main` branch, `/root`) |

---

## 📱 How to Install as a Mobile App (PWA-Style)

1. Open [https://zaqmlpxswnko.github.io/neet-2028/](https://zaqmlpxswnko.github.io/neet-2028/) in **Chrome** (Android) or **Safari** (iPhone).
2. **Android:** Tap the **`⋮`** menu in the top-right corner → **Add to Home screen** → **Install / Add**.
3. **iPhone:** Tap the **Share** icon (`↑` inside a square) → **Add to Home Screen** → **Add**.
4. *(Recommended)* Export a `.json` backup from the app's header every week to keep a safe copy of your progress.

---

## 💻 Running Locally

No build tools, package managers, or backend servers are required:

```bash
git clone [https://github.com/Zaqmlpxswnko/neet-2028.git](https://github.com/Zaqmlpxswnko/neet-2028.git)
cd neet-2028
