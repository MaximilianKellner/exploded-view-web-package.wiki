# Neue Namenskonvention `exp-config.json`
```json
{
  "_comment": "[X|Y|Z]",
  "objects": {  

    "Objekt": {
            "level": 0.5,
            "expDirection": [0, 1, 0],
            "rotation": [45, 0, 0],
            "start": 0.1,
            "end": 0.9
    },
  }
}
```
- `Objekt`: Name des 3D-Objekts
- `level`: Multiplikator für die Distanz der Verschiebung.
- `expDirection`: Richtungsvektor der Bewegung `[X, Y, Z]`.
- `rotation`: Rotation in Grad während der Animation `[X, Y, Z]`.
- `start`: Startzeitpunkt der Animation im Gesamtverlauf (0.0 bis 1.0).
- `end`: Endzeitpunkt der Animation (muss größer als start sein).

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