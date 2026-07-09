# Auto École Marrakech — Marketing Launch Kit

> **What this is:** the step-by-step operator playbook to get the business found on Google,
> live on social media, and running cheap local ads. Work it top to bottom. Everything the
> *website* needs is already coded — this document is about the accounts and content that
> live *outside* the code, plus exactly which placeholder to swap once each account exists.
>
> **Honest scope note:** creating Google/social accounts, verifying a business, and spending
> ad money legally require *you* (the owner) to accept each platform's Terms, pass phone/SMS
> and identity checks, receive Google's mailed PIN postcard, and attach a real payment card.
> Those steps can't be automated by a bot without getting the accounts banned — so this kit
> makes each one a 5-minute click-through instead of a research project.

---

## 0. What's already done for you (in `index.html`)

You do **not** need to touch these — they're built and waiting for real values:

| Feature | Status | What it needs from you |
|---|---|---|
| SEO title, description, keywords, canonical, hreflang FR/AR | ✅ live | nothing |
| Open Graph + Twitter Card (link previews) | ✅ live | a real share image — see §6 ⚠️ |
| Google `DrivingSchool` structured data (JSON-LD) | ✅ live | confirm address/phone, add real `sameAs` links |
| GA4 (Google Analytics) tag | ✅ coded, no-op until set | `GA4_ID` |
| Google Ads remarketing + conversion tag | ✅ coded, no-op until set | `GOOGLE_ADS_ID`, `ADS_CONV_BOOK` |
| Meta Pixel (Facebook **and** Instagram share one) | ✅ coded, no-op until set | `META_PIXEL_ID` |
| Auto-tracking of WhatsApp/phone clicks as conversions | ✅ live | nothing |

The tracking IDs all live in **one block** near the top of `index.html`, in `window.AEM_TRACKING`.
Search the file for `AEM_TRACKING` and you'll find:

```js
window.AEM_TRACKING = {
  GA4_ID:        'G-XXXXXXXXXX',      // ← paste GA4 Measurement ID here
  GOOGLE_ADS_ID: 'AW-XXXXXXXXXX',     // ← paste Google Ads tag ID here
  ADS_CONV_BOOK: 'AW-XXXXXXXXXX/booking', // ← paste "AW-xxxx/AbCdEf" conversion label
  META_PIXEL_ID: 'XXXXXXXXXXXXXXX',   // ← paste 15-16 digit Meta Pixel ID
};
```

Until you replace them, the code detects the `XXXX` placeholder and stays a silent no-op — the
site never errors. **Fill them in as you create each account below**, then redeploy (push to
GitHub → Vercel auto-deploys).

---

## 1. Account creation order (do it in this sequence)

Order matters — later accounts reuse earlier logins and assets.

1. **A dedicated Google account** for the business (not your personal Gmail). e.g. `autoecole.marrakech@gmail.com`. This becomes the master login for Google Business, Analytics, and Ads.
2. **Google Business Profile** (the map/search listing) → *biggest single win for a local school.*
3. **Google Analytics 4** → gives you `GA4_ID`.
4. **Facebook Page** (via a personal FB account you own) → this is the hub for Meta.
5. **Instagram**, then **link it to the Facebook Page** (so one Meta login runs both).
6. **Meta Business Suite / Events Manager** → gives you `META_PIXEL_ID`.
7. **Google Ads** → gives you `GOOGLE_ADS_ID` and the conversion label `ADS_CONV_BOOK`.
8. *(Optional)* **TikTok** — high reach with young learners, the exact permit-B demographic.

> **Reserve the handle `autoecolemarrakech` on Facebook and Instagram.** The site's structured
> data already claims those URLs. Grab the matching handle so Google connects the site to the
> profiles automatically. If the handle is taken, pick one consistent name (e.g.
> `autoecole.marrakech`) and update the two `sameAs` links in the JSON-LD to match.

---

## 2. Google Business Profile — step by step (Morocco)

This is the **#1 priority.** It's what makes you show up in Google Maps and the local "3-pack"
when someone searches *auto école Marrakech*.

1. Go to **google.com/business** → sign in with the dedicated business Google account.
2. Business name: **Auto École Marrakech**.
3. Category (critical): **Driving school** (`École de conduite`). Add secondary categories if
   offered (e.g. *Educational institution*).
