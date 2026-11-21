## ✅ Resolved since last pass
- **Gitter AI is now optional.** Course completion no longer depends on it: `finishLesson` in `LessonContent.tsx` only saves progress. AI is used only for optional review moderation when the learner has connected a Gemini/Groq/Anthropic key (`api/moderate-review.ts`), and the README and privacy policy say so. This closes the Module 1 friction wall from the previous pass.
- **Repository import and recommendations shipped.** Signed-in learners can connect GitHub repository access, list and select a repository, and receive recommendations from `src/lib/repositoryRecommendations.ts`. The API lives in `api/repositories/[action].ts` (`status`, `list`, `select`, `selected`, `disconnect`) plus the `github-repo-access` action in `api/auth/[action].ts`; the token and selected repo are stored server-side per user (`api/_lib/githubRepoAccess.ts`).
- **Spaced-repetition review is live on `/practice`.** Missed quiz questions come back at 1/3/7/14/30-day intervals (`src/lib/spacedRepetition.ts`). Cards are stored in `localStorage` only, so they do not sync across devices.
- **New lesson sandboxes.** `PullRequestSimulator.tsx` (guided PR workflow) and `WorkflowSandbox.tsx` (write a GitHub Actions workflow, validated by `src/lib/workflowValidation.ts`) sit alongside the Git sandbox.
- **Gitto, the account/settings helper, is live** (`src/lib/gittoLite.ts`). Same rule-based approach as Gitter Lite, scoped to site, account and privacy questions.
- **New pages:** `/git-history` (curated real commits with editorial notes) and `/support`.
- **Per-lesson progress is persisted** in a `lesson_progress` table via `api/lesson-progress.ts` (migration 002).
- **Admin stats endpoint added** (`action: stats`). Returns counts only: total users, users with progress, lesson rows, leaderboard entries, reviews.
- **Full account deletion shipped.** `api/admin/[action].ts`'s `delete-account` action removes the Redis user record (via `deleteUser` in `api/_lib/users.ts`) plus every dependent Postgres row (`user_progress`, `lesson_progress`, `leaderboard_entries`) in one shot, logged to `admin_actions`. `AdminPage.tsx` has a "Delete account" button per user with a confirm dialog. This closes the GDPR-style hard-delete gap from the previous pass.
- **CI checks run on pull requests and pushes to `main`.** `.github/workflows/ci.yml` uses Node.js 22 to run lint, unit tests, TypeScript checks, Playwright learner-journey tests (Chromium), and high-severity dependency audits; the production build runs after all five checks pass. The workflow can also be started manually. Current coverage: 19 Vitest files (about 99 cases) and 17 Playwright tests.
- **Dashboard achievements replace placeholder badges.** Seven achievements unlock from account-backed activity: completed course modules, weekly challenge completions, and a submitted course review. The dashboard shows earned and locked achievements and reports when progress data cannot be verified.
- **Role-specific guided capstones are live.** Junior Dev, DevOps, and Career Mode each have a six-step project guide at `/capstone`, with account-backed progress for signed-in learners and browser-saved progress for guests. Each linked GitHub repository currently contains a README guide but no runnable project scaffold; add starter code before describing these as code starters (see Fix first — the UI copy currently does call them starters).
- **AI-moderation rejections are now in the audit trail.** `api/moderate-review.ts`'s `logRejection()` writes every AI-rejected review to `admin_actions` (action: `ai-review-rejected`, with rating/comment/reply in `details`), so a wrongly-rejected genuine review can now be traced after the fact — previously only manual admin overrides were logged.
- **One-time admin user-list backfill has a real trigger.** `backfillAllUsersSet()` (SCANs Redis for `devflow:user:*` and adds any missing id to `devflow:all-users`) is wired to a `backfill-users` admin action and a "Backfill user list" button on `AdminPage.tsx` — no longer just a "worth adding" note, it's live and safely re-runnable.
- **Basic admin search added.** `AdminPage.tsx` now has a client-side search box over the users table (name, email, GitHub username), addressing part of "admin panel is functional, not pretty." Pagination is still absent — see below.
- **Admin dashboard is live.** A single-account-gated `/admin` page (server-enforced via `api/_lib/admin.ts`) lets the admin see every registered user, wipe a user's entire course progress, toggle a user's "has reviewed" flag, delete individual reviews (including legacy ones), and delete or bulk-reset leaderboard entries by week.
- **Admin actions are logged.** Every destructive admin call writes a row to `admin_actions` (best-effort — a logging failure never blocks the actual action).
- **Users became enumerable** via the `devflow:all-users` Redis set, now backfillable on demand (see above) rather than only growing on login.
- **Reviews got stable ids**, with legacy index-based delete fallback for pre-existing reviews.
- **Real backend is live.** Auth, sessions, reviews, progress, and leaderboard data run server-side through Vercel Functions, Upstash Redis, and Postgres.
- **Error boundaries added**, split by variant (`page` vs `overlay`).
- **Real 404 page.**
- **Email verification + password reset**, with rate limiting and generic responses.
- **GitHub OAuth**, full authorization-code flow with CSRF state check and secure session creation.
- **Gitter chat persistence** in `sessionStorage`, cleared on logout.
- **Gitter AI setup is dismissible** — clicking outside the optional AI setup or pressing Escape closes it without interrupting Gitter Lite.
- **Light-mode page palettes are consistent** — Practice, Progress, and the landing-page footer use the light canvas instead of the original full-page yellow.
- **Interactive Git sandbox shipped for lesson tasks.** `GitSandbox.tsx` models files, staging, commits, branches, merges, and a guided single-file conflict-resolution flow.
- **Automated accessibility checks added** to Playwright learner journeys with Axe; coverage is partial, not a full accessibility audit.
- **`GitterHelper`'s index bug is fixed.**
- **Routes are lazy-loaded** in `App.tsx`, including the admin page.
- **Real SQL leaderboard**, ranked via `RANK() OVER (...)`.
- **Server-side progress syncing** across devices via Postgres `user_progress`.
- **Dynamic API routing**, consolidated into three catch-all functions (`api/auth/[action].ts`, `api/admin/[action].ts`, `api/repositories/[action].ts`). The API has 9 Serverless Functions in total, under the Hobby-plan cap.
- **Single-use verification and reset tokens.**
- **Database schema introduced** — Postgres for leaderboard/progress, Redis for sessions/users/tokens.
- **GitHub OAuth callback deep-link bug fixed** (`vite.config.ts` `base: '/'`).
- **Added `vercel.json` SPA rewrite** excluding `/api/*`.
- **Three AI providers for Gitter AI (BYOK)** — Gemini, Groq, Anthropic — via shared `api/_lib/aiProviders.ts`.
- **AI-moderated reviews** via `api/moderate-review.ts`, fails open on provider hiccups.
- **Privacy policy updated** to reflect optional AI-moderated reviews, the three BYOK providers, and that provider limits or charges may apply.

