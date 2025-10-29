# Neue Namenskonvention `exp-config.json`
```json
{
  "_comment": "[X|Y|Z]",
  "objects": {  

    "Objekt": {
      "level": 100,
      "expDirection": [0, -1, 0],
      "speedMultiplier": 3.5,
      "sequence": 1
    },
  }
}
```
- `Objekt`: Name des 3D-Objekts
- `level`: Ein Multiplikator für die Explosionsdistanz. Dieser Wert bestimmt auf welcher Ebene sich das Objekt zum Abschluss der Animation befindet.
- `expDirection`: Ein Vektor `[X, Y, Z]`, der die Richtung der Bewegung angibt.
- `sequence` (optional): Definiert die Reihenfolge der Animation. Teile mit der gleichen Sequenznummer bewegen sich gleichzeitig.
- `speedMultiplier` (optional): Ein Multiplikator für die Geschwindigkeit der Animation für ein bestimmtes Teil. Dadurch erreicht das Objekt die Zielebene schneller.


# Alte Namenskonvention POC `layer‐naming‐test`
## Namenskonvention für taggable Objekte

Objekte, welche ein Textlabel, aber keine Animation bekommen sollen, müssen mit "tag-" starten, um ein Textlabel erhalten zu können.

**Format:** `tag-<Name>`

-   **`tag-`**: (Erforderlich) Markiert das Objekt als taggable.

## Namenskonvention für explodierbare Objekte

Objekte müssen benannt werden, um ihre Explosionsebene und optional ihre Richtung zu definieren.

**Format:** `exp-L<Ebenennummer>-dir<Richtungscode>-<Name>`

-   **`exp-`**: (Erforderlich) Markiert das Objekt als explodierbar.
-   **`L<Ebenennummer>`**: (Erforderlich) Definiert die Explosionsebene (z.B. `L1`, `L3`). Höhere Zahlen = größere Entfernung.
-   **`dir<Richtungscode>`**: (Optional) Spezifische Explosionsrichtung.
    -   Codes:
    - `dir `-> direction,
    - `X,Y,Z` -> Achse,
    - `POS/NEG` -> Positiv/Negativ_
    - _Fallback wenn der Richtungscode fehlt: `positive Y-Achse`._
-   **`<OptionalerName>`**: Beliebige beschreibende Teile.

**Beispiele:**
-   `exp-L1-gehaeuse` (Ebene 1, globale Richtung)
-   `exp-L2-dirYPOS-deckel` (Ebene 2, explodiert nach oben)
-   `exp-L3-dirXNEG-schraube` (Ebene 3, explodiert nach links)

**Wichtig:**
-   Ohne `exp-` oder gültiges `L<Nummer>` wird das Objekt nicht verarbeitet.
-   Bei fehlendem `dir<Code>` wird die globale Richtung genutzt und eine Warnung ausgegeben.

 <img src="https://github.com/user-attachments/assets/6bba0523-fa7d-4548-bdfa-6e48d5f8d76e" alt="Coordinates-render" width="500"> 