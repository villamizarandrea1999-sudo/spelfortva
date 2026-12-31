# spelfortva.com – project brief

## What this site is
A Swedish article site (magazine/blog) about games for two players: board games, card games,
console/PC co-op and mobile games. Language: Swedish (sv-SE). Market: Sweden.
Business goal: rank in Google Sweden, then sell guest posts and earn affiliate commissions
from Swedish game shops.

## Search intent (Ahrefs, Google Sweden, Nov 2026)
- Main keyword: "spel för två" – 1.0K/month, KD 0, informational + commercial.
- Parent topic: "sällskapsspel för två" (500/month).
- Google's top 10 is almost all shops showing products. Users want help choosing games for
  two. Our articles fill that gap: compare games, say who each game suits, help the reader decide.

## How the site works (do not break)
- Static site on GitHub Pages, built by `build.py` (Python + markdown). Custom domain
  spelfortva.com, HTTPS enforced.
- Articles: `content/posts/*.md` with front matter: title, description (max 155 chars),
  date (YYYY-MM-DD), category, sponsored (true/false), image (optional Unsplash id or URL).
- Pages: `content/pages/*.md` (give them a `date` – used for sitemap lastmod).
- Homepage intro: `content/home.md` (shown at the bottom of the homepage).
- Category intros: `content/categories/<slug>.md` (title = H1, description = meta).
- FAQ sections titled "Vanliga frågor …" with H3 questions automatically get FAQPage JSON-LD
  (first paragraph after each H3 = answer).
- Rewritten articles: add `updated: YYYY-MM-DD` (shown on page, sitemap lastmod, dateModified).
- Page titles get " | Spel för två" only if the total stays ≤ 60 characters; build warns on longer titles.
- Game boxes in articles: a `:::spel` … `:::` block with namn, spelare, speltid, alder,
  passar, omdome, lank (affiliate link; `TODO` keeps the "Se pris" button inactive).
- Articles with 4+ H2 headings get an automatic table of contents.
- Every article has its own `image:` (Unsplash photo id, free licence – never Unsplash+) + `image_alt:` (Swedish). No two articles share a photo; pick one that shows the article's actual topic.
- Optional front matter: `h1` (H1 differs from the title tag), `crumb` (short breadcrumb name),
  `game: <slug>` (embeds `static/games/<slug>.js` at the top; its CSS is inlined), `hero` + `hero_alt`.
- Sänka skepp (/sanka-skepp/): vanilla JS game. Engine + AI are DOM-free (testable in Node via
  `module.exports`). GA events (game_start, game_end, share_click) fire only if `window.gtag` exists
  AND `window.spftAnalyticsConsent === true` – set that from a future cookie banner.
- Sidebar "Populära guider" = `POPULAR` list in build.py; link text = each article's `crumb` (keep it equal to its main keyword).
  The julklapp guide is added there and on the homepage 1 Nov–24 Dec (`jul_season()`).
