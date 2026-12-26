# OctoFit Tracker architecture

OctoFit Tracker is a three-tier application for a school fitness program. The starter code includes API contracts and intentionally incomplete implementation points so you can use GitHub Copilot agent mode in a test-driven loop.

![Three-tier OctoFit architecture](../.github/images/octofit-architecture.svg)

## Tier boundaries

- **Presentation tier**: React 19, Vite, React Router, Bootstrap, and a shared API client in `octofit-tracker/frontend/src`.
- **Logic tier**: Express and TypeScript routes/services in `octofit-tracker/backend/src` expose `/api/*` behavior on port `8000`.
- **Data tier**: Mongoose models and seed data in `octofit-tracker/backend/src/models` and `src/scripts/seed.ts` persist to MongoDB on port `27017`.

## Ports and environment rules

- MongoDB: `27017`
- Express API: `8000`
- Vite frontend: `5173`
- The browser calls relative `/api` paths. Vite proxies them to `http://localhost:8000`, so the unauthenticated API port stays private in Codespaces. `VITE_API_BASE_URL` can override the base URL.

## API contract

| Capability | Method and path | Expected behavior |
| --- | --- | --- |
| Activity tracking | `GET /api/activities`, `POST /api/activities` | List and create valid activity records. POST accepts `userId`, `teamId`, `type`, and `minutes`; `userId` and `teamId` must be well-formed IDs for an existing user and team; otherwise respond with a deliberate 4xx (never a 500 from a cast error). A created activity stores the submitted `user`, `team`, `type`, and `minutes` plus computed `points` and `occurredAt`. |
| Teams | `GET /api/teams`, `POST /api/teams` | List and create teams with members. Created and listed teams keep the submitted `name` and `mascot`. Reject a team without a name with `400`. |
| Leaderboard | `GET /api/leaderboard` | Return teams ordered by the sum of their activity points, highest first. Each entry has `teamName`, `totalPoints`, and a 1-based `rank`. |
| Workout suggestions | `GET /api/workouts/suggestions/:userEmail` | Recommend workouts from recent activity patterns for the matching seeded user's email address. The first suggestion's `focus` matches that user's goal or recent activity, with a `reason` explaining why. An email with no matching user returns a deliberate 4xx (for example, `404`). |

## Implementation decisions

Record your plan here before editing code.

- Presentation tier decision: Use React 19 components under `octofit-tracker/frontend/src`, React Router for capability routes, Bootstrap for layout, and the shared `src/api/client.ts` fetch  helper for `/api` requests. Keep loading, empty, success, and accessible error states in each capability page.
- Logic tier decision: Keep Express routes thin and place validation and domain behavior in `octofitService.ts`. Return deliberate 4xx responses for invalid IDs or missing resources and use the shared Express error handler for consistent JSON errors.
- Data tier decision: Define required Mongoose fields and object references in model schemas, default team members to an empty array, and use seed upserts that preserve unrelated application data while correcting demo membership.
- Activity tracking approach: Validate `userId`, `teamId`, activity type, and positive minutes before querying; verify both references exist, compute `points` from minutes, set `occurredAt` to the creation time, and return 201 with the created record.
- Team management approach: Require a non-empty team name and mascot, validate optional member IDs and their existence, update the team, and reconcile member team references with the created team.
- Leaderboard approach: Aggregate activity points by team in MongoDB, join team names, sort totals highest first, and assign 1-based ranks without exposing user or activity records.
- Workout suggestions approach: Find the seeded user by decoded email, inspect the user's most recent activity and fitness goal, match the inferred focus to a workout, and attach a reason; return 404 for an unknown email.

## Test plan

Record the commands you run and what each failure means.

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend`
- API command: `npm run test:api --prefix octofit-tracker/backend`
- Frontend command: `npm test --prefix octofit-tracker/frontend`
- Backend build command: `npm run build --prefix octofit-tracker/backend`
- Frontend build command: `npm run build --prefix octofit-tracker/frontend`
