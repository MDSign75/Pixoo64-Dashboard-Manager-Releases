# Pixoo64 Dashboard Manager installieren

**Beta 0.1.0-beta.8.3 · Home Assistant**

## Voraussetzungen

- Home Assistant mit aktivem Recorder, Administratorzugang und Zugriff auf das HA-Konfigurationsverzeichnis für die ZIP-Installation. Für den Marketplace ist Home Assistant 2026.11 oder neuer vorgesehen.
- Ein eingerichteter Divoom Pixoo64 im lokalen Netz. GIF-URL und lokale Gerätesteuerung verwenden die klassische LAN-API auf Port 80. Home Assistant und Pixoo müssen einander im LAN erreichen.

## Manuelle Erstinstallation

1. Sichere Home Assistant und entpacke das Installations-ZIP. Kopiere `custom_components/pixoo64_dashboard` in das HA-Konfigurationsverzeichnis neben `configuration.yaml`.
2. Starte Home Assistant Core neu. Suche unter **Einstellungen → Geräte & Dienste → Integration hinzufügen** nach **Pixoo64 Dashboard Manager** und richte die Integration ein.
3. Lade das Dashboard neu. Wähle **Pixoo64 Dashboard Manager** in der Kartenauswahl oder füge die Karte manuell hinzu.

   ```yaml
   type: custom:pixoo64-dashboard-manager
   grid_options:
     columns: full
     rows: auto
   ```

4. Füge in der Karte ein Gerät hinzu. Wähle für den klassischen Pixoo **Direktes LAN**, seine private IPv4-Adresse und **GIF-URL (Port 80)**. Trage eine vom Pixoo erreichbare lokale HTTP-Adresse von HA ein, etwa `http://192.168.1.10:8123`. Lass **Anzeige aktivieren** für die ersten Einstellungen ausgeschaltet.
5. Lege eine Datenseite mit einer eigenen HA-Entität an und teste **Vorschau**. Speichere eigene 64×64-GIFs in `www/pixoo64/`, lies die Motive neu ein und wähle einen Ordner.
6. Beende eine bisherige Rotation für denselben Pixoo. Wähle im Manager **Anzeige aktivieren** und klicke **Speichern**. Prüfe unter **Gerätesteuerung → Status lesen** die Verbindung und beobachte einen Wechsel am Pixoo.

## Konfiguration als JSON-Datei sichern und laden

### Exportieren

1. Öffne in der Karte den Reiter **Gerät** und klappe unten **Konfiguration importieren / exportieren** auf.
2. Klick auf **JSON herunterladen**. Dein Browser speichert den aktuellen Konfigurationsentwurf aller Geräte als `pixoo64-konfiguration-JJJJ-MM-TT.json`. Der Export enthält auch Änderungen, die du im Manager noch nicht gespeichert hast.
3. Bewahre die Datei als Sicherung auf. Deine GIF-Dateien sicherst du separat aus dem Ordner `www/pixoo64/`.

### Importieren

1. Öffne **Gerät → Konfiguration importieren / exportieren**, klick auf **JSON-Datei laden** und wähle deine JSON-Datei.
2. Die Datei ersetzt den gesamten Entwurf. Die importierten Anzeigen sind zunächst deaktiviert. Prüfe Geräte, Datenseiten, Zeitpläne und Motivauswahl.
3. Wähle **Anzeige aktivieren** für die gewünschten Geräte und klicke **Speichern**. Erst damit übernimmt Home Assistant die geladene Konfiguration.

Unter **JSON-Text kopieren oder einfügen** findest du die manuelle Texteingabe und die Aktionen **JSON anzeigen** und **JSON übernehmen**.

## Zeitpläne und manuelle Helligkeit

Aktiviere unter **Gerät → Zeitpläne** das gewünschte Schlaf- oder Nachtfenster, setze die Tages- und Nachthelligkeit, wähle **Zeitplan anwenden** und klicke **Speichern**. Die Zeitfenster gelten in der Home-Assistant-Zeitzone. Während der Schlafzeit pausiert die Rotation, und das Display schaltet aus. Beim Aufwachen bestimmt das aktive Nacht- oder Tagfenster die Helligkeit. Ein manuell bestätigter Helligkeitswert gilt bis zum nächsten wirksamen Zeitplanwechsel.

## Bekannte Einschränkungen

- Bei größeren GIF-URL-Clips kann das Display einen Ladekreis zeigen. Die Live-Ansicht und die tatsächliche Geräteanzeige können zeitlich versetzt sein.
- Direktes LAN wurde mit Original-Firmware erprobt. Je nach Firmware sind einzelne Geräteeinstellungen und Wiedergabemodi unterschiedlich verfügbar.
- Graphen verwenden verfügbare Recorder-Statistiken. Bei fehlender Statistik können Kurven leer bleiben.
- Home Assistant liefert `/local/` ohne Anmeldung aus. Erzeugte Datenseiten können Sensorwerte enthalten.
- Der vollständige Betrieb bei gesperrtem Internetzugang ist noch nicht abgenommen.
