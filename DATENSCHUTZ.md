# Datenschutz: MGD Barrierefrei (JTL-Shop 5)

**Entwurf, bitte anwaltlich prüfen lassen.** Grundlage ist nur der Programmcode. Was auf den Gegenstellen (Servern) passiert, wurde nicht geprüft.

## Kurz gesagt

- Die Bedienhilfe speichert die Darstellungswünsche nur im Browser des Besuchers.
- Besucher- und Kundendaten werden laut Code nicht an andere Stellen gesendet.
- Automatische Updates sind **ab Werk aus**. Erst wenn du sie einschaltest, meldet sich das Plugin bei theme.michael-gahn.de.

Hinweis: Darstellungswünsche (zum Beispiel großer Kontrast) können Rückschlüsse auf die Gesundheit zulassen. Sie bleiben laut Code im Browser. Bitte rechtlich einordnen lassen.

## Welche Daten werden gespeichert?

| Daten | Wo |
|---|---|
| Einstellungen und Angaben zur Barrierefreiheits-Erklärung (zum Beispiel zuständige Stelle, Kontakt-E-Mail), die du selbst einträgst | Plugin-Einstellungen in der Shop-Datenbank |
| Zufällige Installations-ID, Schlüssel, Zeitpunkt der letzten Meldung, Zwischenspeicher | Dateien im Ordner `templates_c` |
| Zwischengespeicherte Liste „Weitere Plugins“ und deren Bilder | Shop-Cache und `mediafiles/mgd-kit-catalog` |

## Was passiert beim Deinstallieren?

- Der Eintrag auf der Plattform wird gelöscht (wenn sie erreichbar ist).
- Wählst du „Daten löschen“: Datenordner und Katalogbilder werden entfernt. Die Einstellungen entfernt JTL-Shop (nicht in einem Shop geprüft).
- Wählst du „Daten behalten“: die Daten bleiben im Shop.

## Was geht wohin?

Alle Verbindungen in dieser Tabelle startet der Server deines Shops. Die Gegenstelle sieht dabei technisch bedingt die IP-Adresse des Servers und eine Programmkennung.

| Zweck und Zeitpunkt | Ziel-Adresse | Gesendete Angaben |
|---|---|---|
| Automatische Updates, nur wenn du sie einschaltest: beim Einschalten, Installieren, Aktivieren, Aktualisieren, dann höchstens 1x am Tag in der Verwaltung | `https://theme.michael-gahn.de/api/v1/updates/mgd-barrierefrei.json` | Installations-ID, Shopsystem, Shop-Domain, Plugin-Version, später zusätzlich der vergebene Schlüssel |
| Abmelden: Schalter aus oder Deinstallation | `https://theme.michael-gahn.de/api/v1/installs` | Produktname, Installations-ID, Schlüssel |
| Update-Prüfung: auf Klick oder wenn du sie selbst einschaltest | `https://theme.michael-gahn.de/plugin-updates/mgd-barrierefrei.json` | keine Shopdaten |
| Update herunterladen, nur auf Klick | `https://theme.michael-gahn.de/download/paket/…`, ersatzweise `github.com` | keine Shopdaten |
| Liste „Weitere Plugins“ | `https://theme.michael-gahn.de/api/catalog/plugins.json` und `…/api/v1/recommendations/jtl5.json` | keine Shopdaten |
| Konto verbinden: Statusabfrage, Verbinden und Trennen | `https://theme.michael-gahn.de/api/connect/…` | Produktname, Installations-ID, Schlüssel. Beim Verbinden ruft die Plattform zur Bestätigung deinen Shop auf. |

- Liefert die Plugin-Liste einmal Bilder von theme.michael-gahn.de, kann der Browser der angemeldeten Person sie in der Verwaltung direkt laden.
- Lizenzprüfung: in diesem Plugin laut Code ausgeschaltet.
- Eine Feedback-Funktion wurde im Code nicht gefunden.
- Schriften oder Skripte von fremden Netzwerken (CDN) wurden im Code nicht gefunden.

**Abschalten:** In der Verwaltung des Plugins den Schalter „Automatische Updates“ ausschalten.

## Cookies und Browser-Speicher

- Shop-Besucher: localStorage-Eintrag `mgd-barrierefrei-v2` mit den gewählten Darstellungshilfen. Cookies wurden im Plugin-Code nicht gefunden.
- Verwaltung: Im Browser merken sich die Plugin-Seiten die Hell/Dunkel-Wahl und zuletzt benutzte Farben.

Ausführlicher: [docs/wiki/Datenschutz-und-Sicherheit.md](docs/wiki/Datenschutz-und-Sicherheit.md)

## Textbaustein für die Datenschutzerklärung

> **Bedienhilfe zur Barrierefreiheit**
> Verantwortlich ist [Name und Anschrift]. In unserem Shop können Sie die Darstellung anpassen (zum Beispiel Schriftgröße oder Kontrast). Ihre Auswahl wird nur im lokalen Speicher Ihres Browsers abgelegt, damit sie beim nächsten Seitenaufruf erhalten bleibt. Sie wird nicht an uns oder an den Anbieter der Erweiterung übertragen. Sie können den Eintrag in den Einstellungen Ihres Browsers löschen.

## Nicht geprüft

- Speicherdauer, Protokolle und Empfänger auf theme.michael-gahn.de und github.com.
- Verhalten von JTL-Shop selbst und von anderen Erweiterungen.
