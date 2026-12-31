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

- Presentation tier decision: Use React routes and components with the shared API client. Render loading, empty, success, and accessible error states for every capability.
- Logic tier decision: Keep Express route handling and business behavior in `backend/src/routes` and `backend/src/services`. Validate IDs and input before database writes and return deliberate 4xx responses for invalid requests.
- Data tier decision: Define required Mongoose fields and relationships in `backend/src/models`, then seed stable demo fixtures with upserts without clearing existing application data.
- Activity tracking approach: Require existing user and team references, valid minutes, and an activity type. Store the submitted references and values, compute positive points, and add the creation timestamp.
- Team management approach: Require a team name and mascot, default members to an empty array, accept valid member ObjectIds, and expose member IDs in API responses.
- Leaderboard approach: Aggregate activity points by team, sort totals highest first, and assign 1-based ranks.
- Workout suggestions approach: Find the matching user, compare their fitness goal or recent activity with workout focus values, and include a reason that explains the match.

## Test plan

Record the commands you run and what each failure means.

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend`
- API command: `npm run test:api --prefix octofit-tracker/backend`
- Frontend command: `npm test --prefix octofit-tracker/frontend`
- Backend build command: `npm run build --prefix octofit-tracker/backend`
- Frontend build command: `npm run build --prefix octofit-tracker/frontend`

Expected failures and meanings:
- Data tier: Model validation failures identify missing required Mongoose fields or members defaults; seed failures identify missing stable, linked, or idempotent demo data.
- API tier: `501` responses indicate incomplete service implementations. Empty leaderboard or incorrect workout data indicate missing aggregation or recommendation logic.
- Frontend tier: Missing rendered data indicates incomplete API-backed components. Missing loading, empty, or `role="alert"` states indicate incomplete accessible presentation behavior.
- Build tiers: Passing builds confirm TypeScript and bundling remain valid; they do not prove contract behavior.
