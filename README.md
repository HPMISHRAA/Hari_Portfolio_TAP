# Personal Portfolio Hub (Project 01)

A premium, custom-built cyberpunk developer portfolio website serving as the central hub to track and link five different technical projects.

🚀 **[Live Deployment](https://hari-prasad-portfolio.netlify.app/)** | 📂 **[GitHub Repository](https://github.com/HPMISHRAA/Hari_Portfolio_TAP)**

---

### 📱 Interface Preview

<p align="center">
  <img src="screenshot_desktop.png" alt="Desktop View Preview" width="600" style="border-radius: 8px; border: 1px solid #10b981;">
  <br><br>
  <img src="screenshot_mobile.png" alt="Mobile View Preview" width="280" style="border-radius: 8px; border: 1px solid #10b981;">
</p>

---

## 🛠️ Features List
- **Typing effect hero introduction**: Seamless micro-animations for developer tags.
- **Glassmorphic interface & Custom Cursor**: Fully custom reactive cursor ring that morphs dynamically over interactive elements.
- **Interactive Tech Stack Chips**: A categorised grid highlighting skills and frameworks.
- **Vertical Experience & Education Timeline**: Clean vertical scroll layout with custom badges.
- **Project Portfolios (Categorised)**: Categorised projects tab switcher to filter and showcase active projects.
- **Resilient Contact Form**: Custom-built contact form integrated directly with a serverless Google Apps Script mailer, featuring offline redundancy database back-ups in browser LocalStorage.

---

## 💻 Tech Stack
- **Structure**: Semantic HTML5 markup
- **Styling**: Vanilla CSS3 (Custom properties, grid systems, HSL tailored neon variables, responsive media queries down to 360px)
- **Logic & Interactions**: Vanilla JavaScript (ES6+), custom cursor updates, scroll reveal observer, tab filter functions
- **Mail Backend**: Serverless Google Apps Script (utilizing Google MailApp API)

---

## 🎨 Design References
- **Aesthetic Inspiration**: Cyberpunk/Glassmorphic dark design patterns inspired by [Godly.website](https://godly.website/) and [Refero.design](https://refero.design/).
- **Animations**: Subtle, premium micro-animations inspired by modern layouts like [Aceternity UI](https://ui.aceternity.com/).

---

## 🤖 AI Tools Used & Disclosure
In compliance with assignment guidelines:
- **What the AI (Antigravity Assistant) did**:
  - Assisted in structuring the basic HTML layout and base CSS design parameters.
  - Setup the initial configuration for the contact form handleSubmit scripts and LocalStorage message logs.
  - Engineered the Google Apps Script integration to handle email delivery and updated the fetch handler to run with simple `text/plain` headers, resolving CORS preflight issues.
- **What the student did/customized**:
  - Fine-tuned responsive media queries to support precise alignments down to 360px screens.
  - Adjusted custom cursor lag speed and repaint rates for smooth rendering.
  - Configured variable tokens (fonts, colors, glows) to match personal branding.
  - Set up and tested the Google Apps Script Web App deployment parameters.

---

## 📝 What I Learned
Through building this portfolio, I gained deep experience in custom responsive layouts using vanilla CSS Flexbox and Grid. I also learned how to implement a secure serverless backend using Google Apps Script to route form submissions to Gmail, bypassing CORS preflight restrictions by optimizing the frontend request headers.

---

## ⚙️ Hidden Feature: Submissions Dashboard
All submitted messages are stored inside the browser's `localStorage` as an offline backup database.
- **How to Open**: Click the copyright text in the footer (`Designed & built by Hari Prasad · © 2026 · All rights reserved`) **exactly 5 times**.
- **Features**: View message log list, clear submissions data, or export submissions list as a `.json` file.

---

## ⚠️ Clone Affiliation Disclaimer
- The clone projects listed in this portfolio (such as TaskFlow, ChatSphere, SpringStore API, etc.) are built for learning and demonstration purposes only.
- These demonstration builds use placeholder assets, mock databases, and synthetic datasets.
- **Disclaimer**: These applications are **not affiliated** with, sponsored by, or endorsed by any commercial enterprise, brand, or service provider mentioned. They remain standalone academic learning clones.
