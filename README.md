# Pixoo64 Dashboard Manager für Home Assistant

Der Pixoo64 Dashboard Manager zeigt Live-Sensorwerte und Verlaufsgraphen aus Home Assistant sowie eigene animierte GIFs auf einem oder mehreren **Divoom Pixoo64** im Wechsel an. Du gestaltest die Datenseiten und richtest die Wiedergabe für jedes Display in einer Home-Assistant-Karte ein.

![Acht Pixoo64-Datenseiten mit Graphen und Messwerten](docs/Pixoo64_Dashboard_Manager_Datenseiten.png)

*Beispielseiten aus dem Manager. Die 64×64-Ausgabe ist vergrößert dargestellt und verwendet synthetische Messwerte.*

## Was der Manager kann

- **Datenseiten gestalten.** Kombiniere aktuelle Werte und Recorder-Verläufe in bis zu drei Zeilen pro Seite. Wähle ein Standardtheme oder erstelle eine eigene Farbpalette. Die Vorschau zeigt die Seite vor dem Einsatz auf dem Display. Datenseiten können neben dem global eigestellten auch jeweils ein eigenes, individuelles Theme bekommen.

![Acht Pixoo64-Theme-Voreinstellungen](docs/Pixoo64_Dashboard_Manager_Theme_Design.png)

- **Datenseiten und GIFs im Wechsel zeigen.** Wähle deine eigenen 64x64px GIF-Motive aus deinen Ordnern. Die Auswahl der anzuzeigenden Ordner geschieht über den Dateimanager im "Motive" Tab. Stelle Dauer und Übergänge für Datenseiten und GIFs global oder für Datenseiten und GIFs getrennt ein - von AUS bis ALLE ist alles möglich. Für viele Übergangseffekte sind 2 Richtungsvarianten auswählbar (entweder/oder) und jeder Übergangseffekt verfügt zudem über eine animierte Demo-Vorschau.
Die Anzeigedauer der Datenseiten ist fest einstellbar, die der GIF-Seiten verfügt zusätzlich noch über eine Automatik, die mindestens einen vollständigen Animations-Durchlauf der GIFs sicherstellt. Die Aktualisierungszeit der Verlaufsgraphen kannst du pro Seite im Tab Datenseiten einstellen.

![Pixoo64-Gerätesteuerung](docs/Pixoo64_Dashboard_Manager_Wiedergabe_Uebergaenge.png)

- **Den Pixoo lokal bedienen.** Über die klassische LAN-API steuerst du deinen Pixoo64 unabhängig von der originalen Divoom-App. Du kannst die Helligkeit einstellen, das Display ein- oder ausschalten, die Gerätezeit synchronisieren (auch automatisch) und Settings wie 12/24h Anzeige, Temperatur in °C oder °F, sowie die Ausrichtung (0°, 90°, 180°, 270°) und Spiegelung auslesen und verändern. Darüber hinaus siehst du die Erreichbarkeit des Pixoo64 in Home Assistant.

![Pixoo64-Gerätesteuerung](docs/Pixoo64_Dashboard_Manager_Geraetesteuerung.png)

- **Schlaf- und Nachtzeiten festlegen.** Wie in der Original-App kannst du auch über den Dashboard-Manager eine Schlafzeit und einen Nachtmodus mit eigener Tag/Nacht-Helligkeit aktivieren. Änderst Du die globale Helligkeit, überschreibt dies die geplant eingestellte Helligkeit bis wieder ein Wechsel über den Zeitplan ansteht. Die Seiten-Rotation pausiert während der Schlafzeit.

![Pixoo64-Zeitpläne](docs/Pixoo64_Dashboard_Manager_Zeitplaene.png)

## Beta 8.4.5 ausprobieren

Die öffentliche Beta 8.4.5 ist als ZIP für die manuelle Installation verfügbar. Home Assistant lädt die mitgelieferte Karte automatisch.

- [Installations-ZIP für Beta 8.4.5](https://github.com/MDSign75/Pixoo64-Dashboard-Manager-Releases/releases/download/0.1.0-beta.8.4.5/Pixoo64_Dashboard_Manager_0.1.0-beta.8.4.5_Install.zip)
- [Erstinstallation, Update und Rückkehr](https://github.com/MDSign75/Pixoo64-Dashboard-Manager-Releases/releases/download/0.1.0-beta.8.4.5/INSTALLATION.de.md)
- [Release-Hinweise und Prüfsumme](https://github.com/MDSign75/Pixoo64-Dashboard-Manager-Releases/releases/tag/0.1.0-beta.8.4.5)

Den Stand der ZIP-Beta und bekannte Einschränkungen findest du in den Release-Hinweisen.
