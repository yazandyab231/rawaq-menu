# Rawaq (رواق): digital menu demo

A mobile-first QR menu for a **fictional** specialty café in Riyadh. Portfolio demo with sample content. Rawaq is not a real business.

**Live demo:** https://yazandyab231.github.io/rawaq-menu/

Plain HTML, CSS and vanilla JS. No framework, no build step, no backend.

## Files

| File | What it is |
|---|---|
| `menu.json` | **All content**: café info, hours, categories, items, prices, calories, allergens, photos. The only file you edit day to day. |
| `index.html` | Page shell. |
| `styles.css` | All styling (light and dark, RTL and LTR). |
| `app.js` | Renders the menu from `menu.json`; language toggle, search, chips, expand. |
| `images/` | The 5 photos (WebP). |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is. |

## Editing the menu

Change `menu.json` and redeploy. Nothing else needs touching.

- **Price or calories:** change `price` / `calories` (numbers, no quotes).
- **Sold out today:** set `"available": false`. The item greys out with "نفد اليوم".
- **New / iced / hot tags:** `"tags": ["new", "iced"]`. Any of `new`, `iced`, `hot`.
- **Allergens:** any of `milk`, `nuts`, `gluten`, `eggs`, `sesame`. Empty list shows "contains none of these".
- **Choices** (e.g. the bean for Iced V60): add an `options` object like the one on `iced-v60`.
- **Photo cards ("Rawaq picks"):** any item with `"signature": true` and an `image` path appears in the photo row, in menu order.
- **Hours:** `hours.default` applies every day; add a day key (`sun`, `mon`, `tue`, `wed`, `thu`, `fri`, `sat`) to override it. Closing after midnight works (`"close": "01:00"`). "Open now" is computed in Riyadh time (`timezone`), whatever time zone the customer's phone is set to.
- **Footer links:** fill `maps_url`, `whatsapp` (number with country code, e.g. `9665XXXXXXXX`) and `instagram` (handle or URL). An empty value hides its button.

Validate the JSON before deploying (a missing comma breaks the whole menu): paste it into any JSON validator, or run `python3 -m json.tool menu.json`.

## Photos

The 5 photos are AI-generated (ElevenLabs, gpt-image model) for this demo. No real café's photos are used. To swap in a real café's own photos, replace the files under the same names:

| File | Shown | Size | Budget |
|---|---|---|---|
| `hero.webp` | Top of page | 1280 × 720 | ≤ 70 KB |
| `date-cardamom-latte.webp`, `strawberry-cloud-matcha.webp`, `saffron-cream-latte.webp`, `pistachio-kunafa-cheesecake.webp` | Photo cards | 600 × 600 (square) | ≤ 50 KB each |

Convert with e.g. `cwebp -q 78 -resize 600 600 in.jpg -o out.webp`, or squoosh.app.

Why 50 KB and not 80: fonts + code are about 190 KB, and all 4 card photos load on the first screen. At 80 KB each the page lands near 590 KB, over the 500 KB budget.

## Running locally

`fetch()` needs a web server (opening `index.html` as a file won't load `menu.json`):

```bash
# from the repository root
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploying (GitHub Pages)

The site is served by GitHub Pages straight from the `main` branch, repository root. There's no build step: push to `main` and the live site updates in a minute or two.

GitHub Pages caches every file for 10 minutes, so `app.js` asks for `menu.json` with `cache: 'no-cache'`. Phones re-check it on every load, and a price or sold-out change shows up as soon as Pages has published it.

## Measured (local, Lighthouse 12 mobile preset)

| | Performance | Accessibility | Best practices | SEO | Page weight |
|---|---|---|---|---|---|
| Final photos (28–50 KB each) | 99 | 100 | 100 | 100 | 400 KiB |
| After design review (v6) | 98–99 | 100 | 100 | 100 | 357 KiB |

Measured against a local server, so real-world numbers on a phone network will differ somewhat. Re-run Lighthouse after deploying.

## Look

- Warm sand everywhere: there is no dark mode, by choice, so the menu keeps one beige identity on every phone.
- Thin Arabic geometric ornament in `--ornament` (#9C7548, 3.6:1 on the sand, so it reads clearly at 1px): an eight-point-star (najma) band under the header and above the footer that joins a star border down both screen edges, and a solid accent star before each section title. All are inline SVG in `styles.css`, about 1.2 KB in total, and hidden from screen readers.
- Text keeps 24px clear of the screen edge so the frame never touches a price; the chip and photo rows fade out before they reach the frame.
- Orange is reserved for the active category and the brand mark. "New" is a pale tinted tag, "Sold out today" a solid dark tag, and the open-now dot is green.
- Tapping an item tints the row and shows allergens (and options, such as the bean for the iced V60) under its description.
- The menu column is capped at 640px, so on a tablet each row stays easy to read across.
- Arched hero and photo cards, after the arcade a riwaq (رواق) is named for.

## Accessibility notes

- The plan's accent `#D9622B` on the sand background is 3.15:1, below WCAG AA (4.5:1) for small text such as prices. It is kept as the brand fill (active chip, "new" tag, with dark text at 4.96:1); prices use a deeper `#A84A18` (4.94:1) in light mode. - Items are real buttons with `aria-expanded`; one open at a time.
- Arabic search ignores diacritics and folds أ/إ/آ → ا, ة → ه, ى → ي, so "اسبريسو" finds "إسبريسو".
