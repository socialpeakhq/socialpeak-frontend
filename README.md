# socialpeak-frontend

Web client for SocialPeak, a social media management app for Facebook Pages and their linked Instagram accounts. It talks to the REST API in [socialpeak-backend](https://github.com/socialpeakhq/socialpeak-backend), which handles authentication, the Meta connection, publishing, scheduling and insights.

## Features

- **Accounts:** sign up, log in with an optional "remember me", and log out.
- **Workspaces:** the app loads the user's workspaces and connects a workspace to Meta through an OAuth popup.
- **Dashboard:** Page insights per platform, audience growth over 7, 30 or 90 days, and the connected accounts.
- **Create post:** posts, videos and stories for Facebook and Instagram, with media upload, a preview and optional scheduling.
- **Posts:** a filterable table of published and scheduled posts, with per-platform results.
- **Scheduler:** a calendar view of scheduled posts, where a scheduled post can be edited or cancelled.
- **Analytics:** KPI cards with change against the previous period, views per post, a posts table, and a per-post detail dialog that compares each metric with the median of similar posts. Filters cover platform, post type and period.

## Tech stack

- Next.js 16 (App Router) with React 19 and TypeScript
- MUI 7, including MUI X Data Grid, Date Pickers and Scheduler
- TanStack Query 5 for server state
- Zustand 5 for client state
- axios for HTTP
- Recharts for charts
- Sass modules, with Tailwind CSS 4 loaded globally
- Jest, React Testing Library and MSW for tests

## Project structure

| Path | Contents |
| --- | --- |
| `app/` | App Router routes and layouts. `/login` and `/signup` are public. Everything under `/app` (dashboard, posts, create post, scheduler, analytics) uses the shared layout with the sidebar and header. |
| `pages/` | Screen components (one folder per screen) that the `app` routes render. |
| `components/` | UI components grouped by feature (`analytics`, `create-post`, `dashboard`, `posts`, `scheduler`) plus `shared`. |
| `react-query/` | The axios client (`apiClient.ts`) and the query and mutation hooks, grouped by API area (`auth`, `connections`, `meta`, `posts`, `workspaces`). |
| `stores/` | Zustand stores. |
| `lib/` | Auth storage and session-cookie helpers, and persistence for the cached Meta accounts query. |
| `utils/` | Helper functions and the test render utility. |
| `types/` | Shared TypeScript types. |
| `proxy.ts` | Next.js proxy that guards `/app` routes. |
| `tests/` | Component tests for the sign-in form and dashboard. |

## State management

- **Server state** lives in TanStack Query. Every API call goes through a hook in `react-query/`, which uses the shared `APIClient` class.
- **Client and UI state** lives in Zustand stores:
  - `useAuthStore`: tokens and the "remember me" choice
  - `useDialogStore`: which dialog is open and its content
  - `useAlertStore`: the global alert
  - `usePostStore`: posts table filters and the create-post and edit-post drafts
  - `useWorkspaceStore`: the selected workspace
  - `useAnalyticsStore`: analytics filters (platform, type, period)

## Authentication flow

1. On login, the access and refresh tokens go into `useAuthStore`. With "remember me" the store is persisted to `localStorage`; otherwise to `sessionStorage`.
2. The store also sets a `sp_session` cookie. It holds no token, only a marker that a session exists. A remembered session gets a 7-day `Max-Age`; otherwise it is a browser-session cookie.
3. `proxy.ts` redirects any `/app` request without that cookie to `/login`. It does not check whether the token is valid; the API does that.
4. An axios request interceptor adds `Authorization: Bearer <access token>` to every request.
5. When a request gets a 401, the response interceptor calls `/auth/refresh` with the refresh token, stores the new pair and retries the original request once. Concurrent 401s share a single refresh request.
6. If the refresh fails, the stored session is cleared (when this tab has one), an alert is shown and the browser is sent to `/login`.

## Environment variables

See `.env.example`. Never commit a real `.env`.

| Name | Purpose |
| --- | --- |
| `NEXT_PUBLIC_BACKEND_API` | Base URL of socialpeak-backend. Used as the axios base URL and to check the origin of the Meta OAuth popup message. |

## Getting started

Requirements: Node.js, npm and a running socialpeak-backend.

```bash
npm install
cp .env.example .env   # then set NEXT_PUBLIC_BACKEND_API
npm run dev
```

The app runs on [http://localhost:3000](http://localhost:3000) by default.

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts the development server. |
| `npm run build` | Builds for production. |
| `npm run start` | Serves the production build. |
| `npm run lint` | Runs ESLint. |
| `npm test` | Runs the Jest tests. |

## Testing

Tests run in Jest with jsdom and React Testing Library. API calls in tests are mocked with MSW. The current tests cover:

- `useAuthStore`: which storage holds the session, what is persisted, rehydration, and clearing on logout
- `lib/authStorage`: the storage that follows the "remember me" choice
- `useAuthDetails`: sends the stored token and skips the request without one
- `SignInForm`: redirects when a remembered session exists
- Dashboard insights: calls the API only with a workspace and renders the response
- The dashboard `Card` and `SearchField` components

Run them with `npm test`.

## Known limitations and roadmap

- Access and refresh tokens are stored in browser storage, where page scripts can read them. The plan is to keep the refresh token in an HttpOnly, Secure, SameSite cookie instead.
- The backend stores one refresh token per user, so a new login ends the session on other devices. The plan is per-device sessions.
- Screen components live in `pages/`, which Next.js also treats as the Pages Router directory.
