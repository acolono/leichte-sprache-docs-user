# Browser-Extension installieren

So bringen Sie den Leichte Sprache Checker direkt in Ihren Browser.

## Chrome / Edge

### Aus dem Chrome Web Store

1. Öffnen Sie den **Chrome Web Store** und suchen Sie nach *„Leichte Sprache Checker"*.
2. Klicken Sie auf **Hinzufügen** bzw. **Zu Chrome hinzufügen**.
3. Bestätigen Sie die Installation.
4. Klicken Sie in der Symbol-Leiste auf das **Puzzle-Symbol** und heften Sie den Checker an.

### Aus dem Quellcode (für Entwickler:innen / Tests)

1. Quellcode klonen oder Release-ZIP herunterladen: [github.com/acolono/leichte-sprache-browserextension](https://github.com/acolono/leichte-sprache-browserextension)
2. Im Projektverzeichnis bauen:

    ```bash
    npm install
    npm run build:chrome
    ```

3. In Chrome `chrome://extensions/` öffnen → **Entwicklermodus** aktivieren.
4. **Entpackte Erweiterung laden** → Verzeichnis `dist/chrome` auswählen.

## Firefox

### Aus den Firefox Add-ons (AMO)

1. Öffnen Sie [addons.mozilla.org](https://addons.mozilla.org/) und suchen Sie nach *„Leichte Sprache Checker"*.
2. Klicken Sie auf **Zu Firefox hinzufügen**.
3. Bestätigen Sie die Installation.

### Temporär aus dem Quellcode

1. Quellcode klonen: [github.com/acolono/leichte-sprache-browserextension](https://github.com/acolono/leichte-sprache-browserextension)
2. Bauen:

    ```bash
    npm install
    npm run build:firefox
    ```

3. In Firefox `about:debugging#/runtime/this-firefox` öffnen.
4. **Temporäres Add-on laden** → `dist/firefox/manifest.json` auswählen.

!!! note "Temporäre Installation"
    Temporäre Add-ons werden bei Firefox-Neustart entfernt. Für dauerhafte Installation bitte die signierte Version aus dem AMO verwenden.

## Erste Einrichtung

Nach der Installation:

1. Klicken Sie auf das **Symbol der Extension** in der Symbol-Leiste.
2. Es öffnet sich das **Side-Panel** (Chrome) bzw. die **Sidebar** (Firefox).
3. Über das **Zahnrad** ⚙️ erreichen Sie die Einstellungen.
4. Standard-Einstellungen funktionieren sofort. Bei Bedarf API-URL und Sprache anpassen – siehe [Einstellungen](einstellungen.md).

## Berechtigungen

Die Extension benötigt folgende Berechtigungen:

| Berechtigung | Wozu? |
|---|---|
| **Aktiver Tab** | Den von Ihnen markierten Text auslesen |
| **Kontext-Menü** | Rechtsklick-Eintrag „Leichte Sprache" anzeigen |
| **Speicher** | Einstellungen lokal speichern |
| **Side Panel / Sidebar** | UI mit Tabs anzeigen |
| **Zugriff auf API-Domain** | Anfragen an die API senden |

Es werden **keine Inhalte automatisch gelesen** – nur das, was Sie aktiv markieren und an die Extension übergeben.

## Probleme bei der Installation?

- Browser **neu starten** nach der Installation.
- **Berechtigungen** prüfen.
- Wenn nichts hilft: Problem auf [GitHub Issues](https://github.com/acolono/leichte-sprache-browserextension/issues) melden.

## Weiter lesen

- [Nutzung](nutzung.md)
- [Einstellungen](einstellungen.md)
