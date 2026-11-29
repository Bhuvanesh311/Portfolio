# Bhuvaneshwaran D | Developer Portfolio

A responsive personal portfolio website for **Bhuvaneshwaran D**, a Python backend and AI developer based in Chennai, India. It showcases my projects, skills, education and contact details in a clean yellow and navy design.

> Live site: _add your link here once it is deployed_

## Features

- **Six pages:** Home, About, Skills, Projects, Education and Contact, with smooth page transitions.
- **Project detail pages:** Tap any project card to open its full page with an overview, key features, how it works, tech stack, and agentic AI workflow.
- **Upcoming Projects:** A dedicated section on the Projects page for upcoming work (e.g. `elva.ai`, `flowmind.ai`).
- **Education:** Degrees with grades and CGPA.
- **Contact page:** Contact cards for email, phone and location, plus a message form that opens the visitor's email client.
- **Responsive:** Fluidly scales and adapts from 320px mobile screens to 2560px ultra-wide monitors, including landscape phones.
- **Accessible:** Keyboard navigable, ARIA-compliant attributes, high contrast colors ($\ge 4.5:1$), and reduced-motion preferences.
- **Easy to edit:** All text, projects, skills and links live in `src/data.js`.

## Projects shown on the site

| Project | What it is |
| --- | --- |
| **ContextAPI** | AI-powered API reverse engineering platform using RAG and a three-agent workflow (FastAPI, ChromaDB, PostgreSQL) |
| **elva.ai** _(upcoming)_ | Real-time AI voice assistant |
| **flowmind.ai** _(upcoming)_ | Agentic AI workflow automation platform |

## Tech stack

- **React 18** for the UI
- **Vite** for development and builds
- **Tailwind CSS 3** with PostCSS for styling
- **Framer Motion** for animations
- **React Icons** for icons

## Getting started

Requirements: [Node.js](https://nodejs.org/) 18 or newer.

```bash
# 1. Clone the repository
git clone https://github.com/Bhuvanesh311/Portfolio.git
cd Portfolio

# 2. Install dependencies
npm install

# 3. Start the development server
npm run dev
```

Then open the local address shown in the terminal (usually `http://localhost:5173`).

### Build commands

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts the development server |
| `npm run build` | Creates the production build in `dist/` |
| `npm run preview` | Previews the production build locally |

## Project structure

```
├── public/
│   ├── photo.webp / photo.png       # Home page portrait
│   ├── devel.webp / devel.png       # About page illustration
│   └── Bhuvaneshwaran_Python.pdf   # Resume PDF
├── src/
│   ├── App.jsx                      # Pages, layout, navigation and routing
│   ├── data.js                      # ALL site content (edit this file)
│   ├── skillIcons.jsx               # Icons for the Skills page
│   ├── index.css                    # Global styles and responsive animations
│   └── main.jsx                     # App entry point
├── tailwind.config.js
├── postcss.config.js
└── vite.config.js
```
