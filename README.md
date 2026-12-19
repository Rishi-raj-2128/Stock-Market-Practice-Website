# Stock Market Practice Website

A web application for exploring stock-market data and practising investment analysis in a simulated environment. The repository contains a React + TypeScript client and an Express server for authentication and historical market-data endpoints.

> Educational project only. It is not a brokerage or investment service. Market data may be delayed or unavailable, and nothing here is financial advice.

## Current capabilities
- React and TypeScript single-page application built with Vite.
- Signup and login endpoints using bcrypt password hashing.
- HTTP-only cookie-based JWT session handling, session lookup, and logout.
- Historical OHLCV market data from Yahoo Finance's chart endpoint.
- Ticker normalization with Indian NSE/BSE symbol convenience.
- Client pages for analysis, portfolio, watchlist, authentication, and about/not-found views.

## Tech stack
- Frontend: React 18, TypeScript, React Router, Vite
- Backend: Node.js and Express
- Authentication: bcryptjs, JSON Web Tokens, cookie-parser
- Market data: Yahoo Finance chart endpoint

## Structure
- client/src/pages — analysis, portfolio, watchlist, and authentication pages
- client/src — application, auth provider, analysis, and portfolio modules
- server.js — Express API and Vite middleware integration
- data/ — local user data created at runtime
- package.json, tsconfig.json, vite.config.ts — project configuration

## Run locally
Requirements: Node.js and npm.

1. Clone this repository.
2. Run npm install.
3. Run npm run dev.
4. Open http://localhost:5173.

To create a production build, run npm run build.

If port 5173 is already in use, set PORT to a free port before running npm run dev. In PowerShell: $env:PORT=5180

## Security and deployment notes
Set a strong, unique JWT_SECRET in the environment for deployment. The server currently has a development fallback secret; do not use it in production. User records are stored in a local JSON file under data/, not a production database. Configure explicit CORS origins, persistent storage, backups, monitoring, and a security review before deployment.

## Limitations
Yahoo Finance is an external data source and may rate-limit requests or return no data for unsupported symbols. This project does not execute trades or connect to a broker.

## Learning goals
Full-stack development, REST APIs, React + TypeScript, authentication, server/client integration, and external financial-data consumption.