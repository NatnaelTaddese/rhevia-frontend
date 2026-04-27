# Rhevia Web

Rhevia Web is the Next.js frontend for Rhevia, a movie and TV discovery app. It includes the explore homepage, movie and show browsing, detail pages, streaming provider sections, and Better Auth-powered login/signup flows.

## Stack

- Next.js 16 App Router with React 19
- TypeScript 5 in strict mode
- Tailwind CSS v4 with shadcn/ui components
- Hugeicons for iconography
- Better Auth client for authentication
- Elysia Eden client for backend API types
- TMDB API for movie, show, image, trailer, cast, and provider data
- Bun for package management and scripts

## Prerequisites

- Bun installed locally
- The Rhevia backend running and reachable from the browser
- A TMDB API read access token

The frontend fetches backend route types from `${NEXT_PUBLIC_BACKEND_URL}/server.d.ts` and writes them to `types/server.d.ts`.

## Environment

Create a local `.env` file. Environment files are ignored by git.

```bash
NEXT_PUBLIC_BACKEND_URL=http://localhost:3000
NEXT_PUBLIC_FRONTEND_URL=http://localhost:3001
NEXT_PUBLIC_TMDB_API_READ_ACCESS_TOKEN=your_tmdb_read_access_token
NEXT_PUBLIC_TMDB_API_KEY=your_tmdb_api_key
```

`NEXT_PUBLIC_TMDB_API_READ_ACCESS_TOKEN` is used by the TMDB client. `NEXT_PUBLIC_TMDB_API_KEY` is kept in the development environment for compatibility with existing tooling.

## Getting Started

Install dependencies:

```bash
bun install
```

Fetch backend types:

```bash
bun run types:fetch
```

Start the development server:

```bash
bun run dev --port 3001
```

Open [http://localhost:3001](http://localhost:3001). Port 3001 matches the default `NEXT_PUBLIC_FRONTEND_URL` above and leaves port 3000 available for the backend.

## Scripts

```bash
bun run dev              # Fetch backend types, then start Next.js dev server
bun run build            # Create a production build
bun run start            # Fetch backend types, then start the production server
bun run lint             # Run ESLint
bun run types:fetch      # Fetch backend types into types/server.d.ts

bun run dev:docker       # Start the Docker development container
bun run dev:docker:down  # Stop the Docker development container
bun run dev:docker:clean # Stop Docker dev and remove volumes/local images
```

No test framework is currently configured.

## Docker Development

The Docker dev container runs the frontend on port 3001 and uses host networking so it can reach a backend running at `http://localhost:3000`.

```bash
bun run dev:docker
```

Stop it with:

```bash
bun run dev:docker:down
```

## Project Structure

```text
app/
  (auth)/                 Login and signup routes
  (explore)/              Homepage, movies, shows, and detail routes
  globals.css             Tailwind CSS v4 theme and global styles
components/
  auth/                   Auth form components
  explore/                Homepage, search, carousel, cards, and catalog UI
  movies/                 Movie detail page sections
  shows/                  Show detail page sections
  ui/                     shadcn/ui components
lib/
  auth-client.ts          Better Auth browser client
  eden.ts                 Elysia Eden API client
  explore-data.ts         Homepage data loaders
  movie-data.ts           Movie page data loaders
  search-data.ts          Search data formatting
  show-actions.ts         Show server actions
  show-data.ts            Show page data loaders
  streaming-catalog.ts    Streaming catalog helpers
  tmdb.ts                 TMDB API client and types
scripts/
  fetch-types.ts          Backend type generation script
types/
  index.ts                Shared app type exports
  server.d.ts             Generated backend API types
```

## API And Auth Notes

Use the Eden client for backend calls:

```ts
import { api } from "@/lib/eden";

const response = await api.endpoint.get();
```

Use the Better Auth client exports for authentication:

```ts
import { signIn, signOut, signUp, useSession } from "@/lib/auth-client";
```
