# GameSense — AI-Powered Game Screenshot Analyzer

GameSense is a React + TypeScript web application that lets players upload game screenshots for AI-powered analysis. It extracts in-game stats, identifies game context, and tracks historical results — all through a clean, modern UI.

## Features

- **Screenshot Analysis** — Upload screenshots for AI extraction of in-game stats and metadata
- **Multi-Game Support** — Select from a list of supported games and servers before analyzing
- **Analysis History** — Browse, filter, and manage past analysis records with full CRUD support
- **Activity Heatmap** — Visualize upload/analysis activity over time
- **Player Profiles** — View and manage player data
- **Admin Panel** — Manage users, view dashboards, and access analytics (role-protected)
- **Authentication** — JWT-based login/register flow with persistent sessions

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | React 19 + TypeScript |
| Build Tool | Vite 7 |
| Routing | React Router DOM v7 |
| Styling | Tailwind CSS + Framer Motion |
| HTTP Client | Axios |
| Charts | Recharts |
| 3D / FX | React Three Fiber, GSAP, tsParticles |
| Form Handling | React Hook Form |

## Getting Started

### Prerequisites

- Node.js 18+
- npm or yarn

### Install Dependencies

```bash
npm install
```

### Environment Variables

Create a `.env` file in the project root:

```env
VITE_API_BASE_URL=https://your-backend-url/api
# Optional: restrict which game IDs are visible (comma-separated)
VITE_ALLOWED_GAME_IDS=1,2,3
```

If `VITE_API_BASE_URL` is not set, the app proxies requests to `/api` by default.

### Development Server

```bash
npm run dev
```

### Production Build

```bash
npm run build
npm run preview
```

### Linting

```bash
npm run lint
```

## Project Structure

```
src/
├── components/       # Shared UI components (Navbar, Hero, Features, etc.)
├── pages/
│   ├── Authen/       # Login & Register
│   ├── History/      # Analysis history with CRUD operations
│   ├── admin/        # Admin dashboard, user management
│   ├── Analyze.tsx   # Screenshot upload & analysis flow
│   ├── GameSelection.tsx
│   ├── ServerSelection.tsx
│   ├── Players.tsx
│   ├── ActivityHeatmap.tsx
│   └── Profile.tsx
├── lib/
│   ├── api.ts        # Axios HTTP client with JWT auth
│   ├── ai.ts         # AI analysis response normalizers
│   ├── games.ts      # Game list fetching & filtering
│   └── analysisMeta.ts
└── hooks/            # Custom React hooks
```

## Deployment

The project includes a `vercel.json` for zero-config deployment on Vercel. All routes are rewritten to `index.html` to support client-side routing.

```bash
vercel --prod
```

## License

This project is private and intended for academic/course use (PRM393).
