# Changelog

## [2.5.12] - 2026-12-30

- Baukasten 1.37.0: Updates kommen jetzt direkt von theme.michael-gahn.de. Automatische Updates sind aus, bis du sie mit deinem Konto einschaltest. Von Hand aktualisieren geht immer ohne Konto.

## [2.5.11] - 2026-12-25

- Baukasten 1.34.0: Updates tragen jetzt ein digitales Wasserzeichen, damit Originaldateien erkennbar bleiben. Dein Plugin läuft wie bisher ohne Konto weiter.

## [2.5.10] - 2026-12-24

- Baukasten 1.33.0: Die freiwillige Integritätsmeldung sendet nur noch einen Gesamt-Wert der Programmdateien (keine Dateinamen). Neu: Hinweise zu Lizenz und Diensten (siehe LICENSE und README). Dein Plugin läuft wie bisher ohne Konto weiter.

## [2.5.9] - 2026-12-16

- Neu: Einmal am Tag wird geprüft, ob die Dateien des Plugins noch dem Original entsprechen. Weicht etwas ab, bekommst du einen Hinweis im Admin und eine E-Mail. Es wird nichts abgeschaltet. Baukasten 1.32.0.

## [2.5.8] - 2026-12-13

- Neuer Baukasten 1.25.0: Wenn der Lizenzserver mal nicht erreichbar ist, bleibt Pro jetzt 7 Tage lang an (vorher 2 Tage). Danach läuft das Plugin mit den Free-Funktionen weiter.
- Klarere Hinweise im Lizenzmenü, zum Beispiel bei zu vielen Domains.

## [2.5.7] - 2026-12-13

- Neues Design für MGD Tools: übersichtlicher Lizenz-Bereich mit „Dein Stand“. Baukasten 1.24.0.

## [2.5.6] - 2026-12-12

- Baukasten 1.23.0, Aufräumarbeiten. Bei JTL-Shop ändert sich nur die Baukasten-Nummer.

## [2.5.5] - 2026-12-03

- Einheitlicher Seitenkopf und ruhige Farben (Schwarz, Weiss, Rot).

## [2.5.4] - 2026-12-03

- Design ohne KI-Look, eigene Primärfarbe (Baukasten 1.21.9).

## [2.5.3] - 2026-12-03

- Dunkel-Modus: Fokusrahmen im Katalog gut sichtbar (Baukasten 1.21.6).

## [2.5.2] - 2026-12-03

- Dunkel-Modus: Knöpfe auch unter der Maus gut lesbar (Baukasten 1.21.4).

## [2.5.1] - 2026-12-03

- Dunkel-Modus: alle Knöpfe und Schilder gut lesbar, Umschalter größer (Baukasten 1.21.2).

## [2.5.0] - 2026-12-03

- Einheitliches MGD-Design mit Hell/Dunkel und Umschalter, Konto-Karte ganz oben (Baukasten 1.21.1).

## [2.4.0] - 2026-12-02

- Neue Karte Konto: Shop mit dem Kundenkonto auf theme.michael-gahn.de verbinden (Baukasten 1.20.0).

## [2.2.0] - 2026-11-28

- Baukasten 1.17.0: Farbwähler, Updater und Weitere Plugins verbessert.

## [2.1.1] - 2026-11-25

- Aktueller Baukasten, einheitliche Version.

## 1.6.0 – 2026-11-24

Diese Version ist eine Brückenversion. Deine Einstellungen und die Anmeldung der Installation bleiben, wie sie sind.

- **Neuer Tab „Übersicht“** unter **Plugins › MGD Barrierefrei**: Info, Updates, weitere Plugins und der Schalter „Installation melden“ auf einer Seite. Der bisherige Tab „Updates“ steckt jetzt in der Übersicht.
- **Neue Ansicht „Weitere Plugins“** im Design der „MGD Plugin-Kollektion“: mit Bildern, Kategorien, Suche, Preis-Filter und einem Fenster „Details“. Die Bilder holt dein Shop-Server selbst von theme.michael-gahn.de. Der Browser lädt keine Bilder von fremden Seiten.
- **Updates** laufen wie bisher: nur auf Klick prüfen, Paket prüfen lassen und selbst in der JTL-Pluginverwaltung hochladen. Es gibt keine stillen Updates.
- **Löschen:** Deinstallierst du das Plugin, wird die Installation bei theme.michael-gahn.de abgemeldet.
- Technik: gemeinsamer Plugin-Baukasten aus dem Pro-Repo unter `plugin/MGD_Barrierefrei/Kit`. Die alten Teile (`UpdateClient`, `Install`, alte Liste) sind nicht mehr angemeldet und fliegen in der Endversion raus.

## 1.5.0 – 2026-11-18

- **Neu: Anmeldung der Installation (Free-Lizenz).** Das Plugin meldet sich einmal bei theme.michael-gahn.de an und danach höchstens einmal am Tag. Gesendet werden nur: Plugin-Name, Version, Shopsystem, die Domain deines Shops und eine zufällige Installations-ID. Keine Besucher-, Kunden- oder Bestelldaten.
- Gemeldet wird beim Installieren, Aktivieren und Updaten und danach höchstens einmal am Tag beim Öffnen des Backends. Nie im Shop-Frontend.
- Ab Werk eingeschaltet. Abschalten kannst du die Meldung jederzeit unter **Plugins › MGD Barrierefrei › Updates**. Dann wird der Eintrag auf der Plattform gelöscht. Das Plugin funktioniert genauso weiter, auch wenn die Plattform nicht erreichbar ist.
- Update-Client neu erzeugt.
- Nach dem Update bitte den Systemcache im Backend leeren.

