## Namenskonvention für explodierbare Objekte

Objekte müssen benannt werden, um ihre Explosionsebene und optional ihre Richtung zu definieren.

**Format:** `exp-L<Ebenennummer>-dir<Richtungscode>-<OptionalerName>`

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

 <img src="[img_girl.jpg](https://github.com/user-attachments/assets/6bba0523-fa7d-4548-bdfa-6e48d5f8d76e)" alt="Coordinates-render" width="500" height="600"> 