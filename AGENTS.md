# AGENTS.md

`red5pro-whep-player`: a bare-bones live stream player built on the Red5 HTML
SDK `WHEPClient`, configured by query parameters and embeddable in an
`iframe`. Plain static HTML, no build step; published to GitHub Pages from
`main`. See `README.md` for the parameters.

## Layout

- `index.html` — the player
- `index-styled.html` — the player with a themed UI
- `iframe-form.html` — form that builds a player URL and previews it in an
  `iframe`
- `images/` — poster image
- `.github/workflows/` — Pages deploy (`static.yml`), CI (`ci-html`,
  `ci-yaml`, `ci-actionlint`) and SAST (`sast-trivy`, `sast-gitleaks`)

## Commands

```bash
python3 -m http.server 8000      # open http://127.0.0.1:8000/
npx --yes html-validate@11.29.0 ./*.html
```

## Branches

- `main` is the release branch; every push to it deploys GitHub Pages.
  Branch from it (`feature/<TICKET>`) and open a PR back into it.
- `main` is protected: PR with an approval and green checks.

## Commit & Pull Request Guidelines

- Commit messages and PR titles start with the ticket key, then a short
  imperative summary: `RED5DEV-123: Fix …`. Do not put the key at the end or
  in brackets, and do not use `fix:`/`feat:` prefixes.
- Keep commits focused on one logical change.
- PR descriptions use the sections of `.github/pull_request_template.md`
  (Summary, Testing, Checks). The repository is public: no internal links,
  customer names or environment details in code, docs or PR text.

## Security

- Never commit secrets: stream tokens, server credentials, `.env` files.
  Defaults in the pages and `README.md` use public placeholders.
- The whole repository is published to GitHub Pages: anything committed is
  public on the site too.
- `sast-gitleaks` scans every PR; a finding blocks the merge. If a secret
  was committed, tell the team so it is rotated — removing it in a later
  commit does not remove it from history.
- `sast-trivy` baselines live in `.trivyignore.yaml`; every entry needs a
  `statement` explaining why it is accepted.
