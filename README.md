# Auto École Marrakech — single-file website (autoecole-marrakech.com)

**`index.html` is the entire website** — every image, icon, style and script is baked inside it.
One file. It cannot break from missing files or wrong folders.

## Put it on GitHub → Vercel (clean)
1. In your GitHub repo, **delete everything currently there** (the old flattened files + the .zip).
2. **Add file → Upload files** → upload **just these**:
   - `index.html`   ← required (the whole site)
   - `robots.txt`, `sitemap.xml`, `llms.txt`   ← SEO (optional but recommended)
   - Commit.
3. Vercel → Import this repo → **Deploy**. Done. Open the `…vercel.app` URL to test.
   - Framework: **Other** · no build command · root directory: leave default.

## Test checklist (on the live URL)
- Hero photo + logo load, headline “Votre permis, garanti.”
- **FR ⇄ ع** button (top-right) flips the whole page to Arabic / RTL.
- Gallery photos all show.
- WhatsApp float (bottom-right) opens chat to +212 664 17 27 00.
- Permit cards open the booking popup.

## Note
This runs React in the browser (fine for launch & testing). The `analytics.js` IDs and your real
social links can be added later — ask and I’ll regenerate this file with them baked in.
