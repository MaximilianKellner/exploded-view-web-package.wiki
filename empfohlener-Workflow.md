## 1. README.md lesen
[README.md](https://github.com/MaximilianKellner/exploded-views-web-praxis-projekt/blob/main/README.md)

## 2. 3D Modell vorbereiten
Jede Komponente des Modells, welche animiert oder beschriftet werden soll treffend benennen und das Modell exportieren.

## 2. Exploded Viewer einbinden und Modell Laden
Das [NPM Paket](https://github.com/MaximilianKellner/exploded-views-web-praxis-projekt/pkgs/npm/exploded-views) "exploded-views" sollte anhand der [Anleitung](https://github.com/MaximilianKellner/exploded-views-web-praxis-projekt/blob/main/INSTALLATION.MD) installiert und werden. Dann sollte das Modell integriert und die Anwendung gestartet werden.

## 2. Modell animieren
Nun kann in der Debug UI oder in der Konfiguration das Kordinatensystem aktivert werden. Wenn man nun auf ein Objekt drückt wird der Name ausgegeben. Dieser Name kann dann in der exp-config.json angegeben werden und mit Hilfe des Koordinatensystems können die Animationen erstellt werden. Das Format der exp-config.json und Beispieldaten sind in der [Installationsanleitung](https://github.com/MaximilianKellner/exploded-views-web-praxis-projekt/blob/main/INSTALLATION.MD) zu finden.

## 3. Optionen festlgen
In der [default-options.js](https://github.com/MaximilianKellner/exploded-views-web-praxis-projekt/blob/main/Prototyp/src/config/default-options.js) können alle verfügbaren Optionen und deren Standardeinstellung angezeigt werden. Um diese Optionen zu überschreiben kann das Format und die Inhalte dieser Datei in die [scene-config.json](https://github.com/MaximilianKellner/exploded-views-web-praxis-projekt/blob/main/Prototyp/public/car/scene-config.json) oder in die eigene [main.js](https://github.com/MaximilianKellner/exploded-views-web-praxis-projekt/blob/main/Prototyp/src/main.js) übernommen und angepasst werden. Zur erprobung der Daten dient die Tweakpane GUI.