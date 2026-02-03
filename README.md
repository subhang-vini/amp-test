# React TypeScript Application

A modern React application built with TypeScript and Vite, using pnpm as the package manager.

## Prerequisites

- **Node.js**: >= 20.0.0 (latest LTS recommended)
- **pnpm**: >= 9.0.0

## Installation

### Install Node.js
If you don't have Node.js installed, download it from [nodejs.org](https://nodejs.org/)

### Install pnpm
```bash
npm install -g pnpm
```

Or using PowerShell (Windows):
```powershell
iwr https://get.pnpm.io/install.ps1 -useb | iex
```

## Getting Started

1. **Install dependencies:**
   ```bash
   pnpm install
   ```

2. **Start the development server:**
   ```bash
   pnpm dev
   ```

3. **Build for production:**
   ```bash
   pnpm build
   ```

4. **Preview production build:**
   ```bash
   pnpm preview
   ```

## Tech Stack

- **React**: ^19.2.4 (latest)
- **TypeScript**: ^5.7.3
- **Vite**: ^6.0.7
- **pnpm**: ^9.15.0

## Project Structure

```
├── src/
│   ├── App.tsx          # Main App component
│   ├── App.css          # App styles
│   ├── main.tsx         # Application entry point
│   └── index.css        # Global styles
├── index.html           # HTML template
├── vite.config.ts       # Vite configuration
├── tsconfig.json        # TypeScript configuration
└── package.json         # Dependencies and scripts
```

## Available Scripts

- `pnpm dev` - Start development server
- `pnpm build` - Build for production
- `pnpm preview` - Preview production build
- `pnpm lint` - Run ESLint

## Learn More

- [React Documentation](https://react.dev)
- [TypeScript Documentation](https://www.typescriptlang.org/)
- [Vite Documentation](https://vite.dev)
- [pnpm Documentation](https://pnpm.io)
