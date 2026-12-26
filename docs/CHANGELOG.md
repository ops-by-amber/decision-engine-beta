# Public changelog

This page records notable changes to the hosted beta and public project page. It is not a source-code release history.

## December 26, 2026 — Saved-decision reliability

- Protect saved decisions from stale edits in another browser tab; warn when saving stops so users can export changes before reloading.
- Limit imported JSON files to 2 MiB and bound their complexity. Existing stored records are not subject to the new import limits.
- Verified the merged update with automated tests, lint, a production build and isolated Chromium multi-tab tests. Deployed to the existing public beta.
- The mathematical scoring, guided workflow and optional analytics settings are unchanged.

## December 25, 2026 — Public project page

- Improve the GitHub project page, screenshots, links, and explanation of the scoring model.
- Add a public roadmap, community conduct and contribution guidelines, security-reporting instructions, an accessibility statement, and clearer feedback templates.

## December 24, 2026 — Public beta (0.8)

- Publish the simplified guided workflow for decisions, choices, priorities, known facts, unknowns, requirements, and comparison.
- Show weighted fit, explicit uncertainty, blocked choices, and conditional leaders.
- Keep advanced tools, locally saved decisions, and import/export available.
- Add a privacy and limitations notice before the first decision input.
- Add optional, off-by-default usage analytics that do not collect decision content.

[Use the current hosted beta](https://decision-engine-574z.onrender.com/).
