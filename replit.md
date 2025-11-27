# KingdomWar IO - Real-Time Strategy Game

## Overview

KingdomWar IO is an online real-time strategy game focused on territorial control and alliance building. Players compete to expand their territory, build structures, and form strategic alliances across various maps based on real-world geography.

## Project Architecture

### Technology Stack
- **Frontend**: TypeScript, PixiJS (game rendering), Lit Components, Tailwind CSS, Webpack
- **Backend**: Node.js, TypeScript, Express, WebSockets
- **Architecture**: Master-worker cluster setup for game servers

### Project Structure
- `/src/client` - Frontend game client code
- `/src/server` - Backend game server code (Master + Workers)
- `/src/core` - Shared game logic between client and server
- `/resources` - Static assets (images, maps, sounds, etc.)
- `/static` - Pre-built static files for production serving
- `/tests` - Test files

### Server Architecture
The backend uses a cluster-based architecture:
- **Master Server** (port 3000): Handles HTTP/REST API, lobby management, and coordinates workers
- **Worker Servers** (ports 3001, 3002 in dev): Handle individual game instances via WebSockets
- In development mode: 2 workers
- In production mode: 20 workers

### Frontend Development
- Uses static-server.js for memory-efficient development (no webpack watch)
- Development port: 5000 (configured for Replit)
- Production: Static build served by Express

## Running the Project

### Development Mode
The project is configured to run automatically via the workflow. It starts:
1. Static server (port 5000) - serves pre-built frontend with API proxying
2. Master server (port 3000) - REST API and lobby management
3. Worker servers (ports 3001-3002) - game instances

The `npm run dev:static` command runs all servers concurrently.

### Build Commands
- `npm run build-dev` - Development build (may exceed memory on Replit)
- `npm run dev:static` - Run development servers

### Environment
- `GAME_ENV=dev` - Set automatically for development mode
- The game works without external services for basic development
- Some features (cosmetics, auth) require external API services

## Recent Changes (2025-11-27)

### UI Modernization
- Modern color scheme with amber/gold (#f59e0b) and purple (#8b5cf6) accents
- Updated footer with cleaner design and AGPL license notice
- Enhanced background with modern gradient overlays
- Smooth CSS transitions and animations

### Branding Updates
- Updated to "KingdomWar IO" branding throughout the UI
- Browser tab title shows "KingdomWar IO" (updated in all 35+ language files)
- Version display shows "KingdomWar IO - Build with passion"
- Removed experimental build notices

### Configuration Changes
- Extended game creation rate to 30 seconds in development mode (was 4 seconds)
- Location: `src/core/configuration/DevConfig.ts` line 21

### Footer Links Configuration
- Footer links are now configurable via `resources/config/links.json`
- Edit this file to set your own Privacy Policy, Terms of Service, Support, and Contact URLs
- Changes take effect on page reload (no rebuild required)

### Cosmetics Updates
- All skins/patterns are now free (no role_group restrictions)
- Cosmetics load locally in development mode from `static/cosmetics/cosmetics.json`
- Pattern names normalized to match schema requirements

## Known Issues in Replit Environment

1. **Webpack Build Memory**: Full webpack builds may exceed Replit memory limits. Using pre-built static files when possible.

2. **External Services**: Some features depend on external services that aren't available in development:
   - Authentication API - user login/profiles (cosmetics now load locally)

## Branding Guidelines

### Colors
- Primary Gold: #f59e0b (amber-500)
- Crown Gold: #fbbf24 to #d97706 gradient
- Royal Purple: #8b5cf6 (violet-500)
- Background: Dark theme (#0f172a) with map backdrop

## License

- Code: GNU Affero General Public License v3.0
- Assets: Creative Commons BY-SA 4.0

See LICENSE, LICENSE-ASSETS, and LICENSING.md for full details.
