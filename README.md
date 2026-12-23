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

## Licentie en rechten

De code is open source onder de [MIT-licentie](LICENSE). Je mag die gebruiken, aanpassen en verspreiden.

Albumhoezen vallen niet onder die licentie. Ze zijn auteursrechtelijk beschermd en de rechten liggen bij de platenlabels, ontwerpers en fotografen. Daarom staan ze niet in deze repo: de kijkversie toont eigen zeefdrukhoesjes, die `index.html` zelf tekent. Die vallen wel onder de MIT-licentie.
