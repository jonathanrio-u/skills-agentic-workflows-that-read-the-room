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
    - awesome-copilot.github.com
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
4. Use web fetch to read `https://awesome-copilot.github.com/workflows/`.
5. Edit `site/content/github-info.md` so it reflects the current GitHub information gathered from the steps above and from Mona's notes. Keep the existing structure and tone of the file. Change only what is needed.
6. If the page needs no changes, do not create a pull request. Report that no update was needed.

## Output

Do not write to the default branch directly. If you changed `site/content/github-info.md`, use the `create-pull-request` safe output to open a pull request. The pull request must only change `site/content/github-info.md`. Title it clearly as a GitHub info update. In the pull request body, list the sources you used and ask Mona to review the changes before merging.
