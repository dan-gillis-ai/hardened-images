# hardened-images

Upstream container images rebuilt with their **distribution packages upgraded** — application code untouched.

```console
$ docker pull ghcr.io/daniel-gillis/hardened-images/uptime-kuma:2.5.9-hardened
```

## Why

Container scanners report every package present in an image, including base-OS
libraries the application never loads. When a project ships its own code
promptly but its Debian/Alpine base lags, those findings accumulate and cannot be
cleared by waiting or by bumping the tag — the image is already on its latest
release.

Rebuilding from the exact upstream tag with `apt-get upgrade` / `apk upgrade`
clears that class of finding without diverging from upstream.

| Image | Upstream | HIGH/CRITICAL before | after |
|---|---|---|---|
| `uptime-kuma:2.5.9-hardened` | `louislam/uptime-kuma:2.5.9` | 1,215 | **430** |

## What this does *not* do

Patching the distribution does nothing for findings in an **application**
binary. Measured and rejected for that reason:

| Image | Cleared |
|---|---|
| `gotenberg:8.40.0` | 4 of 293 |
| `paperless-ngx:3.4.2` | 4 of 237 |
| `nextcloud:35.0.2` | 4 of 163 |

Those are Python/Go/PHP payloads — only an upstream release fixes them. Adding
them here would publish an image labelled "hardened" that is not meaningfully
harder, which is worse than publishing nothing.

## Guardrails

- `ORIGINAL_USER` is preserved, so a rebuild cannot silently turn a non-root
  service into a root one.
- The workflow fails if a rebuild clears less than 20% of findings.
- Only the distribution is touched: no application code, no extra tooling, no
  shell baked in.

## Why public

GitHub container packages inherit the visibility of the repository they are
published from, and a package linked to a private repository cannot be made
public independently. Publishing from a public repository is what makes these
images pullable by anyone — and it means the build is auditable.

## Licence

The rebuild recipe is MIT. The images contain upstream software under its own
licence — `uptime-kuma` is MIT.
