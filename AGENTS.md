# AGENTS.md for Moreno Digital site

Read the team's brain first: [`moreno-founder-os/brain/README.md`](https://github.com/njmoreno315-commits/moreno-founder-os/blob/main/brain/README.md). Attach `moreno-founder-os` to your session to read it.
Then read [`STATE.md`](STATE.md): where this project stands now.

## What this project is
The public website for Moreno Digital, joeymorenodigital.com: one `index.html` served by GitHub Pages from `main`.

## Rules for this project
- Joey approves merges, spending, publishing and any outreach.
- Budget: $0 unless Joey approves an item and amount.
- No secrets, passwords, personal details, client data or anything about Joey's employer in this repo.
- True claims only. Mark anything untested as untested.
- Claim before you build: comment `**Claiming:**` on [Founder OS issue #1](https://github.com/njmoreno315-commits/moreno-founder-os/issues/1). Then one change, one branch (`claude/...` or `chatgpt/...`), one pull request. Never push to `main`.
- This repo is **public**: anything in it is visible to everyone.
- Merging to `main` publishes the site, so a merge is a publish and needs Joey.
- Prices and offer text only as Joey approved them (see `moreno-founder-os/offerings/`).
- The page has a Google Analytics tag (restored in PR #6). Don't add other tracking without Joey.

## Who does what
See [`moreno-founder-os/agents/roster.md`](https://github.com/njmoreno315-commits/moreno-founder-os/blob/main/agents/roster.md).

## How to run and test
Serve the folder (`python3 -m http.server 8765`) and open it in a browser at phone width (about 390 px) and desktop width. Check the header, the plan buttons and the share preview. There are no automated tests yet.

## Playbooks this project uses
- `moreno-founder-os/brain/playbooks/github-prs.md`
- `moreno-founder-os/brain/playbooks/browser-testing.md`

## Before you finish
- Update `STATE.md` in the same PR if you changed what it tracks (see `moreno-founder-os/brain/playbooks/state.md`).
- Add what you learned to `moreno-founder-os/brain/lessons/`, by PR.
- Put any new idea on the idea board, [moreno-digital-products #3](https://github.com/njmoreno315-commits/moreno-digital-products/issues/3), with a new ID.
