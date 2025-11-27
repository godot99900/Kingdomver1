# KingdomWar IO - Real-Time Strategy Game

## Overview

KingdomWar IO is an online real-time strategy game focused on territorial control and alliance building. Players compete to expand their territory, build structures, and form strategic alliances across various maps based on real-world geography.

This is a commercial rebrand of the open-source OpenFront.io project, maintaining AGPL license compliance with attribution.

## Project Architecture

### Technology Stack
- **Frontend**: TypeScript, PixiJS (game rendering), Webpack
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

### Environment
- `GAME_ENV=dev` - Set automatically for development mode
- The game works without external services for basic development
- Some features (cosmetics, auth) require external API services

## Recent Changes

### KingdomWar Rebranding (2025-11-27)
- Rebranded from OpenFront.io to KingdomWar IO
- Updated logo with crown icon and gold/purple color scheme
- Updated meta tags, title, and descriptions
- Maintained AGPL attribution: "Powered by OpenFront" in footer
- Created memory-efficient static-server.js for development
- Configured dev:static workflow to avoid webpack memory issues

### Technical Changes
- Added static-server.js with express and http-proxy-middleware
- Webpack dev server disabled due to Replit memory limits
- Pre-built static files served directly
- API and WebSocket proxying handled by static-server.js

## Known Issues in Replit Environment

1. **Webpack Build Memory**: Full webpack builds exceed Replit memory limits. Using pre-built static files instead.

2. **External Services**: Some features depend on external services that aren't available in development:
   - Cosmetics API (port 8787) - user cosmetics/privileges
   - Authentication API - user login/profiles

## Branding Guidelines

### Colors
- Primary Gold: #f59e0b (amber-500)
- Crown Gold: #fbbf24 to #d97706 gradient
- Royal Purple: #8b5cf6 (violet-500)
- Background: Dark theme with map backdrop

### Attribution
AGPL v3 license requires attribution to OpenFront. All public-facing pages must include:
"KingdomWar IO | Powered by OpenFront"

## License

- Code: GNU Affero General Public License v3.0 with attribution requirements
- Assets: Creative Commons BY-SA 4.0

See LICENSE, LICENSE-ASSETS, and LICENSING.md for full details.
