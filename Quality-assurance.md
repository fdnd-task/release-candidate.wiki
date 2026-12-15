# Quality assurance

Tijdens deze sprint zorgen jullie ervoor dat de repository van jullie project op FDND Agency overzichtelijk, compleet en overdraagbaar is. Een nieuw team kan in de volgende fase het project moeiteloos oppakken.

1. [Workflow](#workflow)
2. [Documentatie](#documentatie)
3. [Code/Design](#codedesign)

## Workflow

### Project board
- Zorg dat alle stories correct zijn geprioriteerd, afgerond en gedocumenteerd.
- Markeer alle resterende stories als "Done" of geef een duidelijke status (bijv. "Won't Fix" met uitleg).

M.a.w. er staan geen taken meer open na deze sprint ⚠️

### Branch management
- Zorg dat alle relevante branches worden samengevoegd in de dev branch. 
- Verwijder oude, ongebruikte branches om de repository schoon te houden. Alleen de main en dev blijven staan (dit zijn zogenaamde evergreen branches)
- [Tag je spike branches](https://docs.github.com/en/desktop/managing-commits/managing-tags-in-github-desktop). ❗️ Gooi de branch nog niet weg, is handig voor tijdens het assessment.
 
### Code reviews
- Voer een laatste teamcode-review uit om consistentie, leesbaarheid en kwaliteit te waarborgen.
- Documenteer eventuele uitzonderingen of keuzes in de `CONTRIBUTING.md`.

### Code structuur
- Check of de atomic design structuur goed gehandhaafd is, maak issues waar dat nog niet gedaan is en fix die deze sprint. Aan het eind is het zo netjes mogelijk. 

### Deployment
Zorg dat de toepassing live staat op een platform zoals Netlify, Vercel, of een eigen server (FDND Netlify). Test de live versie grondig en zorg dat deze overeenkomt met de verwachtingen van de opdrachtgever.

## Documentatie

Een goede documentatie is cruciaal voor de overdraagbaarheid van het project. Controleer en/of maak de volgende onderdelen:

- [About sectie](#about-sectie)
- [README.md](#readmemd)
- [CONTRIBUTING.md](#contributingmd)
- [HANDOVER.md](#handovermd)
- [Technische documentatie](#technische-documentatie)

### About sectie

Dit is de about section in Github:

<img width="600" height="604" alt="" src="https://github.com/user-attachments/assets/984a20d0-4e58-447f-87bc-85c7bc1f03b5" />

   - Zorg voor een korte beschrijving van het project.
   - Zorg voor een link naar de live site.

### README.md
- Een duidelijke beschrijving van het project.
- Gebruikte technieken (Tip: [shields](https://shields.io/))
- Installatie-instructies.
- Gebruikershandleiding.
- Link naar de live versie (indien beschikbaar).
- Voeg links naar gerelateerde documentatie (bijv. `CONTRIBUTING.md`, `HANDOVER.md` en technische documentatie) toe 
- **Teamleden:** Voeg de namen van de huidige teamleden en hun rol toe, en link naar de GitHub profiles van de teamleden ⚠️ 
- En wat je zelf belangrijk acht om in de `README.md` op te nemen.

### CONTRIBUTING.md
Check of `CONTRIBUTING.md` up to date is en de onderstaande richtlijnen bevat:
- Hoe worden nieuwe branches aangemaakt (bijv. `feature/[naam]`).
- Hoe worden commits gemaakt (bijv. “Gebruik duidelijke commitberichten in de vorm van: [type]: [beschrijving]”).
- Hoe worden pull requests aangemaakt en gereviewd.
- Code conventies
- Definitions of ready & done
- En de afspraken die jullie hebben gemaakt rondom het werken aan dit project

### HANDOVER.md
Schrijf een korte samenvatting in de repository genaamd `HANDOVER.md`. Hierin introduceren jullie het project aan de volgende groep:
- Wat is de huidige status van het project?
- Wat is de scope van dit project?
- Wat zijn de belangrijkste features die al werken?
- Wat zijn de grootste aandachtspunten of uitdagingen?
- Wat wordt aangeraden als eerste stap voor het volgende team?
- Wat is de prioritering van de opdrachtgever?
- Gemaakte afspraken met de opdrachtgever?

### Technische documentatie
Voeg een aparte map `docs/` toe voor technische documentatie:
- Uitleg over hoe de code is gestructureerd.
- Datamodel (tip: [mermaid](https://mermaid.live/edit))
- Beschrijving van belangrijke componenten en hoe ze werken.
- Configuratie van het CMS: Welke contenttypes zijn er, hoe zijn ze ingesteld, en hoe werkt de koppeling met de front-end?
- Eventuele API-documentatie als er externe API’s worden gebruikt.
- ❗️❗️ Zorg voor een goede example.env en draag bestaande variables over via een bericht aan Joost (dit is essenstieel!) 

## CODE/DESIGN

### Code kwaliteit:
- Zorg dat de code voldoet aan de afgesproken [code conventies](https://docs.fdnd.nl/conventies.html).
- Verwijder overbodige of ongebruikte code.
- Optimaliseer de code waar mogelijk (bijv. DRY).
- Verwijder ongebruikte bestanden en mappen uit de repository.
- Controleer op testbestanden, tijdelijke bestanden (zoals `.DS_Store` of `node_modules`, als ze per ongeluk zijn gepusht) en verwijder deze.
- Controleer of alle bestanden en mappen logisch geordend zijn en duidelijke namen hebben.

### RAPPE principes
- Controleer of de toepassing voldoet aan de RAPPE principes.
- Doe alle testen die jullie zijn aangeleerd en verwerk de resultaten daarvan (of zet ze in issues voor een volgend team)

### Complexe interacties:
- Zorg dat interactieve elementen (bijv. formulieren, animaties, drag-and-drop functionaliteit) intuïtief en foutloos werken.
- Check of alle mogelijke states geïmplementeerd zijn.
- Test edge cases en zorg dat er duidelijke foutmeldingen zijn waar nodig.

### Design consistentie:
- Controleer of alle componenten consistent zijn qua stijl en gedrag.
- Zorg dat het kleurgebruik, typografie en spacing overeenkomen met het ontwerp.
- Check of CSS states in de huisstijl zijn vormgegeven (bijv. focus-visible).
- Zorg ervoor dat het Figma bestand in de repo staat of naar Joost is gestuurd, zodat een volgend team daar mee verder kan.

### Versiebeheer van assets:
Zorg dat alle afbeeldingen, iconen en andere assets goed georganiseerd zijn in de repository. Verwijder ongebruikte assets. Let ook op naamgeving, niet DezeAfbeelding.jpg of Bliep.png of 23093278screenshot.svg. Gebruik ook voor je assets duidelijke namen zodat een volgende developer vanuit de naam kan afleiden wat er ongeveer op een afbeelding staat. Geen spaties in je assets, maar hyphens -!!

### Feedback aan de gebruiker:
Zorg dat er duidelijke feedback is voor gebruikers als er interactie is met de website (bijv. bij filteren of posten van content).

### Overdraagbaarheid:
Zorg dat de code en structuur begrijpelijk zijn voor een nieuwe ontwikkelaar. Voeg inline comments toe waar nodig om complexe logica uit te leggen. Verwijder console.logs.

### Betekenisvolle content:
Verwijder alle dummy content en zorg voor betekenisvolle content waar nodig (content first!) Controleer alle interface copy (labels, buttons, links etc)
