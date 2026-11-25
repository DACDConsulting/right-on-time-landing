# Project memory

## Product intent & audience

- Static site project deployed via GitHub Pages (inferred from `.nojekyll` and GitHub workflow)
- Site content includes at least one page, styling, and screenshots

## Brand personality & voice

- Not yet inferred from project context

## Visual design & UX direction

- Static page with associated CSS styling
- Screenshots included as content assets
- No component framework or SPA structure inferred yet

## Decisions, constraints & rationale

- Build script copies project files into a `dist/` folder for deployment output
- GitHub workflow configured to publish from `dist/`
- `dist/` is gitignored; build output is generated at deploy time, not committed
- `.nojekyll` included in build output to disable GitHub Pages Jekyll processing
- Prior issue: build step only printed a message and produced no output, causing deployment to fail

## Open questions & assumptions

- Exact tech stack (plain HTML/CSS vs. a build tool) not yet confirmed
- Whether there are multiple pages or a single page is unverified
- No explicit design system, typography, or color choices inferred yet