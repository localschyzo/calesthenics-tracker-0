# Kinetix — Calisthenics Skill & Progress Tracker

A minimalist, offline-first Progressive Web App (PWA) for learning, organizing, tracking, and achieving bodyweight calisthenics skills.

## Features

- **Dashboard**: Real-time overview of skills in training, active/completed/overdue goals, upcoming deadlines, overall progress ring, today's focus cards, and recent sessions. Zero fake statistics on a fresh install.
- **Calisthenics Skill Library (37 built-in + custom skills)**:
  - **Static Strength (16)**: Plank, L-Sit, V-Sit, Tuck/Adv. Tuck/Straddle/Full Front Lever, Tuck/Adv. Tuck/Full Back Lever, Human Flag, Planche Lean, Tuck/Adv. Tuck/Straddle/Full Planche.
  - **Push (8)**: Standard/Diamond/Archer/Pseudo Planche/Pike Push-Up, Wall & Freestanding Handstand, Handstand Push-Up.
  - **Pull (6)**: Dead Hang, Pull-Up, Chin-Up, Archer Pull-Up, Muscle-Up, Explosive Pull-Up.
  - **Balance & Control (4)**: Crow Pose, Frog Stand, Handstand Balance, Handstand Walking.
  - **Legs (3)**: Pistol Squat, Shrimp Squat, Nordic Curl.
  - **Custom Skills**: Create, edit, and delete custom skills with optional progression steps or manual percentage tracking.
- **Skill Goal & Deadline Management**: Local-timezone date picker, quick extend buttons (`+7d`, `+14d`, `+30d`), validation for invalid ranges/past dates/same-day deadlines, pause/resume/reopen/mark completed actions, and automatic statuses (`Upcoming`, `On Track`, `Due Soon`, `Overdue`, `Completed`, `Paused`). Goals are never auto-completed when deadlines arrive.
- **Progression Tracker**: Visual timeline per skill, custom progression levels, milestone recording, manual percentage fallback when no steps are defined, and history log.
- **Training Log**: Quick logging with date, skill, multiple exercises, sets, repetitions (dynamic) or hold duration in seconds (static), difficulty rating (1–5), notes, editing, deletion confirmation, and filtering.
- **Progress & Analytics (Recharts)**: Weekly training frequency, monthly training activity, skill progression history line chart, completed vs active goals donut chart, milestones, and completion history with skill & date-range filters.
- **Calendar View**: Month grid displaying skill deadlines, training sessions, and milestones with a selected-day agenda.
- **Settings & Local Persistence (IndexedDB)**: Dark mode default + light mode toggle, display name, date format preferences, optional in-app & Browser Notification API reminders, JSON Export/Import with strict validation and preview (Replace or Merge), and reset with confirmation.
- **Installable Offline PWA**: Manifest, PNG icons (`192x192`, `512x512`, maskable, Apple touch icon), and Service Worker caching the app shell.

## Getting Started

```bash
npm install
npm run dev
```

## Production Build

```bash
npm run build
npm run preview
```

## Storage & Privacy

All data is stored locally in the browser using **IndexedDB** (`kinetix-calisthenics-db`). No account, backend, subscription, or API key is required. Export a JSON backup from **Settings** to transfer or safeguard your data.