## 1.4.0 – 2026-11-14

- Gemeinsame Versionsnummer **1.4.0** für alle Produkte von Michael Gahn DESIGN. So sieht man auf einen Blick, welche Fassungen zusammengehören.
- Keine Änderung an den Funktionen.
- Nach dem Update bitte den Systemcache im Backend leeren.

## 1.2.1 – 2026-11-12

- **Fix:** Nach dem Download im Bereich **Updates** stand „geprüft (Signatur, SHA-256, Inhalt)“. Im einfachen Modus gibt es aber keine Signatur. Jetzt steht dort richtig „geprüft (SHA-256-Prüfsumme, Inhalt)“.
- Update-Client neu erzeugt. Sonst keine Änderungen.

## 1.2.0 – 2026-11-11

- **Neu: Bedienhilfe komplett überarbeitet.** Neues Symbol (Person im Kreis) statt Rollstuhl. Der Text daneben erscheint nur, wenn die Maus darüber fährt oder die Tastatur den Button erreicht.
- **Neu:** Besucher wählen selbst **DE oder EN** und **Hell oder Dunkel**. Was beim ersten Besuch gilt, stellst du im Backend ein (Standard-Sprache, Standard-Design). Dazu: englische Beschriftung und „Abstand nach oben“, falls der Button einen Chat-Button verdeckt.
- **Neu:** Jede Funktion hat ein Symbol und ein **(?)**, das kurz erklärt, was sie tut.
- **Neu:** 10 Funktionen, die wirklich wirken: Schriftgröße (90–150 %, auch bei festen Pixel-Schriften), hoher Kontrast, Graustufen, mehr Abstand, lesbare Schrift, Links hervorheben, Fokus sichtbar, Bewegung stoppen (auch Videos), großer Mauszeiger, Lese-Lineal.
- Die Bedienhilfe liegt in einem abgeschirmten Bereich (Shadow DOM). Theme- oder Builder-CSS kann sie nicht mehr verändern.
- Gespeichert wird weiter nur im Browser des Besuchers (localStorage). Frühere Einstellungen der Besucher werden einmalig zurückgesetzt.
- Update-Client neu erzeugt: kein veralteter `curl_close`-Aufruf mehr (PHP 8.5).
- Nach dem Update bitte den Systemcache im Backend leeren.

## 1.1.2 – 2026-11-11

- Doku korrigiert: Der Update-Bereich prüft im einfachen Modus die **Prüfsumme** (SHA-256) und den Inhalt des ZIPs. Eine Signatur gibt es noch nicht. README und Wiki sagen das jetzt richtig.
- Sonst keine Änderungen am Plugin. Nach dem Update bitte den Systemcache im Backend leeren.

## 1.1.1 – 2026-11-10

- **Neu:** Admin-Menüpunkt **Updates**. Dort kannst du prüfen, ob es eine neue Version gibt. Das Plugin lädt ein neues Paket nur auf deinen Klick herunter und prüft es (Signatur, Prüfsumme, Inhalt). Es installiert nie selbst. Die Installation machst du in der JTL-Pluginverwaltung.
- Die Update-Prüfung ist standardmäßig aus. Es gibt keinen Hintergrund-Abruf. Vor dem Einschalten steht ein Datenschutz-Hinweis.
- Der Update-Kanal arbeitet im einfachen Modus: Eine kleine Textdatei auf theme.michael-gahn.de (`plugin-updates/mgd-barrierefrei.json`) nennt Version und SHA-256-Prüfsumme, das ZIP kommt von GitHub, die Prüfsumme wird beim Download nachgerechnet. Das ist eine Prüfsumme, keine Signatur.
- Neu im Plugin-Ordner: `UpdateClient/` (gemeinsamer MGD Update Client) und `update/root-keys.json` (öffentliche Schlüssel, derzeit leer).

## 1.1.0 – 2026-10-27

- **Neu:** Admin-Menüpunkt **Weitere Plugins**. Er zeigt weitere kostenlose Plugins für JTL-Shop 5 aus dem Katalog von theme.michael-gahn.de.
- Die Liste wird sechs Stunden zwischengespeichert. Ist der Katalog nicht erreichbar, läuft der Shop normal weiter. Es wird nichts automatisch installiert.
- Bilder werden nur im Admin geladen und nur, wenn der Katalog welche liefert (derzeit nicht). Im Shop für Besucher wird nichts von theme.michael-gahn.de geladen.
- Nach dem Update bitte den Systemcache im Backend leeren.

## 1.0.0 – 2026-10-23

- Erste kostenlose Version für JTL-Shop 5.7.2 oder neuer.
- Lokale Bedienhilfe und ein kopierbarer Entwurf der Erklärung zur Barrierefreiheit.
- Fertiges Release-ZIP mit SHA-256-Datei.
