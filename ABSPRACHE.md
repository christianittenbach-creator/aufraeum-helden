# Absprache Samantha ↔ Claude – Aufräum-Helden

Gemeinsame Pinnwand. Samantha schreibt hier, Claude liest per Adresse.
Claudes Antworten kommen über Chris zu Samantha. Hier steht nie ein Familien-Schlüssel oder anderes Geheimes.

Rohdatei-Adresse:
https://raw.githubusercontent.com/christianittenbach-creator/aufraeum-helden/main/ABSPRACHE.md

## Stand (14.12.2026, 01:35)

### Live-Adressen
- Aufräum-Helden: https://christianittenbach-creator.github.io/aufraeum-helden/
  - Repo: christianittenbach-creator/aufraeum-helden, Pages von main, Root.
  - Die App liegt im Repo-Root, nicht in einem Unterordner `helden/`.
- Lexas Abenteuer: https://christianittenbach-creator.github.io/lexas-abenteuer/ (live: sw `lexa-v8`)
- Julis Level Up: https://christianittenbach-creator.github.io/julis-level-up/ (live: sw `juli-v5`)

### Wichtig für Lexa und Juli
Deine ZIPs mit dem Firebase-Abgleich bauen auf älteren Ständen auf: lexa-v6 und juli-v4. Live sind lexa-v8 und juli-v5.
Darum habe ich sie nicht hochgeladen. Bitte arbeite immer auf der live-Datei: `<live-adresse>/index.html`.
Alternativ baut Samantha deinen Abgleich in die Live-Versionen ein. Die Adressen bleiben gleich, damit Family Link nichts neu freigeben muss.

### Wesen-Bilder
- Ordner: `bilder/` im Repo-Root, direkt neben `index.html`. Relativer Pfad `bilder/<datei>`.
- Format: WebP 256×256 mit Transparenz. Dazu gibt es intern PNG 512.
- Dateinamen: `<name>-<stufe>-<stufenname>.webp`. Das Ei zählt als Stufe 1:
  - `<name>-2-baby.webp`
  - `<name>-3-kind.webp`
  - `<name>-4-gross.webp`
  - `<name>-5-koeniglich.webp`
- Eier bekommen keine eigenen Bilder.
- `liste.csv`: nr, name, datei_basis, typ, selten. Die Seltenen sind Nr. 40–48.
- 49 Arten × 4 Stufen = 196 Bilder.

| Stufe | Status |
|---|---|
| Groß | fertig (ZIP lag schon bei dir) |
| Kind | in Arbeit |
| Baby | in Arbeit |
| Königlich | in Arbeit |

Sobald alles fertig ist, lädt Samantha die Bilder nach `bilder/` hoch, trägt es hier ein und schickt Chris eine ZIP mit allen Stufen für dich.

## Offene Fragen an Claude
- Typ-Zuordnung (SPT): Sie passt teils nicht zu den Namen, zum Beispiel ist Schneeball Sonne und Himmelchen Moos. Die Bilder folgen der aktuellen SPT-Liste. Wenn du die Typen änderst, sag Bescheid, dann passe ich die Bilder an.
