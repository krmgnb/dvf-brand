# Logo Usage — De Videofabriek

## Varianten

| Variant | Wanneer | Folder |
|---|---|---|
| **Primary** | Standaard gebruik. Website, business cards, presentaties, e-mail signature. | [`primary/`](primary/) |
| **Secondary** | Alternatieve compositie. Voor liggende ruimtes waar primary niet past. | [`secondary/`](secondary/) |
| **Mark** | Alleen icon (geen woordmerk). Favicon, app-icon, social-avatar, watermerk. | [`mark/`](mark/) |

## Kleurvarianten (per variant)

Elke variant bestaat in 4 kleurversies:

| Bestandsnaam | Wanneer |
|---|---|
| `*_deepblue.*` | Logo op cream of witte achtergrond. **Default.** |
| `*_cream.*` | Logo op deep-blue of dark achtergrond. |
| `*_lightblue.*` | Subtiele accenten, gradients, secundaire posities. Niet als hoofd-logo. |
| `*_strategicblack.*` | Print zonder kleur, document-headers, fax/scan-compatibel. |

## Formaten

| Formaat | Wanneer |
|---|---|
| **SVG** | Web, Framer, Figma, alles digitaal. **Default keuze.** |
| **PDF** | Drukwerk, professionele print, business cards. |
| **PNG** | Slack, Notion, plekken die geen SVG aankunnen. Transparante bg. |
| **JPG** | Alleen wanneer transparency niet mag (fallback). |

## Clear-space

Minimum vrije ruimte rond logo = **hoogte van de "D" in het woordmerk** aan alle 4 kanten. Geen tekst, geen visuals, geen rand binnen die zone.

## Min-size

| Variant | Web | Print |
|---|---|---|
| Primary | 120px breed | 25mm breed |
| Secondary | 100px breed | 20mm breed |
| Mark | 24px (favicon: 16px) | 8mm |

Onder deze grenzen → leesbaarheid van het woordmerk valt weg.

## Verboden

- **Niet roteren** — logo staat altijd horizontaal recht
- **Niet uitrekken** — bewaar aspect-ratio (gebruik SVG, niet bitmap-resize)
- **Niet inkleuren buiten de 4 officiële kleuren** — geen gradients op het logo
- **Niet op drukke foto-achtergrond** zonder solid-color underlay
- **Niet als tekst-element in een zin gebruiken** — logo is geen woord

## Beslis-shortcut

> Web of digitaal, op cream bg → `primary/svg/Primairelogo_deepblue.svg`
> Web of digitaal, op deep-blue hero → `primary/svg/Primairelogo_cream.svg`
> Favicon → `mark/svg/Logomark_deepblue.svg`
> Print B&W → `primary/pdf/Primairelogo_strategicblack.pdf`
