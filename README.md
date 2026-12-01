# Janus docs

Published at <https://docs.janus.hugoxk.online/>.

This repository is a thin GitHub Pages deployment for the Janus documentation.
The Markdown content, the shared template and the build script live in
[HugoXK/hugoxk-docs](https://github.com/HugoXK/hugoxk-docs); this workflow
checks that repository out, builds only `janus`, and publishes the result
to GitHub Pages.

- English: `/`
- 中文: `/zh/`

## How it is published

1. GitHub Actions clones `HugoXK/hugoxk-docs`.
2. Runs `node scripts/build.mjs --product janus` with
   `DOCS_HOST=docs.janus.hugoxk.online`.
3. Uploads `site/janus` as the Pages artifact.
4. GitHub Pages serves it at the custom domain `docs.janus.hugoxk.online`.

The DNS record must be a **DNS-only CNAME**:

```text
docs.janus.hugoxk.online  CNAME  hugoxk.github.io  (Proxy status: DNS only)
```

Do not proxy this name through Cloudflare. GitHub Pages terminates TLS for the
custom domain itself. The same pattern is used by `docs.fledge`,
`docs.flybot` and `docs.launchpad`.

## Rebuild

Run the workflow manually from the Actions tab, or push to `main`. A scheduled
run rebuilds from the shared source every six hours.
