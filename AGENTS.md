# Agent instructions

## Impeccable UI workflow

For UI implementation or review, follow [IMPECCABLE.md](IMPECCABLE.md) and the repository-local `.agents/skills/impeccable/SKILL.md`. Read established product/design context first; use scoped shape, critique and platform-appropriate audit passes. Existing safety, privacy, SEO, editorial, test and deployment rules remain binding. For non-UI work, use conditional guidance rather than creating a UI task.

## UI quality and simplification

Use this alongside the Impeccable workflow when proposing UI changes, informed by [Karan's UI audit approach](https://x.com/itsmeekaran/status/2136545118132011385).

- Start from the actual product, intended audience and tasks. Compare relevant design references and inspect the existing UI; remove duplicated copy, unnecessary labels, nested cards, decorative gradients, shadows, badges and icons only where they do not help users.
- Make the primary task clear through layout, alignment, spacing and restrained typography. Reuse existing tokens and components; preserve useful functionality, the established identity, real data and necessary guidance.
- Check meaningful labels, contrast, keyboard, focus and touch targets; verify loading, empty, error and success states where applicable. Keep accessibility, privacy and existing product constraints non-negotiable.
- Prefer small, justified changes to shared components. Seek owner approval before a structural redesign, dependency addition or change of product scope; do not treat this context update as approval to deploy.
- Capture rendered before/after evidence at representative desktop and narrow mobile sizes, exercise affected interactions and run the repository's relevant regression checks. Report source-only review, missing environments or untested states honestly; never claim a visual check without a rendered view.

Prioritize the overview, accuracy, privacy and support information. Keep qualifications, metadata, support paths and illustrative sample-floor-plan status accurate; never use private customer scans or project data for visual evidence.
