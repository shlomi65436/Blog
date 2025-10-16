// ...existing code...
{
# Blog (React + TypeScript + Vite)

A simple blog frontend built with React, TypeScript, Vite, Redux Toolkit and TailwindCSS.

Quick links:
- Project entry: [src/main.tsx](src/main.tsx)
- Build & scripts: [package.json](package.json)
- Docker build: [Dockerfile](Dockerfile)

Prerequisites
- Node.js 18+
- npm
- (Optional) GitHub CLI `gh` if you want to create repos from the terminal

Local setup
1. Install dependencies
   ```sh
   npm ci
   ```

2. Start dev server
   ```sh
   npm run dev
   ```

3. Build for production
   ```sh
   npm run build
   ```

Notes
- Google OAuth client id is set in [src/main.tsx](src/main.tsx). Update if needed.
- API base URL is configured in [src/api/api.ts](src/api/api.ts).