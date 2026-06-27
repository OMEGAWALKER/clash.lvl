# 🥷 Clash Ninja 2.0

> **The ultimate Clash of Clans upgrade tracker, planner, and village manager.**

A stunning, modern web app to track every building, troop, hero, equipment, spell, and pet in Clash of Clans — from TH1 all the way to TH18.

---

## ✨ Features

- **🛡️ Visual Upgrade Tracker** — Track every building, troop, hero, spell, equipment, and pet with beautiful animated progress cards.
- **📅 Timeline Planner** — Gantt-chart style planner for your builders and lab. See exactly when you'll max out.
- **💰 Resource Calculator** — Calculate exactly how much Gold, Elixir, and Dark Elixir you need to reach your goals.
- **👥 Clan Hub** — Full clan overview with war tracking, CWL stats, and Clan Capital raid progress.
- **🦸 Heroes & Equipment** — Dedicated tracker for all heroes, their equipment, and pets with level visualization.
- **🔄 Auto-Sync** — Instantly fetch your player data via the official Clash of Clans API using your player tag.
- **🎨 Theme Presets** — Multiple theme options including Dark Wood, Parchment, Midnight, Forest, and Crimson.

---

## 🛠️ Tech Stack

| Layer       | Technology                                      |
| ----------- | ----------------------------------------------- |
| Framework   | [React 19](https://react.dev/)                  |
| Bundler     | [Vite 8](https://vite.dev/)                     |
| Routing     | [React Router v7](https://reactrouter.com/)     |
| Icons       | [Lucide React](https://lucide.dev/)             |
| Fonts       | Lilita One, Outfit, Space Grotesk (Google Fonts)|
| Styling     | Vanilla CSS with custom design system           |
| Linting     | ESLint 10                                       |

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v18 or higher
- npm (comes with Node.js)

### Installation

```bash
# Clone the repository
git clone https://github.com/your-username/clash-ninja-2.git
cd clash-ninja-2

# Install dependencies
npm install

# Start the development server
npm run dev
```

The app will be available at `http://localhost:5173`.

### Available Scripts

| Command           | Description                          |
| ----------------- | ------------------------------------ |
| `npm run dev`     | Start the dev server with HMR        |
| `npm run build`   | Build for production                 |
| `npm run preview` | Preview the production build locally |
| `npm run lint`    | Run ESLint on the project            |

---

## 📁 Project Structure

```
clash-ninja-2/
├── public/                  # Static assets
├── src/
│   ├── assets/              # Images and media
│   ├── components/          # Reusable UI components
│   │   ├── AddVillageModal.jsx
│   │   ├── Sidebar.jsx
│   │   ├── ToastContainer.jsx
│   │   └── Topbar.jsx
│   ├── context/
│   │   └── AppContext.jsx   # Global app state management
│   ├── data/
│   │   └── gameData.js      # Complete CoC game data (TH1–TH18)
│   ├── pages/
│   │   ├── Calculator.jsx   # Resource calculator
│   │   ├── Clan.jsx         # Clan hub & war tracking
│   │   ├── Dashboard.jsx    # Main dashboard overview
│   │   ├── Heroes.jsx       # Heroes & equipment tracker
│   │   ├── Landing.jsx      # Landing / marketing page
│   │   ├── Planner.jsx      # Upgrade timeline planner
│   │   ├── Settings.jsx     # App settings & themes
│   │   └── Tracker.jsx      # Upgrade tracker
│   ├── App.jsx              # Root app component with routing
│   ├── App.css              # App-level styles
│   ├── index.css            # Global design system & CSS tokens
│   └── main.jsx             # Entry point
├── index.html               # HTML shell
├── vite.config.js           # Vite configuration
├── eslint.config.js         # ESLint configuration
└── package.json
```

---

## 🎮 Game Data Coverage

The app includes comprehensive data for:

| Category            | Details                                                |
| ------------------- | ------------------------------------------------------ |
| **Town Halls**      | TH1 through TH18                                       |
| **Builder Halls**   | BH1 through BH10                                       |
| **Heroes**          | Barbarian King, Archer Queen, Grand Warden, Royal Champion, Minion Prince |
| **Builder Heroes**  | Battle Machine, Battle Copter                          |
| **Hero Equipment**  | 24 pieces across all heroes (common & epic)            |
| **Pets**            | 10 pets (L.A.S.S.I through Angry Jelly)               |
| **Home Troops**     | 30+ troops (elixir, dark elixir, siege machines)       |
| **Spells**          | 15+ spells (elixir & dark)                             |
| **Buildings**       | 30+ buildings (defense, resource, army, other)         |
| **Builder Base**    | 12 builder base troops                                 |
| **Clan Capital**    | 9 districts                                            |

---

## 📄 License

This project is private. All rights reserved.

---

<p align="center">
  Built with ⚔️ by a Clash of Clans enthusiast
</p>
