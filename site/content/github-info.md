# GitHub Info

## Mona's editorial angle

Mona's website focuses on practical GitHub guidance backed by official references from:

- docs.github.com
- github.blog
- github.blog/changelog

## Latest GitHub Updates

### GitHub Apps can now trust Actions workflows as credentials

GitHub Apps now support workload federation for Actions workflows in public preview. A workflow exchanges its OIDC token for a short-lived installation access token, so you no longer need to store and rotate the app's private key in Actions secrets.

- Grant `id-token: write`, then use `actions/create-github-app-token` v3.5.0 or later with the app's client ID and no private key.
- Each policy trusts one workflow file, in one repository, on one branch. You can define up to 10 policies per app.

Source: [GitHub Changelog, December 18, 2026](https://blog.github.com/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials/)

### Focused issue timeline is now on by default

The focused issue timeline public preview is now on by default on github.com for all plans, rolling out over the coming week. The timeline loads more comments and key updates up front, and the full history stays in the "Activity" panel.

- Use the "Mentioned in" block to find every issue and pull request that references an issue.
- Project, parent issue, milestone, and pin changes now appear in the "Activity" panel rather than the timeline.

Source: [GitHub Changelog, December 21, 2026](https://blog.github.com/changelog/2026-12-21-issue-timeline-preview-on-by-default-and-draft-issue-status/)

## Current homepage themes

- GitHub collaboration basics: repositories, branches, pull requests, and merges.
- GitHub Copilot as an AI coding assistant across the IDE, CLI, and GitHub.
- GitHub Actions as the automation layer behind repository workflows.
- Recent GitHub Blog and Changelog stories worth watching.
