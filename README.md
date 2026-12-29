# Kamal Raj A P — Portfolio Website

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Firebase](https://img.shields.io/badge/Firebase-Firestore-FFCA28?logo=firebase&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/Hosted%20on-GitHub%20Pages-222222?logo=githubpages&logoColor=white)

Personal developer portfolio website for **Kamal Raj A P**, Full-Stack Developer based in Madurai, India. Showcases projects, technical skills, work experience, internships, education, achievements, certifications, downloadable resume, and a working contact form powered by **Firebase Firestore** and **EmailJS**.

---

## Live Demo

**[kamalrajchandran11-svg.github.io/kamal-portfolio](https://kamalrajchandran11-svg.github.io/kamal-portfolio/)**

*(Automatically deployed via GitHub Actions on every push to `main`.)*

---

## Features

- **Dark / Light Mode Toggle** — Persisted in `localStorage` (defaults to dark mode).
- **Responsive Design** — Adapts cleanly across desktop, tablet, and mobile with a collapsible hamburger menu.
- **Sticky Navbar & Active Section Highlighting** — Highlights the current section while scrolling.
- **Scroll Reveal Animations** — Smooth reveal transitions as sections enter the viewport.
- **Resume Preview & Download** — View or download `Kamal-Raj-Developer-Resume.pdf` directly from the site.
- **Certificates Viewer** — Dedicated PDF viewer links for Oracle Academy, MongoDB University, and ICT Academy certificates.
- **Working Contact Form** — Saves submissions to **Firebase Firestore** (`contacts` collection) and sends email notifications via **EmailJS** with live submission feedback.

---

## Portfolio Sections

| Section | Description |
|---|---|
| **Home** | Hero intro, quick actions, profile photo, and social links |
| **About Me** | Background summary and core strengths |
| **Resume** | View online or download PDF resume |
| **Skills** | Programming, Frontend, Backend, Databases, and Tools & Concepts (with Devicon icons) |
| **Projects** | Featured full-stack & AI projects with tech stacks and links |
| **Experience** | PHP / Laravel 13, MS SQL Server, Angular, Sanctum & Stripe API role at Pydun Technologies |
| **Internships** | Full-Stack Developer internships at FuturiK Technologies and Zaalima Development Pvt. Ltd. |
| **Education** | M.Sc & B.Sc Computer Science (Thiagarajar College) and schooling timeline |
| **Achievements** | Hackathon and technical event awards |
| **Certifications** | Database Design, MongoDB Basics, and Soft Skills & Communication |
| **Leadership** | Placement Representative at Thiagarajar College |
| **Contact** | Email, phone, location, social links, and interactive contact form |

---

## Featured Projects

1. **Cognitive Memory Games** (`HTML`, `CSS`, `JavaScript`, `PHP`, `MySQL`) — Interactive web app with authentication, dashboards, score tracking, and an admin analytics panel.
2. **Real-Time Efficient Paint Inventory & House Design Visualization** (`ASP.NET`, `MS SQL Server`, `REST APIs`, `Gemini API`) — Full-stack system for MRM Paint with ordering, reporting, and AI-assisted paint color visualization.
3. **AI-Powered Applicant Tracking System** (`React.js`, `Node.js`, `Express.js`, `MongoDB`, `Material UI`) — Recruitment platform featuring applicant/recruiter dashboards and resume management.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| Fonts & Icons | Google Fonts (`Inter`, `Outfit`), Font Awesome 6, Devicon |
| Backend Services | Firebase Firestore (message storage), EmailJS (email delivery) |
| Deployment | GitHub Pages + GitHub Actions (`.github/workflows/static.yml`) |

---

## Project Structure

```text
kamal-portfolio/
├── .github/
│   └── workflows/
│       └── static.yml                  # GitHub Pages auto-deploy workflow
├── certificates/
│   ├── database-design-certificate.pdf
│   ├── mongodb-basics-certificate.pdf
│   └── soft-skills-communication-certificate.pdf
├── index.html                          # Main single-page portfolio
├── style.css                           # Layout, themes (dark/light), animations
├── script.js                           # Theme toggle, nav, scroll reveal, Firebase & EmailJS
├── resume.html                         # HTML resume page
├── certificates.html                   # HTML certifications page
├── Kamal-Raj-Developer-Resume.pdf      # Downloadable PDF resume
├── myprofile*.png / profilewhite.jpg   # Profile imagery
└── README.md
```

---

## Run Locally

1. **Clone the repository**
   ```bash
   git clone https://github.com/kamalrajchandran11-svg/kamal-portfolio.git
   ```

2. **Navigate into the folder**
   ```bash
   cd kamal-portfolio
   ```

3. **Open in your browser**
   - Open `index.html` directly, or serve it with the **Live Server** extension in VS Code.

4. **Configure Contact Form (for forks)**
   - Update `firebaseConfig` and `emailjsConfig` in `script.js` with your own Firebase project and EmailJS credentials.

---

## Deployment

This repo includes `.github/workflows/static.yml` for **GitHub Pages**. Any push to `main` automatically deploys the static site. You can also trigger a manual deploy from the **Actions** tab.

---

## Contact

- **GitHub:** [kamalrajchandran11-svg](https://github.com/kamalrajchandran11-svg)
- **LinkedIn:** [linkedin.com/in/kamalraj11](https://linkedin.com/in/kamalraj11)
- **Email:** [kamalrajchandran11@gmail.com](mailto:kamalrajchandran11@gmail.com)
- **Location:** Madurai, India

---

If you find this portfolio helpful or inspiring, consider giving it a star!
