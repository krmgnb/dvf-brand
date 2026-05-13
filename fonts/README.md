# Fonts

Font-bestanden staan **niet** in deze repo. Reden: Area Extended is een commerciële font van Pangram Pangram met betaalde licentie — distributie via git zou de licentie schenden.

## Display: Area Extended

- **Maker:** [Pangram Pangram](https://pangrampangram.com/)
- **Licentie kopen:** [pangrampangram.com/products/area](https://pangrampangram.com/products/area) (productpagina kan wijzigen)
- **Welke weights:** Extended Bold (700) t/m Extended Black (900). Italic-cuts voor zeldzame nadruk.
- **Adobe Fonts:** alternatief via [Adobe Fonts](https://fonts.adobe.com/) als je Creative Cloud-abonnement loopt — zoek op "Area Variable"

## Body: Inter

- **Maker:** Rasmus Andersson
- **Licentie:** SIL Open Font License 1.1 (gratis, commercieel gebruik toegestaan)
- **Download:** [rsms.me/inter](https://rsms.me/inter/) of [Google Fonts](https://fonts.google.com/specimen/Inter)
- **Web-embed:**
  ```html
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
  ```

## Voor crew / freelancers

Vraag bij Kerem om de Area Extended-files (lokaal beschikbaar via DVF Drive) als je legitiem aan een DVF-project werkt. Distribueer ze niet verder.

## Voor design-AI tools (Claude Design, Figma Make, etc.)

Upload de .otf-bestanden direct in de tool's upload-flow (worden lokaal verwerkt). Niet via deze repo.

## Embed-checklist

- [ ] Inter ingeladen via Google Fonts of `@font-face`
- [ ] Area Extended ingeladen via `@font-face` (na licentie-check)
- [ ] `font-display: swap` aan voor performance
- [ ] Fallback-stack: `font-family: 'Area Extended', 'Inter', system-ui, sans-serif;`
