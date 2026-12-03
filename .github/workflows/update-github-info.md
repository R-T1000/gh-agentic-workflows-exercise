---
name: update-github-info
description: Propose practical, sourced updates to the GitHub Info page for Mona's review.
intent: Keep the GitHub Info page useful and current with concise, officially sourced guidance for developers.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
engine:
  id: copilot
  copilot-sdk: true
  env:
    COPILOT_GITHUB_TOKEN: ${{ secrets.COPILOT_GITHUB_TOKEN }}
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit: true
  web-fetch: {}
safe-outputs:
  create-pull-request:
    reviewers:
      - monatheoctocat
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md`. Fetch both
https://github.blog/latest/ and https://github.blog/changelog/. Also web fetch
https://awesome-copilot.github.com/workflows/.

Find recent, developer-relevant information that is useful to the page and not
already covered. Verify details against the official source pages. Keep summaries
short and practical, preserve the existing editorial angle, and link each addition
to its specific source.

Edit only `site/content/github-info.md`. If none of the sources has a meaningful new
addition, use `noop` with a brief reason. If a required source cannot be fetched
or verified, use `report_incomplete` and do not propose an update.

When the page needs an update, use `create-pull-request` to open a pull request for Mona to review.
Include a concise summary and the source links in the PR description, and explicitly ask Mona
to review it. Never write directly to `main` or merge the PR.
