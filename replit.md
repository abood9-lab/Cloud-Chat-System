# Pixlr

Instagram-style social app (posts, stories, reels, messages, notifications, explore, vault, close friends) ported from an existing "Cloud Chat" codebase.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080, mounted at `/api`)
- `pnpm --filter @workspace/instagram-clone run dev` — run the frontend (Vite)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- Required secrets: `MONGODB_URI`, `JWT_SECRET`, `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`, `GROQ_API_KEY`

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- API: Express 5 + Socket.IO (real-time presence, typing, read receipts) mounted under `/api`, path `/api/socket.io` for websockets
- DB: MongoDB + Mongoose (not this template's default Postgres/Drizzle)
- Auth: JWT access tokens + refresh tokens (bcrypt password hashing)
- Media: Cloudinary (uploads for posts/stories/avatars)
- AI: Groq (used by `routes/ai.ts`)
- API codegen: Orval (from OpenAPI spec) — frontend imports generated hooks/types from `@workspace/api-client-react` and `@workspace/api-zod`
- Build: esbuild (ESM bundle)

## Where things live

- `artifacts/api-server/src/routes/` — one file per domain (auth, posts, stories, messages, notifications, users, explore, reels, vault, close-friends, ai, health)
- `artifacts/api-server/src/lib/` — auth (JWT/bcrypt), cloudinary, logger, security (rate limiting)
- `lib/db/src/models/` — Mongoose schemas (User, Post, Story, Message, Notification, RefreshToken, Vault)
- `lib/api-spec/openapi.yaml` — source of truth for the API contract; regenerate clients after editing
- `artifacts/instagram-clone/src/` — frontend pages/components (React + Vite)

## Architecture decisions

- This app was migrated from an existing MongoDB/Mongoose codebase, so it does not use this workspace's default Postgres + Drizzle stack — `lib/db` is Mongoose-only.
- Socket.IO path `/api/socket.io` stays under the `/api` prefix already covered by the artifact's proxy path, so no separate path entry was needed in `artifact.toml`.

## Product

Instagram-style social app: user auth, posts with likes/comments, stories with highlights, reels, direct messages with real-time presence/typing/read-receipts, notifications, explore/discovery, a PIN-locked vault for private content, and close-friends lists.

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- `bcrypt` needs its native build script approved (`pnpm.onlyBuiltDependencies` in root `package.json`) or install will skip building it and auth will fail at runtime.
- Any package added under `lib/*` with Node built-ins needs `"types": ["node"]` in its `tsconfig.json` — the base config sets `"types": []` explicitly.

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
