<h1 align="center">lottery-ticket</h1>

<p align="center"><i>Simple React lottery game built with Vite.</i></p>

<p align="center">
	<img src="https://img.shields.io/badge/VERSION-0.0.0-E11D48?style=for-the-badge&logo=semanticrelease&logoColor=white&labelColor=7F1D1D" alt="Version 0.0.0" />
	<img src="https://img.shields.io/badge/LICENSE-MIT-84CC16?style=for-the-badge&logo=opensourceinitiative&logoColor=white&labelColor=14532D" alt="MIT License" />
	<img src="https://img.shields.io/badge/TYPE-GAME-8B5CF6?style=for-the-badge&labelColor=4C1D95" alt="Game app" />
</p>

<p align="center">
	<img src="https://img.shields.io/badge/REACT-19-06B6D4?style=for-the-badge&logo=react&logoColor=white&labelColor=155E75" alt="React 19" />
	<img src="https://img.shields.io/badge/VITE-6-14B8A6?style=for-the-badge&logo=vite&logoColor=white&labelColor=0F766E" alt="Vite 6" />
	<img src="https://img.shields.io/badge/JAVASCRIPT-ESM-F59E0B?style=for-the-badge&logo=javascript&logoColor=white&labelColor=B45309" alt="JavaScript ESM" />
	<img src="https://img.shields.io/badge/ESLINT-9-3B82F6?style=for-the-badge&logo=eslint&logoColor=white&labelColor=1E3A8A" alt="ESLint 9" />
</p>

<p align="center">
	<a href="#-project-intro"><img src="https://img.shields.io/badge/EXPLORE-PROJECT%20INTRO-6366F1?style=for-the-badge&logo=gitbook&logoColor=white&labelColor=4F46E5" alt="Project intro" /></a>
	<a href="#️-install-methods"><img src="https://img.shields.io/badge/SETUP-INSTALL%20GUIDE-14B8A6?style=for-the-badge&logo=readme&logoColor=white&labelColor=0F766E" alt="Install guide" /></a>
	<a href="#-available-scripts"><img src="https://img.shields.io/badge/RUN-SCRIPTS-A855F7?style=for-the-badge&logo=files&logoColor=white&labelColor=7E22CE" alt="Scripts" /></a>
</p>

## lottery-ticket — README

Small frontend lottery app where users generate random digit tickets and check if they meet a winning condition.

## Table of Contents

- [🚀 Project intro](#-project-intro)
- [📁 Project structure](#-project-structure)
- [⭐ Game flow](#-game-flow)
- [🔧 Features](#-features)
- [🧰 Tech stack](#-tech-stack)
- [⚙️ Install methods](#️-install-methods)
	- [📦 npm / Node](#-npm--node)
- [📜 Available scripts](#-available-scripts)
- [🚀 Deployment notes](#-deployment-notes)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)

## 🚀 Project intro

`lottery-ticket` is a lightweight React game with:

- Random ticket generation
- Customizable ticket length through props
- Configurable win condition via callback
- Instant UI update when buying a new ticket

## 📁 Project structure

```txt
lottery-ticket/
├── public/
├── src/
│   ├── App.jsx
│   ├── Lottery.jsx
│   ├── Ticket.jsx
│   ├── TicketNum.jsx
│   ├── Button.jsx
│   ├── helper.js
│   ├── *.css
│   └── main.jsx
├── index.html
├── package.json
├── vite.config.js
├── eslint.config.js
└── Procfile
```

## ⭐ Game flow

- `Lottery` creates a random ticket array (default length: 3)
- Clicking **Buy new ticket** generates a new ticket
- `winCondition` is passed from `App` and decides win/lose status
- Winning message appears immediately when condition is met

## 🔧 Features

| Feature | Status | Notes |
| --- | --- | --- |
| Random ticket generation | ✅ Current | Uses `Math.random()` and configurable ticket length |
| Re-buy interaction | ✅ Current | Regenerates ticket on button click |
| Dynamic render | ✅ Current | Ticket digits render through reusable `TicketNum` component |
| Custom win rule | ✅ Current | Win logic injected as function prop |
| Deploy-ready start script | ✅ Current | Includes `start` and `heroku-postbuild` scripts |

## 🧰 Tech stack

- **Framework:** React 19
- **Build tool:** Vite 6
- **Language:** JavaScript (ESM)
- **Linting:** ESLint 9
- **Deployment runtime:** `serve` static host (`npm start`)

## ⚙️ Install methods

### 📦 npm / Node

Prerequisites:

- Node.js 18+
- npm 9+

```bash
git clone <your-repo-url> lottery-ticket
cd lottery-ticket
npm install
```

Start development server:

```bash
npm run dev
```

Open `http://localhost:5173`.

## 📜 Available scripts

```bash
npm run dev        # start Vite dev server
npm run build      # create production build in dist/
npm run preview    # preview production build locally
npm run lint       # run ESLint
npm start          # serve dist/ (for deployment)
```

## 🚀 Deployment notes

- `Procfile` is configured with `web: npm start`
- `heroku-postbuild` runs `npm run build` during deployment
- Ensure build output exists (`dist/`) before running `npm start` locally

## 🤝 Contributing

- Fork the repository and create a feature branch
- Keep pull requests focused and include testing steps
- Run `npm run lint` before opening a PR

## 📄 License

This project is licensed under the MIT License. See the `LICENSE` file for details.
