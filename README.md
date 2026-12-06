# moovsi-landing-page

The public website of Moovsi at <https://moovsi.com>: the landing page (`index.html`), the privacy policy the apps link
to (`privacy.html`; `privacy-policy.html` is a copy kept for old links) and the custom 404 page (`404.html`).

## Hosting

The site is served by **GitHub Pages**, straight from this repository:

| Setting | Value |
|---|---|
| Source | branch `main`, folder `/` (classic Pages build, no GitHub Actions workflow) |
| Custom domain | `moovsi.com`, set by the `CNAME` file. The domain is verified for the organisation |
| DNS | `moovsi.com` has the four GitHub Pages `A` records (`185.199.108.153` to `185.199.111.153`) at the domain's registrar |
| HTTPS | certificate issued by GitHub for `moovsi.com` and renewed automatically |
| Build | none. `.nojekyll` turns Jekyll off, so every file is published exactly as it is, folders whose names start with a dot (such as `.well-known/`) and this README included |

**Deploying** means pushing to `main`: Pages publishes the new version in a minute or two. Nothing needs to be built
first.

Only `moovsi.com` lives here. The API (`api.moovsi.com`) and staging (`staging.moovsi.com`) are served by the backend's
server, not by GitHub Pages (see `Filmatch-Go`).

### Known gaps

- **HTTPS is not enforced**: `http://moovsi.com` is served as is instead of redirecting to `https://`. It can be turned
  on in the repository's Settings → Pages → *Enforce HTTPS*.
- **`www.moovsi.com` does not point to GitHub Pages**: it resolves to the registrar's default host and has no
  certificate. To serve it, add a `CNAME` record `www` → `catdevsstudioorg.github.io`; Pages then redirects it to
  `moovsi.com`.

## Files the apps depend on

- `privacy.html`: both apps link to it (iOS from the register screen and About, Android from About). Moving it breaks those links.
The links the apps share (`go.moovsi.com`) and the two files that let the apps open them are served by the backend, not
from here (see `DOC/links.md` in `Filmatch-Go`).

Keep `sitemap.xml` (and its `lastmod` dates) up to date when a page is added or changed.