---

## 🔴 Fix first: remaining data issues

- **Dashboard shows fabricated numbers.** The Streak card in `DashboardSection.tsx` displays `'3'` whenever any module is completed and `'0'` otherwise, which is not a real streak. The signed-out preview card also hardcodes "Top 25%" and "0 / 8". Replace with a real date-based streak (or remove the card) and drop the invented ranking.
- **Email login is hidden, not paused — still needs a real decision.** `EMAIL_LOGIN_ENABLED = false` exists only in `AuthModal.tsx`, so `/api/auth/login` and `/api/auth/register` are still live on the server. Either enforce the flag server-side or accept that the endpoints are open. It remains a stopgap pending a stable custom domain. The GitHub OAuth callback URL is configured outside the code (not found in `src/` or `api/`) — revisit if a custom domain is added.
- **Certificates are promised but do not exist.** `ReviewModal.tsx` and `GitterHelper.tsx` both tell learners they will "earn your certificate". Either build a downloadable certificate or reword that copy.
- **Capstone wording contradicts the repos.** `capstones.ts` and `CapstonePage.tsx` say "Starter repository", "Fork and clone your starter" and "Open starter repo", but the repos are README-only. Add runnable scaffolds or change the wording.
- **`db/schema.sql` is out of sync with the migrations.** Its header says it holds "the only SQL table" and it defines just `leaderboard_entries` and `user_progress`. `lesson_progress` and `admin_actions` exist only in `db/migrations/002` and `003`, so a fresh setup from `schema.sql` alone breaks lesson progress and the admin audit log. Add them to `schema.sql` or document that migrations must be run.
- **README is stale.** The Tech Stack section lists Next.js, "Backend: TBD", xterm.js and "Database: TBD". The real stack is Vite + React 19, Vercel Functions, Upstash Redis, Postgres, GSAP and Tailwind. xterm.js is not built (it is a long-term goal). `package.json` is also still named `my-app`.
- **GitHub account linking needs re-checking.** Repository access tokens are now stored server-side per user, but linking an existing password account to GitHub profile data has not been confirmed as persisted separately — verify, then update or remove this item.
- **No audit/event logging for non-admin actions.** Registrations, password resets, and logins still aren't logged anywhere for debugging or analytics — only admin-initiated destructive actions and AI-rejected reviews are, via `admin_actions`.
- **Rate limiters are still fragmented.** `api/_lib/rateLimit.ts`, `api/gitter.ts`, and `api/reviews.ts` each implement their own in-memory rate limiting. A shared Redis-backed implementation would survive serverless cold starts and simplify maintenance. (`api/admin/[action].ts` intentionally has none — single trusted account.)
- **Admin panel still has no pagination.** Search now exists (see Resolved), but the users/reviews/leaderboard tables will get unwieldy at real scale without it.

