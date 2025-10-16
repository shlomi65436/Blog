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

How to push this project to a new GitHub repo
1. From the project root (Blog/), ensure no stray Git metadata from parent directories:
   ```sh
   # run inside Blog/
   rm -rf .git
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   # replace USERNAME and NEW_REPO with your values:
   git remote add origin https://github.com/USERNAME/NEW_REPO.git
   git push -u origin main
   ```

2. Or create & push in one step with GitHub CLI:
   ```sh
   # install/authorize gh first
   gh repo create NEW_REPO --public --source=. --remote=origin --push
   ```

Docker (quick)
- Development image builds and outputs static site to dist, served by Caddy in the final stage (see [Dockerfile](Dockerfile)).

Troubleshooting
- If "Desktop/BlogProject" or parent path appears in remote history: remove .git and re-init as shown above.
- If push fails due to auth, ensure your Git credentials/SSH keys or GitHub token are set up.

}
 // ...existing code...