# 📰 Trendy News – Dynamic Web Application

A lightweight, responsive news platform built with **React.js** and **Vite**, powered by **Currents API**. This application fetches real-time global news headlines, categorizes top stories dynamically, and features live keyword search.

🔗 **Live Demo:** [navneetsingh19171425-5819.vercel.app](https://navneetsingh19171425-5819.vercel.app)

---

## ✨ Key Features

* **⚡ Real-Time News Retrieval:** Fetches live global headlines across various topics (Sports, Politics, Entertainment, Health, Technology) via RESTful API integration.
* **🔍 Dynamic Keyword Search:** Allows users to query specific topics in real time via search bar inputs.
* **📱 Responsive Layout:** Structured card component grid designed for seamless viewing across desktop and mobile browsers.
* **🛡️ Defensive Data Handling:** Includes validation logic for missing images or missing payloads to prevent rendering errors.
* **🚀 Automated CI/CD:** Deployed using Vercel with automatic builds hooked up to main branch pushes.

---

## 🛠️ Tech Stack

* **Frontend:** React.js (`useState`, `useEffect`)
* **Build Tool:** Vite
* **API Integration:** Currents API
* **Styling:** CSS3

---

## ⚙️ Project Architecture & Data Flow

```text
src/
├── Card.jsx         # Functional component rendering individual news cards
├── Newspaper.jsx    # Primary state container, handles user input and API fetching
├── App.jsx          # Root application component
└── index.css        # Global application styling