---

## 🟠 Architecture/robustness

- **Redis and Postgres are tightly coupled throughout the API layer.** Repository/service abstractions would ease future storage migrations.
- **Authentication logic is repeated.** Multiple endpoints manually call `getUserIdFromRequest()` and `getUserById()` instead of sharing middleware. `requireAdmin()` is a step toward this but only covers the admin case.
- **Request validation is handwritten everywhere.** Zod or Valibot could reduce duplicated validation code.
- **No centralized API error handler.** Nearly every endpoint repeats similar `try/catch` blocks.
- **No API versioning.** `/api/v1` would ease future breaking changes.
- **No OpenAPI/Swagger documentation.**
- **No loading skeletons** for GSAP-heavy pages during first paint.
- Allow users to edit or delete their own reviews.
- Show "Last synced" status for course progress.
- Add profile avatar customization.
- Add editable account/profile controls; `/settings` currently shows the signed-in profile summary and theme preferences.
- Cache leaderboard responses using HTTP cache headers (the API currently sends only `no-store`).
- Cache course metadata to reduce repeated API requests.
- Sync spaced-repetition review cards to the account; they currently live only in `localStorage`.

---

## 🟡 UX polish

- **Gitter AI doesn't stream.** Responses arrive all at once instead of token-by-token.
- **Achievements and leaderboard scores are real; streaks are not.** Achievements derive from saved module completions, challenge history, and course-review status, and leaderboard scores are persisted. The dashboard streak is currently a placeholder (see Fix first), and scenario-play streaks are still a simple play-count heuristic rather than a history of consecutive days.
- **No user profile page** showing achievements, certificates, completed modules, leaderboard history, or linked GitHub account in one place.
- **No notification system.** Success messages disappear instead of a persistent notification center.
- **Optimistic UI behavior is inconsistent.** Some course progress updates are optimistic, while reviews, leaderboard submissions, and admin actions wait for a server round-trip; define a consistent approach with rollback and error feedback.
- **Review moderation feedback could be clearer.** A rejected review just shows the AI's reply as an error — a "revise and resubmit" state keeping the draft text visible would feel less like a dead end.

---

## 🟢 Feature ideas worth considering

- Promote the lesson Git sandbox to a standalone page for free-form practice.
- Expand the guided, single-file merge-conflict exercise into a more flexible simulator with multiple files and conflict regions.
- Deepen repository import — beyond recommendations, use the connected repo for personalized practice scenarios.
- Persistent AI mentor — let Gitter remember progress across sessions instead of resetting on logout.
- Learning streak calendar (needs real date-based streak data first).
- Public learner profiles.
- Portfolio export (PDF/share page).
- Bookmark lessons.
- Search/filter on the Learn page.
- More weekly challenges — the current pool (`CHALLENGE_TEMPLATES`) contains four templates.
- Community discussion board.
- Full analytics on the admin dashboard — signups over time, completion-rate trends (the stats endpoint only returns totals today), a dedicated moderation queue for AI-flagged reviews (the audit log now exists — this would be the UI on top of it).
- Instructor dashboard.
- Basic first-party analytics.
- Offline support and mobile installation (PWA).
- Push notifications.
- Git branching visualizer.
- AI code review challenges.
- Complete a broader manual accessibility audit across routes, devices, and assistive technologies; automated Axe checks currently cover selected learner journeys.
- Localization.
- Expand the existing Vitest unit tests and Playwright learner-journey tests; maintain and extend the CI checks as coverage grows.
- Add runnable, minimal starter-code scaffolds to the three capstone repositories; their READMEs currently describe projects learners must build from scratch.

## Code review activity

GitHub code-review activity should reflect useful reviews that were actually submitted. Review projects you understand, read the diff, leave specific actionable feedback, and submit the review with GitHub's **Review changes** control. Merging a pull request or leaving an unsubmitted comment is not a substitute for a review; do not create trivial reviews to inflate activity.

## 🔵 Long-term goals

- Multi-course support (beyond Git)
- Team workspaces
- Organizations/schools
- Custom learning paths
- Interactive terminal emulator
- Certification exams
- Course authoring tools
- Plugin architecture for future modules