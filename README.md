# MEGA BAKERS — Static Demo (GitHub Pages package)

A free-hosting, static demo version of the MEGA BAKERS website. No server,
no database, no build step: just `index.html` plus the `assets/` photos.
All paths are relative, so it works under a subpath such as
`username.github.io/mega-bakers/`.

## What's inside

- `index.html` — the whole site: hero, 6 departments (Fast Food, Cakes,
  Biscuits, Sweets, Desserts, Deals), full menu of 110 items / 171 size
  variants, 10 deals, search + department filter, cart, and WhatsApp
  checkout (order opens pre-written in WhatsApp to 0339-5555225).
- `assets/` — 32 optimized WebP photos (400px + 800px per category).
  Slow connections (2G / Data Saver) automatically get the small photos;
  images lazy-load.

Prices are the printed flyer prices, pending owner confirmation. Items
marked "Price to confirm" were glare-obscured on the flyer. Address shown:
Inayat Market, I-11/2, Islamabad (as printed on the flyer footer — owner
to verify). Timings show "Call for timings" because the flyer lists none.

## Static limits (by design)

- No admin dashboard, no accounts, no online order saving/database.
- The cart lives in the visitor's browser (localStorage) only.
- Checkout = WhatsApp prefilled message + copyable order summary.
- Payment is cash on delivery or pay at pickup only.

## Publishing on GitHub Pages — read this first

**Free GitHub Pages only works with a PUBLIC repository.** If the repo is
kept private, the free Pages link will NOT work — private-repo Pages
requires a paid GitHub Pro plan. This package has NOT been published;
publishing needs the owner's GitHub account and a decision on public vs
private.

If/when you decide to publish (public repo, free):

1. Create a new repository on GitHub, e.g. `mega-bakers` (public).
2. Upload everything in this folder (`index.html`, `assets/`, this
   README) to the repository root — drag-and-drop on github.com works,
   or `git push` if you use Git.
3. In the repo, open **Settings → Pages**.
4. Under "Build and deployment", set Source to **Deploy from a branch**,
   branch `main`, folder `/ (root)`, then Save.
5. Wait 1–2 minutes. Your link will be
   `https://YOUR-USERNAME.github.io/mega-bakers/`.
6. Open the link on a phone, add an item to the cart, and test the
   WhatsApp checkout button before sharing it with the client.

To update prices or items later, edit the catalogue data inside
`index.html` (search for `var DATA =`) and re-upload the file — or ask
for a regenerated package.

Alternatives if the repo must stay private: keep using the current demo
link, or use a free static host that allows private repos (e.g. Netlify /
Cloudflare Pages free tiers) — same folder, drag-and-drop deploy.
