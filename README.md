# platencollecties

De Platenkast: een site waarop Jeroen, Lourens en Duko hun lp's en verlanglijsten delen.

- `index.html`: de hele site, zonder bouwstap of afhankelijkheden.
- `logo.svg` en `deel.png`: het logo en de afbeelding die je ziet als je de link deelt.
- `platen.json`: momentopname van de platen en wensen (23 december 2026).

## Twee versies

De gedeelde versie draait op Claude: https://claude.ai/artifact/QgAKeEDLWZCkLVNKFsKt8Q
Daar kun je platen toevoegen en aanpassen, en ziet iedereen die wijzigingen direct.

Dezelfde `index.html` werkt ook op een gewone webserver of GitHub Pages. Daar is het een kijkversie die `platen.json` leest. Wijzigingen uit de gedeelde versie komen niet vanzelf in dat bestand.

## Lokaal bekijken

    python3 -m http.server

Open daarna http://localhost:8000
