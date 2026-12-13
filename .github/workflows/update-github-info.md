---
name: update-github-info
description: Draft practical updates for Mona's GitHub Info site from official GitHub sources.
intent: Keep Mona's GitHub Info website current with concise, practical updates grounded in official GitHub sources and reviewed before publication.
on:
  workflow_dispatch:
  schedule:
    - cron: "17 9 * * *"
permissions:
  contents: read
tools:
  edit:
  web-fetch:
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
safe-outputs:
  create-pull-request:
    title-prefix: "[Mona] "
    draft: true
    fallback-as-issue: false
    allowed-files:
      - "site/content/github-info.md"
engine:
  id: copilot
  copilot-sdk: true
---

# Update Mona's GitHub Info website

Read `notes/mona-notes.md` and the current `site/content/github-info.md` before
making changes.

Use the web-fetch tool to review:

- GitHub Blog: https://github.blog/latest/
- GitHub Changelog: https://github.blog/changelog/
- Awesome Copilot workflows: https://awesome-copilot.github.com/workflows/

Select only useful, recent information that helps developers learn GitHub
faster. Update `site/content/github-info.md` with concise, practical content.
Attribute information to its source, whether the GitHub Blog, GitHub Changelog,
or Awesome Copilot workflows, and do not add claims that the sources do not
support.

If there is no worthwhile, well-supported update, do not change the file; call
`noop` with a brief reason. Otherwise, open a draft pull request for Mona to
review using the configured `safe-outputs.create-pull-request`. Give it a
descriptive title mentioning Mona or GitHub Info, and explain the changes and
their official sources in the PR description. Do not write directly to `main`.
