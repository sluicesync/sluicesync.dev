# sluicesync.dev — vanity import host (GitHub Pages)

Static site that serves the Go vanity-import meta tags for `sluicesync.dev/sluice`
(and a minimal landing page). Hosting on GitHub Pages gives free Let's Encrypt
TLS, which `.dev` requires (it's HSTS-preloaded → HTTPS-only).

```
.
├── CNAME              # custom domain: sluicesync.dev
├── index.html         # apex landing (branded; links to repo + install cmd)
└── sluice/
    └── index.html     # go-import meta tag for module sluicesync.dev/sluice
```

`go get sluicesync.dev/sluice` → Go fetches `https://sluicesync.dev/sluice?go-get=1`,
reads `<meta name="go-import" content="sluicesync.dev/sluice git https://github.com/sluicesync/sluice">`,
and clones the repo. Humans hitting the same URL get redirected to GitHub.

## One-time setup

1. **Create the host repo** in the org: `sluicesync/sluicesync.dev` (public).
   Push these files to its `main` branch.
2. **Enable Pages:** repo → Settings → Pages → Source = "Deploy from a branch",
   branch `main`, folder `/ (root)`.
3. **Custom domain:** Settings → Pages → Custom domain = `sluicesync.dev`
   (the `CNAME` file already pins it). Leave **Enforce HTTPS** checked once it
   un-greys (required for `.dev`).
4. **DNS (Cloudflare)** — point the apex at GitHub Pages. **Set these records to
   "DNS only" (grey cloud), not proxied** — Cloudflare's orange-cloud proxy
   terminates TLS at Cloudflare and blocks GitHub from issuing the Pages cert that
   `.dev` requires.
   - `A`  @  →  `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `AAAA` @ → `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`

   Alternative (also grey-cloud), using Cloudflare's apex CNAME-flattening:
   - `CNAME @ → sluicesync.github.io`
   (Optional `www`: `CNAME www → sluicesync.github.io`.)
5. **Wait** for DNS propagation + GitHub's cert provisioning (minutes to a few hours).

## Verify

```bash
# meta tag served over HTTPS?
curl -s "https://sluicesync.dev/sluice?go-get=1" | grep go-import
# expect: <meta name="go-import" content="sluicesync.dev/sluice git https://github.com/sluicesync/sluice">
```

The actual `go install sluicesync.dev/sluice/cmd/sluice@latest` only resolves once
(a) the repo is live at `github.com/sluicesync/sluice` and (b) a tag has been
published under the new module path (see `MODULE-REWRITE-PLAN.md`). Deploying this
page **early** is fine and recommended — it lets DNS + the TLS cert settle before
transfer day.

## Notes
- The meta tag points at the **final** repo location (`github.com/sluicesync/sluice`).
  After the transfer, GitHub also redirects `orware/sluice` → `sluicesync/sluice`,
  so both paths resolve during the transition.
- Each additional module under the domain (e.g. a future `sluicesync.dev/x`) needs
  its own `x/index.html` with a matching `go-import` tag.
- This host must stay up: if `sluicesync.dev` 404s, `go get sluicesync.dev/sluice`
  breaks for everyone. GitHub Pages is a fine always-on host for that.
