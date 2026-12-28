# Project memory

## Product intent & audience

- Right On Time: an iOS app with an accompanying landing/privacy site (repo: DACDConsulting/right-on-time-landing), deployed via GitHub Pages
- Privacy policy exists and is actively maintained; serves app users reviewing data practices (Google Calendar access, on-device storage)
- App features inferred: views Google Calendar events, saves "trips" with alarms based on event locations, looks up addresses/routes via Apple Maps

## Brand personality & voice

- Privacy policy written in plain, reassuring, user-friendly prose; emphasizes data minimization and on-device processing
- Voice: transparent and practical (explains exactly what the app can and cannot do)

## Visual design & UX direction

- Static page with associated CSS styling; screenshots included as content assets
- No component framework or SPA structure inferred yet

## Decisions, constraints & rationale

- Build script copies project files into a `dist/` folder for deployment output; GitHub workflow publishes from `dist/`
- `dist/` is gitignored; build output generated at deploy time, not committed
- `.nojekyll` included in build output to disable GitHub Pages Jekyll processing
- Prior issue: build step only printed a message and produced no output, causing deployment failure — since resolved (rebuilds work)
- Privacy policy includes a "How we protect Google Calendar data" section covering: HTTPS encryption in transit, iOS Keychain for sign-in credentials, read-only Google Calendar scope, on-device processing, Apple Maps lookups, and disconnect behavior; last modified date updated alongside content changes
- Pattern: privacy policy updates should also bump the displayed last-updated date

## Open questions & assumptions

- Exact site tech stack (plain HTML/CSS vs. a build tool) not yet confirmed
- Whether there are multiple pages or a single page is unverified
- No explicit design system, typography, or color choices inferred yet
- Whether the landing site needs pages for app features/support beyond privacy policy