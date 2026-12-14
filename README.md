# EPAdossier API-documentatie

De documentatie van de API's van EPAdossier, gebouwd met [Mintlify](https://mintlify.com). Hij staat op https://epadossier.nl/api-documentatie.

- **Organisatie-API** (`/api/org/v1`), het eerste tabblad: voor kantoren die zelf met EPAdossier werken. De introductie is `index.mdx` (de startpagina), de rest staat in `organisatie-api/`, met de referentie in `organisatie-api/openapi.yaml`.
- **Klant-API** (`/api/v1`): voor klanten en samenwerkingspartners van een kantoor. De introductie is `klant-api.mdx`, de andere pagina's staan in de hoofdmap, de referentie in `openapi.yaml`.
- `docs.json`: navigatie (een tabblad per API), kleuren en logo.

Een push naar `main` zet de site online.

## Lokaal bekijken

```bash
npx mint@latest dev
```

Controleer voor een push:

```bash
npx mint@latest validate
npx mint@latest broken-links
```
