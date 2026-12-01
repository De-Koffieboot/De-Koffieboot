# De Koffieboot: 3D-verhaalsite (startinstructie voor Claude)

Lees dit eerst.

## Wat dit is

De Koffieboot is een Amsterdamse IJ-pont als buurtkoffiezaak met Het Buurtloket, aan het Zijkanaal in Amsterdam-Noord. Deze site vertelt het concept als klik- en scrollverhaal over een three.js-scène. Eigenaar: Kai. Schrijf in het **Nederlands**, eenvoudig en kort.

- Namen: "De Koffieboot" en "Het Buurtloket". Bertus is alleen een referentie en komt niet op de site.
- Ontwerp: subtiel, geen harde vlakken over de boot, werken met het 3D-model zoals het is (geen Midjourney-stills op de site).

## Samenwerken

Meerdere mensen werken aan deze site, elk met een eigen Claude. Deze afspraken houden het werk in één lijn.

**Begin van elke sessie**
1. Haal de nieuwste `main` op (en de branch waar je mee verdergaat).
2. Lees het bovenste blok van `OVERDRACHT.md` en de open pull requests.
3. Vertel in drie zinnen hoe het ervoor staat voordat je iets verandert.

**Tijdens het werk**
- Nooit direct op `main` committen: `main` is de live site. Branch vanaf de nieuwste `main`: `<naam>/<onderwerp>`, bijvoorbeeld `kai/nieuwe-opening`, `hidde/teksten-keuken`.
- De repo is de bron. Begin nooit vanaf een oude lokale kopie of een bestand uit een ander Claude-project.
- Kleine, duidelijke commits.
- Deel na elke push de voorbeeldlink van de branch:
  `https://raw.githack.com/De-Koffieboot/de-koffieboot/<branch>/index.html`
  (githack kan een paar minuten achterlopen; met een commit-hash in plaats van de branchnaam zie je direct de nieuwste versie).

**Een versie afronden**
- Zet een blok bovenaan `OVERDRACHT.md` met de koppen uit dat bestand.
- Open een pull request naar `main` met hetzelfde blok als beschrijving (sjabloon: `.github/pull_request_template.md`).
- Merge nooit je eigen pull request: de ander bekijkt hem eerst. Mergen = live zetten.
- Tag `main` na de merge met de versie (`vX.Y`), zodat elke versie terug te vinden is.

## Bestanden

```
index.html          de pagina (opening, paneel, hoofdstukken)
verhaal.css         opmaak van de verhaallaag
js/verhaal.js       hoofdstukken, teksten, iconen, camerastanden per stap
js/scene.js         de 3D-scène (gebouwd uit het bronmodel, niet met de hand bewerken)
js/three-extra.js   three.js-uitbreidingen
lib/three.min.js    three.js r128
mensen/             mensen-data (mensen.bin en .gz worden apart geladen)
```

Teksten aanpassen = `js/verhaal.js`. Lokaal bekijken: `python3 -m http.server` in de repo en open http://127.0.0.1:8000/.
