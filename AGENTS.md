# Repo

Older static HTML test site. No framework, build, or hosted deploy hook in this repo.

# Commands

None. Open the HTML files directly. There is no install, dev server, or test script.

# Verify

`light` (default): the diff matches the ask, and the edited pages still open as HTML. Do not add tests or a toolchain.

# Ship mode

`ship_mode: direct`. Commit to `main` once verify passes. If Blake says "commit to main" or "ship it direct," commit to `main` once verify passes. Open a PR instead when the change is large or uncertain.

# Task sizing

Small is the default and needs no planning step. Large means a multi-page rewrite, about 300 lines or more or about 8 files or more, or Blake saying "plan this".

# Don'ts

- No new tests, CI workflows, or dependencies unless asked.
- Do not read real `.env` files or print secrets. Agents never commit secrets.
- Do not stand up a framework or deploy pipeline unless Blake asked.

# Review

One pass, blockers only, at most 2 fix rounds. Do not nitpick small improvements or get stuck in a loop.