4. Location: enter the real address — **Appartement 1, Immeuble B2, Lotissement Cinco, Rue Al
   Mouzdalifa, Marrakech**. Place the map pin precisely on the door.
5. Service area: add **Marrakech** and nearby communes you serve.
6. Phone: **+212 664 17 27 00** (same number as the site — consistency helps ranking).
7. Website: **https://autoecole-marrakech.com**.
8. Hours: **Mon–Fri 08:00–20:00, Sat 09:00–18:00, Sun closed** (matches the site).
9. **Verification:** Google will offer postcard (mailed PIN to the address — arrives ~1–2
   weeks in Morocco), and sometimes phone/video. Choose whatever's offered; **video
   verification** (a short clip of your premises + signage) is often fastest if available.
10. After verification, complete the profile to 100%:
    - Upload **≥10 photos**: storefront/signage, the double-command cars, a lesson in progress,
      instructors, the classroom. Real photos beat stock every time.
    - Add **Services**: Permis B, Permis A moto, Permis C poids lourd, Permis D bus, Code de la
      route, Perfectionnement.
    - Write the business description (see §5 for FR/AR copy you can paste).
    - Turn on **Messaging** and **WhatsApp** if offered.
11. **Reviews are the ranking engine.** Ask every student who passes to leave a Google review.
    Google Business gives you a short review link — put it in a WhatsApp template:
    > *"Félicitations pour votre permis 🎉 Un avis Google nous aiderait énormément : [lien]"*

> **No `GA4_ID`/`sameAs` change needed here** — Google Business is separate from the site code.
> But it's the single highest-ROI thing in this whole kit. Do it first.

---

## 3. Google Analytics 4 → get `GA4_ID`

1. **analytics.google.com** → *Admin → Create Property* → name it "Auto École Marrakech".
2. Add a **Web data stream** for `https://autoecole-marrakech.com`.
3. Copy the **Measurement ID** — looks like `G-ABCD1234EF`.
4. Paste it into `GA4_ID` in `index.html`, redeploy.
5. In GA4, mark these events as **conversions** (the site already fires them):
   `book_lesson`, `lead_submit`, `whatsapp_click`, `call_click`.

---

## 4. Facebook + Instagram + Meta Pixel → get `META_PIXEL_ID`

1. **facebook.com** → create a **Page** (not a personal profile) named *Auto École Marrakech*,
   category *Driving School*. Handle: `autoecolemarrakech`.
2. Fill Page: profile photo (logo), cover (a fleet/hero photo), About, hours, address, phone,
   website, WhatsApp button.
3. **instagram.com** → create `@autoecolemarrakech` → *Settings → switch to Professional /
   Business account* → **link it to the Facebook Page**.
4. Go to **business.facebook.com → Events Manager → Connect Data Source → Web → create a Pixel**.
5. Copy the **Pixel ID** (15–16 digits) → paste into `META_PIXEL_ID` in `index.html`, redeploy.
6. Use **Test Events** in Events Manager to confirm `PageView` and `Lead` fire from the live site.

> One pixel covers **both** Facebook and Instagram ads — you don't need a second one.

---

## 5. Google Ads → get `GOOGLE_ADS_ID` + `ADS_CONV_BOOK`

1. **ads.google.com** → sign in with the business Google account → create account, set currency
   **MAD** and time zone **Morocco**.
2. *Tools → Conversions → New conversion → Website.* Create a conversion named **"Booking"**.
   You'll get a tag ID `AW-XXXXXXXXXX` and a label — combined they look like `AW-1234567890/AbCdEfGh`.
3. Paste the tag ID into `GOOGLE_ADS_ID`, and the full `AW-…/label` into `ADS_CONV_BOOK`. Redeploy.
4. *(Later, optional)* to fire the conversion on a real booking, call `window.aemConversion(window.AEM_TRACKING.ADS_CONV_BOOK)` from the booking-confirmation handler. The helper already exists.

---

## 6. ⚠️ One real bug to fix: the share image

The Open Graph / structured-data image points to:

```
https://autoecole-marrakech.com/assets/images/fleet-hero.jpg
```

But the site is a **single `index.html`** with images baked in as data-URIs — that `/assets/…`
path doesn't exist, so **link previews (WhatsApp, Facebook, Google) will show no image.**

**Fix (5 min):** export one good 1200×630px photo of your fleet/storefront, commit it to the repo
as `assets/images/fleet-hero.jpg` (create the folder), and redeploy. The meta tags already point
at it — once the file exists, previews light up. Ping me and I'll wire the exact path/dimensions.

