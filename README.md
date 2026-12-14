# MTG Commander Deck-Studio

Single-File-Web-App (eine HTML-Datei, kein Build, kein Backend) zum Planen von Magic: The Gathering Commander-Decks:

- Deck-Import (Moxfield, Archidekt, ManaBox, `1x Kartenname`), Kartenbestand mit CSV-Import
- Live-Kartendaten und EUR-Preise über die Scryfall-API (mit Rate-Limit und Cache)
- Optik-Luxus- vs. Smart-Budget-Modus, Cardmarket-Shopping-Wizard-Export
- Karten-Empfehlungen mit REIN/RAUS-Vorschlag und Goldfish-Simulation, Cardmarket-Suchbutton je Karte
- Partie-Simulation gegen 100 beliebte Commander-Profile (`decks.json`, in index.html eingebettet), Schätzung
- Deck aus Sammlung bauen: Commander oder 60-Karten-Formate (Standard, Pioneer, Modern, Pauper, Legacy, Casual), Rollen + Synergie + Kurve + Länder, Top-3-Bewertung
- Deck-Analyse: Manakurve, Länder (Karsten-Formel), Ramp, Kartenvorteil, Entfernung, Brettlöscher, Bracket-Schätzung
- Speicherung im Browser (localStorage), JSON-Export/-Import

**Nutzung:** `index.html` im Browser öffnen oder die GitHub-Pages-Seite aufrufen. Alle Daten bleiben lokal im Browser.

Kartendaten & Bilder: [Scryfall](https://scryfall.com). Inoffiziell, nicht mit Wizards of the Coast verbunden.
