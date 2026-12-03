# Restructure: extensionless URLs

**Status: pushed to main (commit 3ce1324) — live on kyzenz.com. Sections 1-6 done except store listings. Sections 7-8 remain — Search Console and post-deploy verification.**

Goal: move every page from `name.html` to `name/index.html` so URLs drop the
`.html` extension (e.g. `moneybosshome/mbh.html` → `moneybosshome/` ,
`moneybosshome/privacy.html` → `moneybosshome/privacy/`).

Old `.html` files are kept in place as redirect stubs (not deleted) so
already-indexed/bookmarked links don't break while Google re-indexes.

## New layout

```
index.html                                  (unchanged, already clean: kyzenz.com/)

moneybosshome/
  index.html                                (was mbh.html)
  privacy/index.html                        (was privacy.html)
  help/index.html                           (was help.html)
  mbh.html                                   → redirect stub → /moneybosshome/
  privacy.html                               → redirect stub → /moneybosshome/privacy/
  help.html                                  → redirect stub → /moneybosshome/help/

moneybossdrive/
  index.html                                (was mbd.html)
  privacy/index.html                        (was privacy.html)
  help/index.html                           (was help.html)
  mbd.html                                   → redirect stub → /moneybossdrive/
  privacy.html                               → redirect stub → /moneybossdrive/privacy/
  help.html                                  → redirect stub → /moneybossdrive/help/

moneybossbusiness/
  index.html                                (new — real landing page, built from PRD content;
                                              screenshots are placeholder boxes until real ones exist)
  help/index.html                           (new — real FAQ, built from PRD content)
  privacy/index.html                        (was privacy.html)
  privacy.html                               → redirect stub → /moneybossbusiness/privacy/
  # index.html and help/index.html are indexable, real content now — not
  # yet in sitemap.xml / not yet submitted to Search Console since the
  # app itself isn't published and screenshots are still placeholders;
  # add both once ready
```

Relative paths get one level deeper for every page moved into a subfolder
(e.g. `privacy/index.html` is one level deeper than `privacy.html` was), so
`../kz-icon.png` → `../../kz-icon.png`, etc. Checklists below call this out
per file.

---

## 1. moneybosshome

