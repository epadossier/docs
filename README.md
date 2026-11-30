# EPAdossier API-documentatie

De documentatie van de API's van EPAdossier, gebouwd met [Mintlify](https://mintlify.com). Hij staat op https://epadossier.nl/docs.

- **Klant-API** (`/api/v1`): voor klanten en samenwerkingspartners van een kantoor. De handleiding staat in de hoofdmap (`*.mdx`), de referentie in `openapi.yaml`.
- **Organisatie-API** (`/api/org/v1`): voor kantoren die zelf met EPAdossier werken. Alles staat in `organisatie-api/`, met de referentie in `organisatie-api/openapi.yaml`.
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
