# DVF Brand

Single source of truth voor het merk **De Videofabriek**. Logos, kleuren, typografie, brand voice en design-rules op één plek — zodat crew, klanten en design-AI altijd dezelfde versie zien.

## Wat staat hier

- [`brand-voice.md`](brand-voice.md) — tone of voice, schrijfregels, do/don't
- [`colors.md`](colors.md) — kleurpalet + tokens
- [`typography.md`](typography.md) — Area Extended (display) + Inter (body)
- [`logos/`](logos/) — primary, secondary, mark in SVG/PDF/PNG/JPG (4 kleurvariant)
- [`logos/usage.md`](logos/usage.md) — wanneer welke variant, clear-space, min-size
- [`tokens/`](tokens/) — `colors.css` en `colors.json` voor codegebruik
- [`fonts/README.md`](fonts/README.md) — fonts staan **niet** in deze repo (licenties), wel waar te krijgen

## Kleuren, fonts, bedrijfsinfo

Source of truth = [`BRAND.md`](BRAND.md) — kleurpalet (deep-blue/cream/light-blue/black), typografie (Area Extended + Inter) en bedrijfsgegevens staan daar. Deze README is alleen een index; dupliceer de waarden hier niet.

## Updates / sync

Push naar `main` = canon. De volledige brand-sync-pipeline (Drive + R2 CDN + symlinks + Notion + completeness) staat in [`CLAUDE.md`](../CLAUDE.md) (sectie "Brand-pipeline"). Major brand-updates committen met `BREAKING:` prefix zodat crew en Claude weten dat re-link/re-sync nodig is.
