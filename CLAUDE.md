# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a React + TypeScript + Vite starter template using React 19.2.0. The project uses **rolldown-vite** (a Rolldown-powered Vite variant) instead of standard Vite, which is specified in package.json as an override.

## Development Commands

- `npm run dev` - Start development server with HMR
- `npm run build` - Type-check with TypeScript and build for production
- `npm run lint` - Run ESLint on the codebase
- `npm run preview` - Preview production build locally

## Tech Stack

- **React 19.2.0** with React DOM
- **TypeScript 5.9.3**
- **Vite** (rolldown-vite@7.2.2) - Build tool using Rolldown instead of Rollup
- **SWC** - Used via @vitejs/plugin-react-swc for Fast Refresh
- **ESLint** with TypeScript support, React Hooks rules, and React Refresh rules

## Project Structure

Simple single-component application:
- [src/main.tsx](src/main.tsx) - Entry point, renders App component in StrictMode
- [src/App.tsx](src/App.tsx) - Main application component
- [src/assets/](src/assets/) - Static assets (images, etc.)
- [public/](public/) - Public static files served at root

## Key Configuration Files

- [vite.config.ts](vite.config.ts) - Minimal Vite config with React SWC plugin
- [eslint.config.js](eslint.config.js) - ESLint v9 flat config with TypeScript and React rules
- [tsconfig.json](tsconfig.json) - Base TypeScript configuration
- [tsconfig.app.json](tsconfig.app.json) - App-specific TypeScript config
- [tsconfig.node.json](tsconfig.node.json) - Node/build-specific TypeScript config

## Important Notes

- **Rolldown-Vite**: This project uses `rolldown-vite` instead of standard Vite. Rolldown is a Rust-based bundler that's compatible with Vite's plugin ecosystem but may have some behavioral differences from standard Vite.
- **React Compiler**: Not currently compatible with SWC plugin (tracked in vitejs/vite-plugin-react#428)
- **ESLint**: Uses flat config format (ESLint v9+) with recommended rules for JavaScript, TypeScript, React Hooks, and React Refresh