- Empty categories are hidden from the menu, sidebar and sitemap (page exists, noindex).
- Contact forms disabled until Formspree ID and e-mail are provided – set contact_form_enabled: true and replace DIN-FORM-ID (both in `SITE` in build.py; pages use `[[form]]…[[/form]]` / `[[noform]]…[[/noform]]` and `{formspree_id}`).
- GA4: set `SITE["ga_id"]` in build.py; while it is `G-XXXXXXX` no tag is loaded.
- `python build.py` → `dist/`. Pushing to main triggers GitHub Actions (build + deploy).
- Future-dated articles publish automatically on their date (daily rebuild).
- Write years as `{år}` in titles, h1, headings and text (e.g. "(… {år})"): the build replaces it with the current year, so the daily rebuild switches to the new year on 1 January. Exception: the julklapp meta ("Julklappstips 2026") – update it by hand each November.
- `sponsored: true` adds a "Samarbete" notice and rel="sponsored" to external links.
- Preview locally with `python -m http.server 8000 --directory dist` (root-relative links
  do not work from file://).

## Categories (slug: name)
bradspel: Brädspel & kortspel · konsol: Konsol & PC · mobil: Mobil & online ·
par: För par · guider: Guider · nyheter: Nyheter

## Writing guidelines for every article
- Swedish, natural and friendly, for real people (no keyword stuffing).
- Main keyword in the title, the first paragraph, one H2 and the meta description.
- Structure: short intro answering the search right away, then H2/H3 sections,
  a "Så väljer ni" section, and an FAQ with 3–5 questions.
- Length: main guides 2,000–3,000 words; reviews 800–1,200; other articles 800–1,500.
- Only state facts you are sure of (player count, play time, age). Never invent prices,
  release dates or quotes. If unsure, leave it out or mark it TODO.
- Link internally: every article links to the main guide `/spel-for-tva/` and to 1–3 related
  articles. Never link to articles that don't exist yet.
- No casino, betting, loans or adult content – ever.

## One keyword per URL (Search Console review, 2 Dec 2026)
- Homepage: brand/magazine only. Never target "spel för två" in its title, H1 or meta.
- /spel-for-tva/: spel för två, spel för två personer, spel för 2.
- /sallskapsspel-for-tva/: sällskapsspel för två. Link to it with that anchor.
- /sallskapsspel-for-vuxna/: sällskapsspel vuxna, roliga spel för vuxna, brädspel för vuxna.
- /familjespel/: familjespel, sällskapsspel familj, roliga familjespel.
- /sallskapsspel-barn/: sällskapsspel barn, roliga spel för barn, kortspel för barn, brädspel för barn. Age sections (3–4, 5–6, 7–8, 9–10 år) will later link out to own age pages.
- /sallskapsspel-barn-6-ar/: sällskapsspel barn 6 år, spel 6 åring, spel barn 6 år (first age page; /sallskapsspel-barn/ 5–6 section links to it).
- /kortspel-for-tva/#regler-for-kortspel-steg-for-steg: rules hub – add every new rules page to this list.
- /stress-kortspel/: stress kortspel, kortspel stress, stress regler. /500-kortspel/: 500 kortspel, kortspel 500, 500 regler.
- /tarningsspel/: tärningsspel, tärningsspel 10000, populära tärningsspel, tärningsspel bluff (10000 section has its own anchor; a separate 10000 page later would cannibalize – expand the section instead).
- /rummy-kortspel/: rummy kortspel. /kasino-kortspel/: kasino/casino kortspel. /canasta-kortspel/: canasta kortspel. /kille-kortspel/: kille kortspel (killelek, played with lives – never money).
- /chicago-kortspel/: chicago kortspel, chicago regler, chicago poäng (/kortspel-for-tva/ keeps only a short Chicago summary).
- /yatzy-regler/: yatzy regler, yatzy bonus, maxi yatzy, yatzy poäng, yatzy protokoll (/tarningsspel/ keeps a 3–4 sentence Yatzy summary; no separate Maxi Yatzy page).
- /kortspel-for-tre/: kortspel för tre (list page linking to the rules pages).
- /kortspel-for-tva/ keeps short game summaries that link on to the full rules pages – do not expand them into full rules (cannibalization).
- /kortspel-for-tva-korsord/: kortspel för två korsord (crossword answers only – keep it clearly separate from /kortspel-for-tva/).
- /sanka-skepp/: sänka skepp + spelplan skriva ut/mall/på papper (PDF in static/img).

## Article plan
Done: /spel-for-tva/ (main guide) · /sallskapsspel-for-tva/ ("sällskapsspel för två", secondary "brädspel för två vuxna";
must NOT reuse games from the main guide) · /co-op-spel-ps5/ (12 games) · /julklapp-spel-for-tva/ · /kortspel-for-tva/ (7 classics with rules + 6 modern card games) · /sallskapsspel-for-vuxna/ · /familjespel/ (6 Dec 2026) · /sallskapsspel-barn/ (13 Dec 2026) · /500-kortspel/ + /kortspel-for-tva-korsord/ (26 Dec 2026) · /tarningsspel/, /rummy-kortspel/, /kasino-kortspel/, /canasta-kortspel/, /kille-kortspel/, /kortspel-for-tre/ (27 Dec 2026) · /sallskapsspel-barn-6-ar/ (28 Dec 2026) · /chicago-kortspel/ + /yatzy-regler/ (31 Dec 2026).
Full briefs for the next articles: `docs/briefs.md`.

Rules-page backlog (Ahrefs, Sweden, Dec 2026 – check rules in several sources first):
kalaha 4.1K / kalaha regler 1.8K · uno regler 3.5K · plump 3.2K · monopol regler 1.3K · skitgubbe regler 1.3K ·
finns i sjön 1.2K · vändtia 1.2K · fia med knuff regler 1.1K · dam kortspel 400 (check intent – may mean the board game) ·
tvåmanswhist 350 · patiens regler 350 · vändåtta 250 · harpan 250.
Already summarized elsewhere (trim the summary to 3–4 sentences + link when the own page is made): Vändtia, Finns i sjön,
Tvåmanswhist (/kortspel-for-tva/), Plump (/kortspel-for-tre/).

Next, in priority order:
1. /spel-for-tva-pa-distans/ | mobil
2. /switch-spel-for-tva/ | konsol
3. /spel-for-par/ (300) | par – clearly non-adult
4. Reviews: 7 Wonders Duel, Patchwork, Jaipur, Codenames Duet, It Takes Two, Split Fiction

Dropped/merged (would cannibalize existing pages): "brädspel för två – topplista" → /sallskapsspel-for-tva/;
"PS5-spel för två" → /co-op-spel-ps5/. Card-game rules pages: allowed again (26 Dec 2026) – /stress-kortspel/ ranks 1–2 for "stress", so it is the model. Only for games with real search volume, and only with rules checked against several sources (describe the most common Swedish version, name the house-rule variants).
Other ideas from the original plan (spel för 2 gratis online, roliga spel för två, spel för två personer)
overlap with the main guide and the distans article – check before writing.

## Workflow rules
- Always run `python build.py` and check it builds without errors.
- Always publish: once the build passes, commit and push to main without waiting for an OK
  (owner's standing instruction, 14 Nov 2026). Then confirm the change on the live site.
- Never publish facts marked [VERIFIERA] / unverified (see the owner's verification rules).
- Keep commits small, with clear messages (write the message to a file and use
  `git commit -F` – PowerShell breaks quotes in `-m`).
