# phonehome

A React 19 + Vite app with a Gemini-powered assistant (chat, image/video generation, image editing, Google and Maps search tools). Originally scaffolded in Google AI Studio.

## Setup
1. `npm install`
2. `cp .env.example .env.local` and set `GEMINI_API_KEY`
3. `npm run dev`

## Scripts
- `npm run dev` start dev server
- `npm run typecheck` TypeScript check
- `npm run build` typecheck + production build
- `npm run preview` preview the build

## Security note
`vite.config.ts` injects `GEMINI_API_KEY` into the client bundle, so any built/deployed copy exposes the key. Use a restricted key or proxy calls through a backend before deploying publicly.

## License
MIT
