- **Project**: Browser enabler (Vite/TS) + processor service (Fastify 5/TS) connecting Nuvei PSP to commercetools Checkout via Connect.
- **Core Value**: Card-first reconciliation — no duplicate, missing, or misattributed transactions between browser Checkout, Nuvei, and commercetools Payments.
- **Constraints**: Idempotent state transitions; never log/expose secrets, PANs, or tokens; follow commercetools Connect patterns; verify against Nuvei sandbox before production claims.
- **CI**: GitHub Actions runs `commercetools connect validate`; use `npm ci` with committed lockfiles; add build + test gates before production.
- **Never deploy**: The user handles all deployments manually. Never trigger commercetools Connect deployments, redeployments, or deployment actions.
- **Do Not Use**: pnpm, Express/Koa/NestJS, Next.js/React for enabler, custom commercetools types, separate webhook service, browser-side status as final truth.

## Commits

Every commit written with AI assistance has to carry a `Co-Authored-By` trailer naming the agent that wrote it.

Add an `AI-Authored: full` trailer to a commit when you wrote every line in it. Omit it if a
human changed anything in that commit. Put it above `Co-Authored-By`, which stays last on
any commit you contributed to.

When opening a PR, tick only true checklist boxes. Judge them from the whole branch, not only
the commits you wrote; a commit without trailers was probably written without an agent.

- "The ticket described all the work in this PR": tick it when every change in the diff is work
  the ticket asks for. A second feature, a fix made on the way, or a change someone asked for
  outside the ticket unticks it. Questions you asked and decisions you were given while doing
  the ticket's work don't.
- "Approach" and "implementation" cover the ticket's work only. An approach counts as produced
  by an agent when an earlier agent wrote it, or when you offered options and a person chose
  between them — but not when a person gave you the approach.
- "Every commit here was written entirely by an agent": every commit on the branch carries
  `AI-Authored: full`.
