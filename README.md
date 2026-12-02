# Stockroom dashboard

A small React + Vite demo with inventory cards, a chart with two sample periods, reorder alerts, and search and category filters. All data is fictional and lives in `src/main.jsx`. No backend, database, secrets or accounts.

## Run on your Mac

Install Node.js 20 or newer, open Terminal in this directory, then run `npm install` and `npm run dev`. Open the URL printed by Vite.

`npm run build` creates the static production site in `dist/`.

## Deploy to Vercel

1. Create a new GitHub repository and push this project's files (not `node_modules` or `dist`).
2. In Vercel, choose Add New Project and import the repository.
3. Select Vite as the framework preset. Build command: `npm run build`. Output directory: `dist`. No environment variables needed.
4. Deploy. Future pushes to the production branch automatically deploy changes.

The app is suitable for a personal test project using sample data. It is not a production inventory system.
