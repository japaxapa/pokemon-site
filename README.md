# pokemon-site

> **Project status: scaffold / starter template.**  
> This repository currently contains the default Vite + React + TypeScript starter application. It is not yet a Pokémon website, and no Pokémon-specific features or integrations have been implemented.

## Overview

This repository is the starting point for a future Pokémon-themed web application. At its current stage, it provides a minimal frontend development environment with React, TypeScript, Vite, and ESLint.

The application currently renders the standard Vite/React starter screen, including the example counter and links to the React and Vite websites.

## Technology stack

- **React 18** — UI library
- **TypeScript 5** — static typing
- **Vite 6** — development server and build tooling
- **@vitejs/plugin-react-swc** — React Fast Refresh powered by SWC
- **ESLint 9** — code linting
- **react-hooks / react-refresh ESLint plugins** — React-specific lint rules

## Getting started

### Prerequisites

- Node.js
- npm

### Install dependencies

```bash
npm install
```

### Start the development server

```bash
npm run dev
```

Vite will print the local development URL in the terminal.

## Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Starts the Vite development server. |
| `npm run build` | Runs TypeScript project builds and creates the production bundle. |
| `npm run lint` | Runs ESLint against the project. |
| `npm run preview` | Serves the production build locally for preview. |

## Current project structure

The repository follows the standard Vite React + TypeScript starter structure. The main application files include:

- `index.html` — HTML entry document.
- `src/main.tsx` — React application entry point; mounts the app using `createRoot` and `StrictMode`.
- `src/App.tsx` — starter application component with the example counter.
- `src/App.css` and `src/index.css` — application and global starter styles.
- `vite.config.ts` — Vite configuration with the React SWC plugin.
- `package.json` — dependencies and npm scripts.

## Implementation status

| Area | Status |
| --- | --- |
| React application bootstrap | Implemented |
| TypeScript configuration | Present |
| Vite development/build setup | Present |
| ESLint configuration | Present |
| Pokémon-related UI or features | Not implemented |
| Pokémon API integration | Not implemented |
| Routing | Not implemented |
| Backend or database | Not implemented |
| Automated tests | No test setup identified |

## Notes

This README documents the repository as it exists today. It intentionally does not describe planned Pokémon features as implemented functionality. Update this document as the project develops and new features are added.
