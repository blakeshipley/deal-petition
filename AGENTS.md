# Goal

Keep Deal Petition a simple static HTML test site that opens directly in a browser.

# Context

`index.html` is the entire site. There are no install, build, or test commands.

# Success criteria and verification

- Open `index.html` in a browser. Check the intended content, any links and resources, and that the diff matches the request.
- Review your own code and aim for efficient code that isn't needlessly large.

# Design

- Match the design effort to the task. Small tweaks stay consistent with nearby UI. For a new page, section or redesign, aim for a polished result that fits this project's audience, and follow any direction Blake approved in mockups.
- Reuse the existing styles and shared markup before adding new ones. Keep anything used on more than one page in one shared place.
- Keep colors, type and spacing in the shared stylesheet, not hard-coded in pages. Keep it accessible: readable contrast, keyboard and focus states, responsive on mobile.
- For visible UI changes, check desktop and mobile screenshots before finishing.

# Hard constraints

- Never read real `.env` or credential files. Never print or commit secrets. Never touch signing keys.
- No new tests, CI workflows, or dependencies unless asked. No framework, toolchain, or deploy pipeline unless Blake asks.
- Never merge, deploy, or push to an auto-deploying branch without Blake's go-ahead.
- No restarts, edits, commits, or deployments on the Mac mini without Blake's explicit approval.

# Delivery

`ship_mode: direct`. Commit to `main` once verification passes. If Blake says "commit to main" or "ship it direct," commit to `main` once verification passes. Open a PR instead for large or uncertain changes.
