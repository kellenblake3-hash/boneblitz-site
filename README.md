# boneblitz-site

Public pages for the Bone Blitz iOS game, served by GitHub Pages from `main` (root).

| Page | URL |
|---|---|
| Home | https://kellenblake3-hash.github.io/boneblitz-site/ |
| Privacy Policy | https://kellenblake3-hash.github.io/boneblitz-site/privacy/ |
| Terms of Use | https://kellenblake3-hash.github.io/boneblitz-site/terms/ |
| Support | https://kellenblake3-hash.github.io/boneblitz-site/support/ |

The privacy and terms text is copied from the game repo (`docs/legal/*.html`); change it there first, then copy it here.
Plain HTML, no build step. `.nojekyll` stops Jekyll processing.

## Moving to 4926creativecollect.com later

Each page lives in its own folder (`privacy/index.html` and so on), so the paths stay the same on any domain:
`/privacy/`, `/terms/`, `/support/`. All links between pages are relative.

1. At your DNS host, add a `CNAME` record: `boneblitz` → `kellenblake3-hash.github.io`
   (for a subdomain such as `boneblitz.4926creativecollect.com`). For the bare domain, use GitHub's four `A` records
   (185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153).
2. In this repo: Settings → Pages → Custom domain → enter the domain → Save, then tick **Enforce HTTPS** once the
   certificate is issued (can take up to an hour). GitHub adds a `CNAME` file to the repo.
3. In the game: change `Links.SITE` in `game/services/links.gd` to the new address and ship a build.
4. In App Store Connect: update the Privacy Policy URL (App Information) and Support URL (the version's page).
   `node tools/asc_urls.mjs --site <new address> --apply` in the game repo does both.

GitHub keeps redirecting the old `github.io` addresses to the custom domain, so older builds keep working.
