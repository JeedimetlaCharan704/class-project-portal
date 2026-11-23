# 🎓 Class Project Submission Portal (3rd Year)

A lightweight, zero-database web application hosted on Vercel for classmates to submit and review **Project Abstracts**, **Literature Surveys**, and **Attached Documents (PDF/Word/PPT)** in real time.

Live URL: **[https://class-portal-vercel.vercel.app](https://class-portal-vercel.vercel.app)**

---

## 🚀 Features

- **Zero-Database Architecture**: Powered by serverless API routes that directly interface with GitHub contents API as atomic, version-controlled cloud storage.
- **Collaborative Class Directory**: All 25 classmates can view submitted projects in real time, read abstracts, and check domain choices to prevent topic conflicts.
- **File Uploads**: Supports PDF, DOCX, and PPT document uploads directly from mobile or desktop.
- **25-Student Progress Indicator**: Live counter and progress bar tracking total class submissions.
- **Search & Filter**: Search by Roll Number, Student Name, or filter by domain (AI/ML, Web, IoT, Cyber Security, etc.).
- **1-Click CSV/Excel Export**: Download all submissions directly as a spreadsheet for college faculty review.

---

## 🛠️ Tech Stack

- **Frontend**: HTML5, Tailwind CSS (CDN), Lucide Icons
- **Backend**: Vercel Serverless Functions (Node.js)
- **Data & File Storage**: GitHub REST API (No SQL/NoSQL database needed)
- **Deployment**: Vercel Global Edge Network

---

## 📂 Project Structure

```
class-portal-vercel/
├── api/
│   ├── submit.js        # Serverless API: commits submissions & files to GitHub
│   └── submissions.js   # Serverless API: fetches real-time class submissions
├── public/
│   └── index.html       # Single-page application with form & live feed
├── package.json
└── vercel.json          # Routing & edge configuration
```

---

## 💻 Local Setup & Deployment

1. Clone this repository:
   ```bash
   git clone https://github.com/JeedimetlaCharan704/class-project-portal.git
   cd class-project-portal
   ```

2. Deploy to Vercel:
   ```bash
   vercel --prod
   ```
