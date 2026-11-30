# Retningslinjer for Nils sin samfunnsbok (Samfunnskunnskap Vg2)

## Lokale fakta (Skien, Telemark og Hjalmar Johansen vgs)
- **Hjalmar Johansen vgs** er én fylkeskommunal skole (Telemark fylkeskommune). *Klosterskogen* er ikke lenger en del av skolen, og ikke bruk «avd. Fritidsparken».
- Skolen er samlokalisert med **Skien Fritidspark**, som eies og drives av **Skien kommune**.
- Utdanningsprogrammene ved Hjalmar Johansen vgs er: **Medier og kommunikasjon** (studieforberedende), **Idrettsfag** (studieforberedende) og **Restaurant- og matfag** (yrkesfag).

## Bilder og opphavsrett
- Bruk kun bilder med verifisert åpen lisens: **Wikimedia Commons** (CC0, CC BY, CC BY-SA – best for lokale/norske motiver fra Skien, Porsgrunn, Telemark og Stortinget), **Unsplash** (`unsplash.com` – fritt under Unsplash-lisensen for generelle tema- og stemningsbilder), eller egne/brukergenererte bilder. Legg alltid inn korrekt fotograf- og lisenskreditering i `<figcaption>`.
- **Unngå beskjæring (cropping):** Ikke bruk `max-h-[...]` kombinert med `object-cover` på stående bilder eller infografikkbilder. Bruk `max-h-[500px] w-auto max-w-full mx-auto` på stående bilder og `w-full h-auto` på liggende bilder.

## Infografikk, SVG og ordliste
- Inline SVG-infografikk skal bruke sidens CSS-variabler (`var(--nordic-*)`) for automatisk støtte i lys modus, mørk modus og `@media print`.
- Hver infografikk skal kobles direkte sammen med forklaringen sin i samme `<figure>`-kort.
- Ordlisteskriptet (`wrapTerms`) må alltid ekskludere `SVG`/`svg`-elementer slik at tekst inni SVG-er ikke ødelegges.

## Navigasjon, portal og Git
- `index.html` bruker ren forside (`#velkommen`) styrt av `CHAPTER_VIEWS`-ruteren (ikke automatisk skrolling videre til kapitler).
- Lenken til fagportalen (`📚 Fagportal ↗`) skal alltid peke til `https://nilsnaas.github.io/Startside/` og fungere i både lys og mørk modus.
- Repo: `https://github.com/nilsnaas/Samfunnsbok.git` (branch `main`).