---

## 7. Content — captions ready to paste (FR + AR)

### Profile bios / descriptions

**Google Business description (FR):**
> Auto-école agréée au cœur de Marrakech. Formation complète au permis de conduire — code de la
> route et conduite — pour toutes catégories : Permis B (voiture), A (moto), C (poids lourd) et D
> (bus). Réussite garantie, moniteurs agréés bilingues FR/AR, voitures récentes à double
> commande. Horaires flexibles, facilités de paiement. Plus de 20 ans d'expérience.

**Instagram/Facebook bio (short):**
> 🚗 Auto-école agréée · Marrakech
> ✅ Permis garanti — B · A · C · D + Code
> 👨‍🏫 Moniteurs bilingues FR/AR
> 📞 WhatsApp +212 664 17 27 00
> 📍 Lotissement Cinco, Marrakech

**Arabic bio (عربية):**
> 🚗 مدرسة تعليم السياقة معتمدة · مراكش
> ✅ نجاح مضمون — رخصة B · A · C · D + الكود
> 👨‍🏫 مدربون معتمدون (عربية/فرنسية)
> 📞 واتساب ‎+212 664 17 27 00
> 📍 تجزئة سينكو، مراكش

---

## 8. 90-day content calendar (rolling — refresh each quarter)

Post **3×/week** (Mon / Wed / Sat). This is a *repeatable weekly formula* plus a full first-month
of specific captions. After month 1, reuse the formula with fresh photos — that's how real
local pages run. Don't try to schedule literally years ahead; algorithms and offers change.

### The weekly formula
- **Monday — Proof:** a student who just passed (photo/story + congrats). Builds trust.
- **Wednesday — Educational:** one code-de-la-route tip or a common test mistake. Saves & shares.
- **Saturday — Offer/CTA:** a package, a promo, "places limitées ce mois", book-via-WhatsApp.

### Month 1 — ready captions

**Week 1**
- *Mon:* "Bravo à Yassine 🎉 permis B obtenu du premier coup ! Prêt(e) à être le/la prochain(e) ? 📲 WhatsApp +212 664 17 27 00 #AutoEcoleMarrakech #PermisMarrakech"
  - 🇲🇦 "مبروك ياسين 🎉 حصل على رخصة B من أول محاولة! بغيتي تكون التالي؟ 📲 واتساب"
- *Wed:* "🚦 Astuce code : au feu orange, on s'arrête si on peut le faire en sécurité — on ne 'passe' pas. Une erreur classique à l'examen. #CodeDeLaRoute"
- *Sat:* "📢 Nouvelle session code + conduite ce mois-ci. Places limitées. Réservez sur WhatsApp 👉 +212 664 17 27 00. Facilités de paiement disponibles. 🚗"

**Week 2**
- *Mon:* "Encore une réussite ! 👏 Nos moniteurs vous accompagnent jusqu'à l'obtention — réussite garantie. 📍 Lotissement Cinco, Marrakech."
- *Wed:* "🅿️ Le créneau vous stresse ? 3 repères simples changent tout. On vous montre en cours. #ConduiteMarrakech"
- *Sat:* "Permis moto 🏍️ (A1/A2/A) : formez-vous avec des moniteurs agréés sur moto-école. Infos & tarifs en WhatsApp."

**Week 3**
- *Mon:* "Témoignage ⭐⭐⭐⭐⭐ : 'Moniteurs patients, voitures récentes, j'ai eu mon permis sans stress.' Merci ! Laissez-nous un avis Google 🙏"
- *Wed:* "🚗 Double commande = sécurité totale pour débuter. Toutes nos voitures en sont équipées."
- *Sat:* "🎓 Étudiant(e) ? Horaires flexibles lun–sam pour s'adapter à vos cours. Réservez votre 1ère heure 👉 WhatsApp."

**Week 4**
- *Mon:* "Objectif permis atteint pour Salma 🎉 À quand le vôtre ? Places pour la session code disponibles."
- *Wed:* "🚦 Priorité à droite : le piège n°1 de l'examen. On révise ça ensemble en code."
- *Sat:* "Permis poids lourd (C) 🚚 et bus (D) : lancez votre carrière pro. Formation agréée à Marrakech. Détails en WhatsApp."

