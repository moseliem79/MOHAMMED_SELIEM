# Handover: portfolio reconstruction (pass 1)

## Status
Built, **not yet opened in a browser or validated**. Files: `index.html`, `style.css`, `app.js` (all content lives in the `D` object in `app.js`), plus this note. No external fonts, icon fonts or CDN scripts, so nothing can break on GitHub Pages. Existing `myimage.jpeg` and `Mohammed_Seliem_CV.pdf` are referenced from the repo root as before.

## Source facts used
Career dates and roles follow the master prompt. Case-study facts come from the existing site. Design Asset shows both positions under one employer (Jan 2014 and Jan 2016 starts, both ending Dec 2018). I System shows its three stages in order. Compass Egypt now ends Feb 2009 (the old site ran it to Nov 2013).

## Changes from the old site
- Niyat ends March 2026 (was "Present"). **CDP Implementation for a Telecom Provider (from April 2026) removed from Niyat**; owner unknown.
- Sales Pipeline Development was "ongoing"; capped at March 2026.
- Removed unverifiable stats: "40 projects", "6 sectors". Replaced with counts derivable from the data.
- Removed named testimonials (placeholder `#` links, unverified). Only the 35% error reduction is kept, labelled testimonial-reported.
- Held back Niyat-level claims pending confirmation: 30% engagement increase, 3 enterprise contracts in 6 months, "global cybersecurity partnership".
- Dropped Font Awesome (broken icons: `salesforce`, `digital-tiling`), MathJax and remote Unsplash images.

## Unresolved items
1. **No source material was supplied** for Rawafed projects, the Lending Hub assessment report, Techni projects, Design Asset projects, or I System projects (5 Junior, 15 Senior targets). Nothing was invented. Rawafed shows three solution areas (labelled "Solution area") from the prompt; confirm against proposals.
2. Lending Hub: no date, sector detail or PoC scope available.
3. Digital maturity project: scope is an assessment and roadmap, yet the outcome reads as post-implementation (60% fewer discrepancies). Confirm wording.
4. Confirm figures: 70% satisfaction (Techni), 15% cost reduction (Compass), $150K, $10M, $5M, 85% adoption.
5. Certifications and issuers are unverified.
6. Research stats are as written in the source. PartifyAI 63.6M SAR revenue is synthetic and was left out.

## Not done in pass 1
Real project screenshots or licensed imagery; consistent icon family; Techni, Design Asset and I System project portfolios; Rawafed and Protectt.ai detail; Open Graph image; per-project expandable case studies; browser, responsive, accessibility and contrast testing.

## Next steps
1. Open `index.html` locally, check the console and layout at 360, 768 and 1280 px.
2. Send project records for items in 1 and 2 above; add them as `proj` entries in `app.js`.
3. Add local images under `assets/images/` and an `og:image`.

## Deploy to GitHub Pages
Put the four site files, `myimage.jpeg` and the CV PDF at the repository root. In Settings, then Pages, choose the `main` branch and `/ (root)`. The site appears at `https://<user>.github.io/<repo>/`. All paths are relative.
