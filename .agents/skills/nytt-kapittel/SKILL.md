---
name: nytt-kapittel
description: >-
  Bruk denne ferdigheten når brukeren legger ved kilde-PDF-er og ber om å lage et nytt kapittel
  i Samfunnskunnskap-boken (index.html og kunnskapstre.html).
---

# Lage nytt kapittel i Samfunnsbok

## Steg
1. **Analyser kildene og skriv ny tekst**
   - Les vedlagte kilde-PDF-er og slå sammen stoffet til selvstendig, opphavsrettssikker norsk læreboktekst for Vg2 (LK20) uten å kopiere ordrett.
   - Oppdater med nyeste tall/eksempler (2025/2026) og knytt stoffet konkret til Hjalmar Johansen vgs, Skien/Porsgrunn (Grenland) og Telemark.
2. **Hent åpne bilder og lag infografikk**
   - Finn 2–3 åpne bilder via **Wikimedia Commons** (CC0/CC BY/CC BY-SA, særlig for lokale/norske motiver) eller **Unsplash** (`unsplash.com` for generelle temabilder), last ned og optimaliser med `sips -Z 1600 -s formatOptions 80` til `images/`.
   - Lag 2–3 inline SVG-infografikker med `var(--nordic-*)`-variabler, plassert sammen med forklaringen i samme `<figure>`.
3. **Sett inn kapittelet i `index.html`**
   - Følg malen: `#kapX-intro` (hero + `data-pdf-chapter="kapX"` + kompetansemål), 4 delemner med `Supersammendrag`, `#kapX-sammendrag`, `#kapX-oppgaver` og `#kapX-begrepsbank`.
   - Oppdater venstremenyen (`#chapter-nav`), hurtigkortene i `#velkommen`, `@media print`, `CHAPTER_VIEWS` og `FUTURE_CHAPTERS`.
4. **Oppdater `kunnskapstre.html` og push til GitHub**
   - Legg til kapittelets 4 noder i `NODES`, filter-pill og `firstNodeByChap`.
   - Verifiser seksjons-ID-er og bildefiler, commit og push til `main` på `https://github.com/nilsnaas/Samfunnsbok.git`.