> **Months 2–3:** repeat the Mon/Wed/Sat formula. Rotate topics: parking, roundabouts, night
> driving, highway, moto tips, pro permits (C/D), payment-plan reminders, seasonal ("réussissez
> avant la rentrée"). Always end with the WhatsApp CTA.

### Scheduling tool (free)
Use **Meta Business Suite → Planner** to schedule Facebook + Instagram posts together, up to
~exceeding a month out. For TikTok, schedule in TikTok Studio. There is no legitimate tool that
schedules *years* ahead — plan one quarter, set a calendar reminder to refresh.

---

## 9. Cheap ad campaign spec (start ~30–50 MAD/day)

Run **one** simple, cheap campaign on each platform. Local intent + a phone/WhatsApp CTA is what
converts for a driving school — you don't need fancy creative.

### A) Meta (Facebook + Instagram) — best for awareness + WhatsApp leads
- **Objective:** *Leads* (or *Engagement → WhatsApp* to send clicks straight to chat).
- **Budget:** start **30 MAD/day** (~300 MAD ≈ €28 to test over 10 days).
- **Location:** Marrakech + **10 km radius**.
- **Age:** 18–35 (permit B core). Add 18–45 for pro permits (C/D).
- **Language:** French, Arabic.
- **Placements:** Automatic (let Meta optimize Feed/Stories/Reels).
- **Creative:** 1 short vertical video of a lesson + 2 photos. Headline: *"Votre permis, garanti
  — Auto École Marrakech."* CTA button: **WhatsApp** / **Send Message**.
- **Optimize for:** conversations / leads. Let it run 3–4 days before judging (learning phase).

### B) Google Ads — best for high-intent "ready to enroll" searches
- **Campaign type:** *Search*.
- **Budget:** **30–40 MAD/day**.
- **Keywords (exact/phrase):** `auto école marrakech`, `permis de conduire marrakech`,
  `code de la route marrakech`, `auto ecole agréée marrakech`, `permis moto marrakech`.
- **Negative keywords:** `gratuit`, `emploi`, `recrutement`, `pdf` (filters non-buyers).
- **Ad copy:**
  - Headline 1: *Auto École Agréée à Marrakech*
  - Headline 2: *Permis Garanti — Code & Conduite*
  - Headline 3: *Moniteurs Bilingues FR/AR*
  - Description: *Réussite garantie, voitures à double commande, facilités de paiement. Réservez sur WhatsApp.*
- **Extensions:** Call extension (**+212 664 17 27 00**), Location extension (link Google
  Business), Sitelinks (Permis B, Moto, Code, Poids lourd).
- **Conversion:** track the "Booking" conversion you set up in §5.

### C) (Optional) TikTok — cheapest reach for the 18–24 crowd
- Post organic Reels-style clips first (free). Only boost a video once one performs well.

### Budget discipline
- Total test budget ~**60–90 MAD/day** across Meta + Google = ~**1,800–2,700 MAD/month**.
- Give it **2 weeks** before scaling. Pour budget into whichever channel produces the cheapest
  WhatsApp lead — check GA4 + Meta Events Manager to compare.

---

## 10. Weekly 15-minute routine (once live)

- **Mon:** post proof story + reply to all DMs/comments within a few hours.
- **Wed:** post the tip + ask 1 recent graduate for a Google review.
- **Sat:** post the offer + check ad spend vs. leads; pause any ad set with 0 leads after 4 days.
- **Monthly:** refresh the content formula, add 5 new Google Business photos, report on
  cost-per-lead.

---

## Appendix — placeholder → value cheat sheet

| Placeholder in `index.html` | Real value looks like | Where to get it |
|---|---|---|
| `GA4_ID` | `G-ABCD1234EF` | Google Analytics → Data stream |
| `GOOGLE_ADS_ID` | `AW-1234567890` | Google Ads → Conversions tag |
| `ADS_CONV_BOOK` | `AW-1234567890/AbCdEfGh` | Google Ads → conversion label |
| `META_PIXEL_ID` | `123456789012345` | Meta Events Manager → Pixel |
| JSON-LD `sameAs` FB/IG | your real profile URLs | after §4 |
| `contact@autoecole-marrakech.com` | your real inbox | set up email or change it |
| `assets/images/fleet-hero.jpg` | a real 1200×630 photo | §6 — must add the file |

*Give me any of these values (or the go-ahead on the share-image fix) and I'll wire them into
`index.html` for you in one pass.*
