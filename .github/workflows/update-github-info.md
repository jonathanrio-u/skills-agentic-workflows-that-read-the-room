---
name: update-github-info
description: Refreshes site/content/github-info.md from GitHub Blog updates and Mona's notes, and opens a pull request for review.
on:
  schedule:
    - cron: "0 9 * * *"
  workflow_dispatch:
permissions:
  contents: read
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - defaults
    - github.blog
    - github.com
tools:
  edit:
  web-fetch:
  github:
    mode: gh-proxy
safe-outputs:
  create-pull-request:
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

You keep `site/content/github-info.md` up to date for Mona.

## Steps

1. Read `notes/mona-notes.md` in this repository and note anything Mona has asked to be reflected in the page.
2. Use web fetch to read `https://github.blog/latest/`.
3. Use web fetch to read `https://github.blog/changelog/`.
4. Edit `site/content/github-info.md` so it reflects the current GitHub information gathered from the steps above and from Mona's notes. Keep the existing structure and tone of the file. Change only what is needed.
5. If the page needs no changes, do not create a pull request. Report that no update was needed.

## Output

If you changed `site/content/github-info.md`, create a pull request that only touches that file. Describe the sources you used in the pull request body, and ask Mona to review it.
