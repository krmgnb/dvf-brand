---
date: 2026-05-18
tags: [dvf, brand, design-system, self]
---

# De Videofabriek — Brand Kit

> **Source of truth.** Studio Zipporah brandbook (dec 2025) + live website **devideofabriek.nl** (Framer, scrape 2026-05-18).
> Volledige inhoud staat in deze folder: zie [`README.md`](README.md), [`colors.md`](colors.md), [`typography.md`](typography.md), [`brand-voice.md`](brand-voice.md), [`logos/`](logos/), [`logos/usage.md`](logos/usage.md), [`fonts/README.md`](fonts/README.md).

> Deze file = compacte interface zodat `/brand-sync DVF` ermee kan werken (root-niveau `BRAND.md` + `tokens.css` + `tokens.json` + `preview.html`).

## Kern

- **Naam:** De Videofabriek (afkorting **DVF**)
- **Tagline:** Videoproductie voor ambitieuze merken
- **Sub:** Van concept tot publicatie. Wij maken video's die mensen raken en merken laten groeien.
- **Type:** Videoproductie bureau in Rotterdam
- **Founder:** Kerem Günbulut
- **Site:** [devideofabriek.nl](https://www.devideofabriek.nl) (Framer-built)

## Kleuren (4-kleurenpalet)

| Token | Hex | Rol |
|-------|-----|-----|
| `deep-blue` | `#263A9A` | Primaire merkkleur — logo, CTA's, accenten op cream |
| `cream` | `#F0EBE5` | Primaire achtergrond — warmte, ruimte, premium |
| `light-blue` | `#98B4DF` | Accent — gradients, subtiele overlays, hover-states |
| `black` | `#030303` | Body-tekst op cream (NIET pure `#000`) |

**Verboden:**
- Geen pure white (`#FFFFFF`) — altijd cream
- Geen pure black — altijd `#030303`
- Geen deep-blue tekst op light-blue bg

Volledige regels: [`colors.md`](colors.md).

## Typografie

| Rol | Font | Weights |
|-----|------|---------|
| Display / Titels | **Area Extended** | 700-900 (Bold-Black) — Pangram Pangram commercial license |
| Body / Captions | **Inter** | 400-700 — Google Fonts free |

Display-regel: **alleen voor titels**, minimum weight 700, tracking tight (-0.02 tot -0.04em), line-height 0.95-1.05. Volledig: [`typography.md`](typography.md).

**Font-licentie:** Area Extended is commercieel — file niet in repo, zie [`fonts/README.md`](fonts/README.md) voor licentie/alternatieven.

## Diensten (5)

1. **Brandfilms** — verhaal achter het merk, sterke beelden + heldere boodschap
2. **Advertenties** — korte scherpe converterende video's, hook in eerste 2 sec
3. **Podcasts** — volledige productie van opname tot eindproduct
4. **Social video's** — Instagram/TikTok/LinkedIn scroll-stoppers
5. **Editing** — van ruwe beelden tot strak eindproduct (kleur + sound + edit)

## Merkverhaal

Geboren uit liefde voor film. Kerem combineert filmische storytelling met bedrijfsdoelen. DVF kiest niet voor vluchtige hype, maar voor de rode draad.

> "Wij maken geen standaard content, wij regisseren en produceren strategische verhalen."

## Golden Circle

- **WHY** — Elk bedrijf verdient het om gezien en gehoord te worden via een samenhangend verhaal dat inspireert en resultaat oplevert.
- **HOW** — Creatieve verbeelding + strategisch inzicht. Elk detail doordacht, elke scène betekenisvol.
- **WHAT** — Brandfilms, podcasts, advertenties, social video's in docu-film stijl.

## Merkwaarden

1. **Storytelling** — verhalen die blijven hangen
2. **Partner** — naast de klant, niet tegenover
3. **Persoonlijk** — gezien en gehoord voelen
4. **Detail** — elk element klopt

## Klanten op site

Kameo · Alles is Mindset · BlueTrail · Baseline · Politieacademie · Next Level Human

## Reviews

★★★★★ Google Reviews — Djack Littel · Myrthe Waalewijn · Julia Jannink · Mark Heij

## Tone of voice (samenvatting)

Volledige regels: [`brand-voice.md`](brand-voice.md).

- Nederlands, je-vorm casual professional
- Filmisch + strategisch — geen vluchtige hype
- Persoonlijk + warm — Kerem-vibe leidend
- Bewijs door werk, niet door claims

## Bestanden

```
dvf-brand/
├── BRAND.md            ← deze interface-file
├── README.md           ← origineel overview
├── tokens.css          ← root-niveau wrapper (CSS custom properties + @font-face)
├── tokens.json         ← machine-leesbaar (combineert tokens/colors.json + typography + ToV)
├── preview.html        ← visuele check
├── tokens/
│   ├── colors.css      ← origineel kleur-tokens
│   └── colors.json     ← origineel JSON
├── logos/
│   ├── primary/        ← jpg/pdf/png/svg
│   ├── secondary/
│   ├── mark/
│   └── usage.md
├── fonts/README.md     ← licentie + waar te krijgen
├── colors.md
├── typography.md
└── brand-voice.md
```

## Open items

- [ ] Site-favicon `PAnSZc4Rew9Y1I6yoJO84bzaqw.png` (32×32) extraheren als deel van mark-variants?
- [ ] Pricing-menukaart 2026 visualisatie matchen met brand (zie [[project_pricing_menukaart]])
- [ ] Brandbook PDF mirror naar `Joy/Branding Assets De Videofabriek/Brandbook/` checken voor versie-aligned

---
*Gerelateerd: [[project_dvf_figma_brandbook]], [[project]], [[MEMORY]]*
