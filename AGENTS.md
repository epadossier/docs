# AGENTS.md

Regels voor iedereen die deze documentatie wijzigt, mensen en AI-agents.

## Wat dit is

De Mintlify-site met de twee API's van EPAdossier, op https://epadossier.nl/api-documentatie. Houd het verschil in elke pagina duidelijk:

- **Klant-API** (`/api/v1`, `klant-api.mdx` als introductie, de andere pagina's in de hoofdmap en `openapi.yaml`): voor klanten en samenwerkingspartners van een kantoor, met een sleutel die het kantoor voor ze maakt. Schrijf voor de klant of partner, niet voor het kantoor. Code: `apps/web/src/app/api/v1` en `apps/web/src/server/partner-api` in `epadossier/epadossier`.
- **Organisatie-API** (`/api/org/v1`, `index.mdx` als introductie en de map `organisatie-api/`): voor kantoren die zelf met EPAdossier werken, voor hun eigen systemen en tools. Het is het eerste tabblad, en `/docs` opent op zijn introductie, met bovenaan de vergelijking "Welke API heb je nodig?". Een sleutel werkt als een teamlid (de houder), beperkt tot zijn rechten. Code: `apps/web/src/app/api/org/v1` en `apps/web/src/server/org-api`.

- Verandert een route, een veld of een foutcode, werk dan de `openapi.yaml` van die API en de handleiding hier in dezelfde week bij.
- Beschrijf alleen wat de code echt doet. Lees bij twijfel de route na in plaats van te gokken.
- Draai `npx mint@latest validate` en `npx mint@latest broken-links` voor je pusht.

## Taal en stijl

- Nederlands, met "je". Zinnen in zinsvorm, ook koppen: geen Title Case.
- Nooit een em dash (het lange streepje). Gebruik een dubbele punt, komma of een nieuwe zin.
- Veldnamen, codes en paden in `code`. Knoppen en menu's in EPAdossier **vet**.
- Voorbeelden gebruiken verzonnen maar realistische gegevens (Damrak 1, 1012AB), nooit echte klanten.
- De Klant-API staat op `https://epadossier.nl/api/v1`. Voorbeelden en `servers` in `openapi.yaml` gebruiken dat live adres, niet `test.epadossier.nl`. De Organisatie-API noemt live en test.

## Uiterlijk

- Thema `almond` met de kleuren van EPAdossier: `colors` en `background` in `docs.json`, de grijstinten en het kader in `style.css`. Die waarden komen uit de product-tokens (`apps/web/src/styles/globals.css` in `epadossier/epadossier`); pas ze daar en hier samen aan.
- Het lettertype is Satoshi, geladen van de Fontshare-CDN. Zet het lettertypebestand niet in deze repo: de licentie staat publiek verspreiden niet toe.
- Iconen komen uit Lucide, net als in de app.
- Vormen zoals in de app: tekst van 14 tot 15px, hoeken van 8px, dunne randen in de randkleur, kaarten zonder eigen witte achtergrond en het actieve menu-item in teal. Alles staat in `style.css`.
- `navigation.languages` staat op Nederlands, zodat de knoppen van Mintlify zelf Nederlands zijn. De taalkiezer is verborgen zolang er maar één taal is.
