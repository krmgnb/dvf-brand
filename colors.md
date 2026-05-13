# Colors — De Videofabriek

## Palette

| Naam | Hex | RGB | Gebruik |
|---|---|---|---|
| **Deep blue** | `#263A9A` | `38, 58, 154` | Primaire merkkleur. Logo, CTA's, accenten op cream-bg. |
| **Cream** | `#F0EBE5` | `240, 235, 229` | Primaire achtergrond. Warmte, ruimte, premium gevoel. |
| **Light blue** | `#98B4DF` | `152, 180, 223` | Accent. Gradients, subtiele overlays, hover-states. |
| **Strategic black** | `#030303` | `3, 3, 3` | Body-tekst op cream. Niet pure `#000` (te koud). |

## Combinaties

| Bg | Voorgrond | Wanneer |
|---|---|---|
| Cream `#F0EBE5` | Strategic black `#030303` | Standaard body-tekst. Default site-stijl. |
| Cream `#F0EBE5` | Deep blue `#263A9A` | Headlines, CTA-tekst. |
| Deep blue `#263A9A` | Cream `#F0EBE5` | Hero-secties, omkering voor accent. |
| Strategic black `#030303` | Cream `#F0EBE5` | Footer, dark-sections. |

## Verboden

- **Geen pure white (`#FFFFFF`)** — altijd cream gebruiken
- **Geen pure black (`#000000`)** — altijd strategic black
- **Geen contrast deep-blue tekst op light-blue bg** — onleesbaar
- **Geen gradients zonder Area-titel ernaast** — gradient + body-tekst voelt goedkoop

## Tokens

Voor code: zie [`tokens/colors.css`](tokens/colors.css) en [`tokens/colors.json`](tokens/colors.json).

```css
:root {
  --dvf-deep-blue: #263A9A;
  --dvf-cream: #F0EBE5;
  --dvf-light-blue: #98B4DF;
  --dvf-black: #030303;
}
```
