# Mini games public preview

Kept candidates (latest snapshot of each open PR):

- PR #105: https://stasischen.github.io/mini-games-preview/pr-105/946cb206ef6a819557e18052263927de2e0ed18a/games/survivor/
- PR #114: https://stasischen.github.io/mini-games-preview/pr-114/5c62ff8e88b73e65afbc7e29b1bfbdbe5345d669/games/survivor/

When a PR is merged or closed, delete its `pr-<number>/` folder. While a PR is open, keep only its latest snapshot. Git history still holds removed snapshots.

This branch contains only static candidate payloads. Do not run source scripts or add CI workflows. Each candidate is immutable and isolated by PR and full source SHA. The source game repository and its main branch are unchanged by this payload.

Candidate snapshots disable service worker registration and PWA installation only within the snapshot, and isolate storage keys by PR/SHA. No production worker is unregistered and no cache is deleted. `sw.js`, `manifest.webmanifest`, tests, tools, docs, screenshots, logs, coordination data, and Git metadata are not published. Each candidate includes a SHA-256 manifest and logical adapter diff.
