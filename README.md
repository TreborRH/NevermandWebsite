# Nevermand – Website

## GitHub Pages einrichten

1. Neues GitHub-Repository erstellen.
2. Diese Dateien ins Repository-Root legen und die nötigen Platzhalter unten ersetzen.
3. Änderungen committen und zu `main` pushen.
4. Im Repository **Settings → Pages** öffnen.
5. **Deploy from a branch**, Branch `main`, Ordner `/(root)` wählen und speichern.
6. Die veröffentlichte Adresse wird auf der Pages-Seite angezeigt.

Für eine eigene Domain: Domain unter **Settings → Pages → Custom domain** eintragen, DNS beim Anbieter konfigurieren und eine Datei `CNAME` im Root mit ausschließlich dem Domainnamen anlegen.

## Vor Veröffentlichung ersetzen

Der App-Name ist hier einfach „Würfel-App“; du brauchst keinen eigenen Produktnamen. Ein Play-Store-Link kann ergänzt werden, sobald du die App veröffentlicht hast.

Impressum und Datenschutzerklärung sind Vorlagen, keine Rechtsberatung. Prüfe sie anhand deiner tatsächlichen Angaben und Datenverarbeitung vor der Veröffentlichung. Telefonnummer und Umsatzsteuer-ID sind nicht als Platzhalter nötig; ergänze eine Umsatzsteuer-ID, falls du eine hast.

## Vor der Veröffentlichung der Android-App

- Halte die App wirklich offline: keine Werbe-, Analyse-, Crash-Reporting- oder sonstigen Drittanbieter-SDKs; keine unnötigen Berechtigungen. Prüfe auch das fertige Manifest und die Abhängigkeiten.
- Verwende keine `INTERNET`-Berechtigung, wenn die App sie nicht benötigt. Der Play Store selbst und Android-Systemdienste sind davon getrennt und können eigene Daten verarbeiten.
- Speichere keine Würfelergebnisse, wenn die App sie nicht braucht. Falls du später Einstellungen speicherst, prüfe Android Auto Backup und erkläre verständlich, wo die Daten liegen und wie sie gelöscht werden.
- Veröffentliche die Datenschutzerklärung unter einer dauerhaft erreichbaren URL und verlinke sie in der App sowie in der Play Console.
- Fülle den Bereich „Datensicherheit“ in der Play Console anhand der tatsächlich veröffentlichten App aus. Prüfe dabei alle SDKs und Drittanbieter; Angaben müssen zu App und Datenschutzerklärung passen.
- Ändert sich die App – etwa durch Werbung, Analyse, Konten, Netzwerkfunktionen oder In-App-Käufe – aktualisiere vor dem Release Datenschutzerklärung, Play-Console-Angaben und gegebenenfalls Einwilligungs-/Löschfunktionen.
- Falls später Konten erstellt werden können, beachte zusätzlich Googles Anforderungen an die Beantragung und Umsetzung der Kontolöschung.

Offizielle Hinweise: [Google Play – Datensicherheit](https://support.google.com/googleplay/android-developer/answer/10787469) · [Android – Datenerhebung und -weitergabe](https://developer.android.com/privacy-and-security/declare-data-use)