- [x] Create `moneybosshome/index.html` from `mbh.html` (move, don't copy)
  - [x] `og:url` → `https://kyzenz.com/moneybosshome/`
  - [x] `canonical` → `https://kyzenz.com/moneybosshome/`
  - [x] `nav-back` link `href="/"` — unchanged (still one level under root)
  - [x] `<a class="nav-tab" href="help.html">FAQ</a>` → `href="help/"`
  - [x] footer `<a class="footer-link" href="privacy.html">Privacy Policy</a>` → `href="privacy/"`
  - [x] `../kz-icon.png` icon refs — unchanged (still one level under root)
- [x] Create `moneybosshome/privacy/index.html` from `privacy.html` (move)
  - [x] `og:url` → `https://kyzenz.com/moneybosshome/privacy/`
  - [x] `canonical` → `https://kyzenz.com/moneybosshome/privacy/`
  - [x] `og:image` `https://kyzenz.com/moneybosshome/Images/mbh_icon.png` — unchanged (absolute URL, fine)
  - [x] `<link rel="icon" href="../kz-icon.png">` → `href="../../kz-icon.png"`
  - [x] `<link rel="apple-touch-icon" href="../kz-icon.png">` → `href="../../kz-icon.png"`
  - [x] `nav-back` `href="mbh.html"` → `href="../"`
  - [x] footer `href="mbh.html"` → `href="../"`
- [x] Create `moneybosshome/help/index.html` from `help.html` (move)
  - [x] `og:url` → `https://kyzenz.com/moneybosshome/help/`
  - [x] `canonical` → `https://kyzenz.com/moneybosshome/help/`
  - [x] `<link rel="icon" href="../kz-icon.png">` → `href="../../kz-icon.png"`
  - [x] `<link rel="apple-touch-icon" href="../kz-icon.png">` → `href="../../kz-icon.png"`
  - [x] `nav-back` `href="mbh.html"` → `href="../"`
  - [x] footer `href="mbh.html"` → `href="../"`
- [x] Replace old `moneybosshome/mbh.html` with a redirect stub → `/moneybosshome/`
- [x] Replace old `moneybosshome/privacy.html` with a redirect stub → `/moneybosshome/privacy/`
- [x] Replace old `moneybosshome/help.html` with a redirect stub → `/moneybosshome/help/`

## 2. moneybossdrive

- [x] Create `moneybossdrive/index.html` from `mbd.html` (move)
  - [x] `og:url` → `https://kyzenz.com/moneybossdrive/`
  - [x] `canonical` → `https://kyzenz.com/moneybossdrive/`
  - [x] `nav-back` `href="/"` — unchanged
  - [x] `<a class="nav-tab" href="help.html">FAQ</a>` → `href="help/"`
  - [x] footer `href="privacy.html">Privacy Policy</a>` → `href="privacy/"`
  - [x] `../kz-icon.png` icon refs — unchanged
- [x] Create `moneybossdrive/privacy/index.html` from `privacy.html` (move)
  - [x] `og:url` → `https://kyzenz.com/moneybossdrive/privacy/`
  - [x] `canonical` → `https://kyzenz.com/moneybossdrive/privacy/`
  - [x] icon `href="../kz-icon.png"` → `href="../../kz-icon.png"` (both icon + apple-touch-icon)
  - [x] `nav-back` `href="mbd.html"` → `href="../"`
  - [x] footer `href="mbd.html"` → `href="../"`
- [x] Create `moneybossdrive/help/index.html` from `help.html` (move)
  - [x] `og:url` → `https://kyzenz.com/moneybossdrive/help/`
  - [x] `canonical` → `https://kyzenz.com/moneybossdrive/help/`
  - [x] icon `href="../kz-icon.png"` → `href="../../kz-icon.png"` (both icon + apple-touch-icon)
  - [x] `nav-back` `href="mbd.html"` → `href="../"`
  - [x] footer `href="mbd.html"` → `href="../"`
- [x] Replace old `moneybossdrive/mbd.html` with a redirect stub → `/moneybossdrive/`
- [x] Replace old `moneybossdrive/privacy.html` with a redirect stub → `/moneybossdrive/privacy/`
- [x] Replace old `moneybossdrive/help.html` with a redirect stub → `/moneybossdrive/help/`

## 3. moneybossbusiness

- [x] Create `moneybossbusiness/privacy/index.html` from `privacy.html` (move)
  - [x] `og:url` → `https://kyzenz.com/moneybossbusiness/privacy/`
  - [x] `canonical` → `https://kyzenz.com/moneybossbusiness/privacy/`
  - [x] icon `href="../kz-icon.png"` → `href="../../kz-icon.png"` (both icon + apple-touch-icon)
  - [x] `nav-back`/footer `href="mbb.html"` → `href="../"` (now that `moneybossbusiness/index.html` exists as a dummy page)
- [x] Replace old `moneybossbusiness/privacy.html` with a redirect stub → `/moneybossbusiness/privacy/`

## 4. Site-wide references

- [x] `index.html` — app cards
  - [x] `href="/moneybosshome/mbh.html"` → `href="/moneybosshome/"`
  - [x] `href="/moneybossdrive/mbd.html"` → `href="/moneybossdrive/"`
- [x] `sitemap.xml` — replace all entries with new clean URLs:
  - [x] `https://kyzenz.com/moneybosshome/mbh.html` → `https://kyzenz.com/moneybosshome/`
  - [x] `https://kyzenz.com/moneybosshome/help.html` → `https://kyzenz.com/moneybosshome/help/`
  - [x] `https://kyzenz.com/moneybosshome/privacy.html` → `https://kyzenz.com/moneybosshome/privacy/`
  - [x] `https://kyzenz.com/moneybossdrive/mbd.html` → `https://kyzenz.com/moneybossdrive/`
  - [x] `https://kyzenz.com/moneybossdrive/help.html` → `https://kyzenz.com/moneybossdrive/help/`
  - [x] `https://kyzenz.com/moneybossdrive/privacy.html` → `https://kyzenz.com/moneybossdrive/privacy/`
  - [x] `https://kyzenz.com/moneybossbusiness/privacy.html` → `https://kyzenz.com/moneybossbusiness/privacy/`
- [x] `promo/mbh-topbar.json` — `tapUrl` `.../moneybosshome/mbh.html#app` → `.../moneybosshome/#app`; `.../moneybossdrive/mbd.html` → `.../moneybossdrive/`
- [x] `promo/mbd-topbar.json` — same two `tapUrl` fixes
- [x] `promo/mbc-topbar.json` — same two `tapUrl` fixes
- [x] `404.html` — no change needed (only links to `/`)
- [x] `robots.txt` — no change needed (no page-specific paths)

## 5. Redirect stubs (old `.html` files)

For each old file listed above, replace its contents with a minimal
redirect page, e.g.:

```html
<!DOCTYPE html>
<meta charset="utf-8" />
<meta http-equiv="refresh" content="0; url=/moneybosshome/" />
<link rel="canonical" href="https://kyzenz.com/moneybosshome/" />
<title>Redirecting…</title>
<p>This page has moved to <a href="/moneybosshome/">/moneybosshome/</a>.</p>
```

- [x] Write/confirm redirect stub for `moneybosshome/mbh.html`
- [x] Write/confirm redirect stub for `moneybosshome/privacy.html`
- [x] Write/confirm redirect stub for `moneybosshome/help.html`
- [x] Write/confirm redirect stub for `moneybossdrive/mbd.html`
- [x] Write/confirm redirect stub for `moneybossdrive/privacy.html`
- [x] Write/confirm redirect stub for `moneybossdrive/help.html`
- [x] Write/confirm redirect stub for `moneybossbusiness/privacy.html`

## 6. External references (outside this repo)

- [x] MoneyBoss Home app (`D:\Project\Code\moneybosshome`) — update any hardcoded privacy/help/landing URLs (settings screen, paywall, promo config consumer, etc.) to new clean URLs
- [x] MoneyBoss Drive app — same check/update
- [x] MoneyBoss Business app — same check/update (if it references its own privacy URL already)
- [ ] Play Store listing(s) — Privacy Policy URL field → new `/privacy/` URL
- [ ] App Store Connect listing(s) — Privacy Policy URL / Support URL fields → new URLs
- [x] RevenueCat — N/A, no paywall configured yet

## 7. Google Search Console / SEO

- [ ] Resubmit updated `sitemap.xml` in Search Console
- [ ] Use URL Inspection → "Request Indexing" for each new clean URL
- [ ] Monitor the Pages report over the following 1–4 weeks:
  - [ ] New URLs move to "Indexed"
  - [ ] Old `.html` URLs move to "Page with redirect" / drop out (expected, not an error)

## 8. Verification after deploy

- [ ] Visit each new clean URL directly and confirm it loads (not 404)
- [ ] Visit each old `.html` URL and confirm it redirects correctly
- [ ] Click through all nav-back / footer / FAQ links on every page to confirm no broken internal links
- [ ] Check GA4 (`G-DRWL74TMQK`) tag still fires on every new page
- [ ] Re-check `og:image` / social preview rendering (e.g. via a link-preview debugger) for each new URL
