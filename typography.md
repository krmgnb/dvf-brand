# Typography — De Videofabriek

## Fonts

| Rol | Font | Weights | Waar te krijgen |
|---|---|---|---|
| **Display / Titels** | Area Extended | 700 (Bold) – 900 (Black) | Pangram Pangram store (commercial license) |
| **Body / Captions** | Inter | 400 (Regular) – 700 (Bold) | [Google Fonts](https://fonts.google.com/specimen/Inter) (free, open source) |

> **Font files staan niet in deze repo** (Area Extended is commerciële Pangram-licentie). Zie [`fonts/README.md`](fonts/README.md) voor licentie + alternatieven.

## Regels

### Display (Area Extended)

- **Alleen voor titels en korte statements** — niet voor body
- **Minimum weight: 700** — lichtere weights mogen niet, te dun voor de extended-cut
- **Sweet spot:** weight 800-900 voor hero-headlines
- **Tracking:** tight (-0.02em tot -0.04em op grote sizes)
- **Line-height:** 0.95-1.05 (compact, geen lucht tussen regels)

### Body (Inter)

- **Weight 400** voor standaard body
- **Weight 500-600** voor subtiele nadruk
- **Weight 700** voor harde nadruk (zelden)
- **Tracking:** default (0)
- **Line-height:** 1.5 voor body, 1.3 voor labels/captions

## Schaal (web)

| Token | Size | Font | Weight | Use |
|---|---|---|---|---|
| `display-xl` | 96-128px | Area Extended | 900 | Hero headline desktop |
| `display-lg` | 72-88px | Area Extended | 800-900 | Section headline desktop |
| `display-md` | 48-56px | Area Extended | 800 | Card-titel, mobile hero |
| `display-sm` | 32-40px | Area Extended | 700 | Sub-section |
| `body-lg` | 20-22px | Inter | 400 | Lead paragraph |
| `body-md` | 16-17px | Inter | 400 | Standaard body |
| `body-sm` | 14px | Inter | 400 | Captions, footnotes |
| `label` | 12-13px | Inter | 500-600 (uppercase) | Eyebrow labels, tags |

## Verboden

- **Geen alleen-Inter** — als er geen Area Extended-element op de pagina staat, voelt DVF niet als DVF
- **Geen Area Extended in body** — onleesbaar onder ~32px
- **Geen italic-weights als default** — alleen voor zeldzame nadruk
- **Geen onderstreping** — gebruik kleur of weight voor nadruk

## Alternatieven (als Area niet beschikbaar is)

Voor kort gebruik (concept, snelle mockup) waar Area-licentie nog niet geregeld is:

- **Big Shoulders Display** (Google Fonts) — extended-cut, weight 700-900
- **Archivo Black** (Google Fonts) — kortere ascender, minder premium

Voor productie: altijd Area Extended terug.
