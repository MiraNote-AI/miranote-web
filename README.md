# miranote-web

Web frontend for MiraNote.

## Branches & environments

Two long-lived branches, standard across every MiraNote-AI repo:

- **`main` = prod.** Always demo-ready. Nothing is committed to it
  directly; it changes only through a `dev -> main` pull request that the
  team merges on purpose when we want a new stable/demo build.
- **`dev` = default branch.** All day-to-day work merges here first.

Flow:

```text
feature/<topic>  ->  PR into dev  ->  CI green  ->  merge into dev
      ...  (dev accumulates and integrates work)  ...
when we decide it is demo-ready:
dev  ->  PR into main  ->  merge  =>  prod updated
```

Open every new PR against `dev` (the default branch). `main` is touched
only by the deliberate `dev -> main` promotion PR, so prod always holds
exactly what the team chose to ship.

## Website

`site/` is the static site served at https://miranote.app: the landing
page, the privacy policy at `/privacy` (the URL the iOS paywall links to),
`/support` and a 404 page. Plain HTML and one CSS file, no build step, no
external fonts or scripts (the site must load from China). `site/_headers`
sets the security headers on Cloudflare Pages.

Preview locally:

```bash
python3 -m http.server -d site
```

Then open http://localhost:8000.

The site is live. The owner deploys each change after review:

```bash
npx wrangler pages deploy site --project-name miranote-site
```

The custom domain `miranote.app` is added to the `miranote-site` project
in the Cloudflare dashboard (Workers & Pages > miranote-site > Custom
domains).
