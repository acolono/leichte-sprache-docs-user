# Häufige Fragen (FAQ)

Antworten auf die häufigsten Fragen rund um den Leichte Sprache Checker.

## Allgemein

??? question "Was ist der Unterschied zwischen Leichter Sprache und Einfacher Sprache?"
    **Leichte Sprache** folgt strengen Regeln (z. B. ein Verb pro Satz, Trennstriche bei zusammengesetzten Wörtern, keine Fremdwörter). Sie richtet sich an Menschen mit kognitiven Einschränkungen oder Lernschwierigkeiten.

    **Einfache Sprache** ist freier und etwas anspruchsvoller (z. B. längere Sätze möglich). Sie richtet sich an ein breiteres Publikum, das einfachere Texte schätzt.

    Der Checker ist auf **Leichte Sprache** ausgerichtet, viele Tipps helfen aber auch für einfache Sprache.

??? question "Welche Sprache versteht der Checker?"
    Der Checker arbeitet mit **deutscher Sprache** (Deutsch, Österreichisches Deutsch, Schweizerdeutsch im Standard).

??? question "Ist der Checker kostenlos?"
    Auf [check.leichte-sprache.ai](https://check.leichte-sprache.ai/) können Sie den Checker für **persönliche Tests kostenlos** ausprobieren. Für regelmäßige Nutzung, größere Mengen oder kommerzielle Anbindung gibt es bezahlte Pakete und individuelle Vereinbarungen. Details auf der Webseite.

## Nutzung

??? question "Wie lang darf mein Text sein?"
    Empfehlenswert sind bis zu **ca. 1.500 Zeichen** pro Durchgang. Längere Texte teilen Sie am besten in Abschnitte.

??? question "Wie genau sind die Übersetzungen?"
    Die Ergebnisse sind in vielen Fällen sehr brauchbar – ersetzen aber **keine menschliche Prüfung**. Für offizielle Veröffentlichungen lassen Sie das Ergebnis von **Prüfer:innen aus der Zielgruppe** gegenlesen.

??? question "Warum unterscheidet sich das Ergebnis bei jedem Klick?"
    Sprach-KIs liefern **unterschiedliche Varianten**. Probieren Sie ggf. **mehrere Durchläufe**, um die beste Variante zu wählen.

??? question "Kann ich mehrere Sätze auf einmal übersetzen?"
    Ja – ganze Absätze und mehrere Absätze sind möglich. Bitte Empfehlung zur Länge beachten.

??? question "Was bedeutet HIX-Score?"
    Der **HIX-Score** ist ein Lesbarkeits-Wert. Höher ist besser. Für Leichte Sprache ist ein Wert ab **17** erstrebenswert. Mehr in [HIX-Score & Bewertung](funktionen/hix-score.md).

??? question "Was ist die Treue-Bewertung?"
    Sie zeigt, wie nah die Übersetzung am Originaltext bleibt. Hoher Wert = Sinn weitgehend erhalten. Niedriger Wert = bitte inhaltlich nacharbeiten.

## Browser-Extension

??? question "Funktioniert die Extension auf jeder Webseite?"
    Auf den meisten Seiten ja. Manche Webseiten erlauben aus Sicherheitsgründen keine Erweiterungen (z. B. interne Browser-Seiten wie `chrome://`).

??? question "Wird der ganze Inhalt der Webseite gesendet?"
    Nein. Die Extension sendet **nur den Text, den Sie aktiv markiert** und übergeben haben.

??? question "Gibt es die Extension auch für Safari?"
    Aktuell ist sie für Chrome/Edge und Firefox verfügbar. Eine Safari-Version ist nicht ausgeschlossen, aber nicht offiziell angekündigt.

## Datenschutz

??? question "Was passiert mit meinem Text?"
    Ihr Text wird zur Verarbeitung an die API gesendet. Es werden **keine Texte zur Nachverfolgung gespeichert**, die mit Ihnen verbunden sind. Details: [Datenschutz-Seite](https://www.leichte-sprache.ai/) und [PRIVACY.md](https://github.com/acolono/leichte-sprache-browserextension/blob/main/PRIVACY.md) der Extension.

??? question "Darf ich vertrauliche Daten eingeben?"
    Wir empfehlen, **keine personenbezogenen oder vertraulichen Daten** einzugeben. Verwenden Sie ggf. anonymisierte Beispieldaten.

??? question "Kann ich den Checker auf meiner eigenen Infrastruktur betreiben?"
    Ja, die API ist Open Source und Docker-fähig. Details in der [Developer-Dokumentation](https://acolono.github.io/leichte-sprache-api/).

## Fehler & Probleme

??? question "Die Übersetzung ist zu kurz oder lässt etwas weg."
    - Originaltext klarer formulieren
    - **Mehr Durchgänge** erlauben
    - Im **Bearbeitungsmodus** ergänzen
    - Den Text in kürzere Abschnitte aufteilen

??? question "Die Verarbeitung dauert sehr lange."
    Bei längeren Texten oder hoher Auslastung kann ein Durchgang **bis zu einer Minute** dauern. Falls deutlich länger, Browser neu laden.

??? question "Ich erhalte einen Fehler 401 / 403."
    Prüfen Sie die **API-URL** und – falls verwendet – den **API-Schlüssel** in den Einstellungen.

??? question "Der HIX-Score wirkt unrealistisch."
    HIX ist eine grobe Kennzahl. Sehr kurze Texte können **trügerisch hohe Werte** liefern. Wichtig ist immer die **inhaltliche Prüfung** durch Menschen.

??? question "Wo melde ich Bugs oder Wünsche?"
    Auf [GitHub Issues](https://github.com/acolono/leichte-sprache/issues). Vielen Dank für Ihre Rückmeldung!

## Zielgruppe & Einsatz

??? question "Darf ich KI-Übersetzungen veröffentlichen?"
    Rechtlich gibt es kein generelles Verbot, aber für **offizielle Veröffentlichungen** in Leichter Sprache empfehlen wir eine **Prüfung durch Menschen aus der Zielgruppe**, um Qualität und Verständlichkeit sicherzustellen.

??? question "Kann der Checker das Prüfsiegel ersetzen?"
    Nein. Das **Prüfsiegel** für Leichte Sprache wird von speziellen Prüfgruppen vergeben. Der Checker ist eine **Vorbereitung**, kein Ersatz.

??? question "Eignet sich der Checker auch für Schule und Lehre?"
    Ja – als Werkzeug für **Differenzierung**, **Sprach-Lernen** und für Materialien für **Inklusionsklassen**.

## Ich finde meine Frage hier nicht.

Schreiben Sie uns über die [Webseite](https://www.leichte-sprache.ai/) oder eröffnen Sie ein [GitHub-Issue](https://github.com/acolono/leichte-sprache/issues). Wir freuen uns über Rückmeldungen!
