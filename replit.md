# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.

## Artifacts

### Traffic Manager (`artifacts/traffic-manager`)

- **Type**: react-vite
- **Preview Path**: `/`
- **Description**: Smart Traffic Management System for Indian cities
- **Features**:
  - Local auth (login/signup stored in localStorage)
  - City search using TomTom geocoding API
  - Live traffic data via TomTom flow API
  - Real-time weather via Open-Meteo (free, no API key needed)
  - Air Quality Index (AQI) via Open-Meteo Air Quality API
  - Interactive map using Leaflet.js + TomTom tile layers
  - Traffic analytics charts (Recharts)
  - Smart route planning (fastest + shortest via TomTom Routing API)
  - Live IST clock on dashboard
  - Dark/Light mode toggle
  - Credits: Dhanwante National College — Jai, Kaustubh & Naman
- **Key Files**:
  - `src/lib/auth.ts` — local auth with localStorage
  - `src/lib/tomtom.ts` — TomTom API integration
  - `src/lib/weather.ts` — Weather + AQI via Open-Meteo
  - `src/contexts/AuthContext.tsx` — auth state
  - `src/contexts/ThemeContext.tsx` — dark/light mode
  - `src/pages/AuthPage.tsx` — login/signup page
  - `src/pages/Dashboard.tsx` — main dashboard
  - `src/components/TrafficMap.tsx` — Leaflet map with TomTom tiles
  - `src/components/WeatherCard.tsx` — weather + AQI cards
  - `src/components/TrafficStats.tsx` — live traffic metrics
  - `src/components/AnalyticsChart.tsx` — Recharts traffic charts
  - `src/components/RouteSearch.tsx` — route planning UI
  - `src/components/CitySearch.tsx` — city search with quick-pick
  - `src/components/LiveClock.tsx` — live IST clock
- **TomTom API Key**: `axAZOzU35trDeFLRFONpAK13jFYOwqeq`
