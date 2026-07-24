# NaviX

**Jede App. Eine Tastatur.** NaviX ist eine tastaturorientierte Navigationsschicht für macOS. Sichtbare Steuerelemente erhalten kurze Labels; Oberflächen lassen sich nach Namen durchsuchen, Scrollbereiche direkt steuern und mit Universal Grid auch ohne semantische Elemente bedienen.

[English (Standard)](README.md) · [简体中文](README.zh-CN.md) · **Deutsch** · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Weitere Sprachen](README.md#navix)

## Kostenlos testen

- macOS 13+ auf Apple silicon und Intel
- Sieben Tage kostenlos, keine Kreditkarte
- Beginn bei der ersten Online-Aktivierung auf diesem Mac
- Einmalkauf nach dem Test

[Neueste Version laden](https://github.com/RainLib/NaviX/releases/latest) · [Produktwebsite öffnen](https://navix-keyboard.houshuai0816.chatgpt.site)

## Dein erster Befehl

1. NaviX öffnen und **Bedienungshilfen** sowie **Eingabeüberwachung** erlauben.
2. In einer beliebigen App `⇧⌘Space` drücken, um Labels anzuzeigen.
3. Label tippen; `Return` / `Space` bestätigt, `Esc` schließt.

## Standardkürzel

| Absicht | Kürzel | Wirkung |
| --- | --- | --- |
| Labels anzeigen | `⇧⌘Space` | Markiert bedienbare Elemente im aktuellen Fenster. |
| Suchen | `⇧⌘F` | Findet ein Element nach seinem Namen. |
| Scrollen | `⇧⌘J` | Wählt und steuert den richtigen Scrollbereich. |
| Universal Grid | `⇧⌘K` | Erreicht jede Koordinate. |
| App-Rad | `⇧⌘A` | Öffnet oder wechselt angeheftete Apps. |

### Tasten innerhalb der Modi

- **Labels:** Label tippen; Kandidat mit `↑` / `↓` oder `Control-N` / `Control-P` wechseln; mit `Return` / `Space` bestätigen; `Esc` abbrechen.
- **Suche:** Namen tippen und `Return`; `/` öffnet die Suche; `Tab` / `Shift-Tab` wechselt Displays.
- **Scrollen:** `H J K L`, `U D`, `gg` / `G`; `Shift` beschleunigt; `Tab` oder `1–9/0` wechselt den Bereich.
- **Raster:** bis zu drei Buchstaben; `Backspace` geht eine Ebene zurück; `Return` / `Space` klickt die Mitte.
- **Aktionen:** `;` in Labels öffnet Rechtsklick, Doppelklick, Command-click und Klickketten.

Kürzel sind in den Einstellungen änderbar; Konflikte werden abgelehnt.

## Funktionsweise und Datenschutz

NaviX bevorzugt macOS Accessibility und verbindet sichtbare Chromium-Elemente. Mission Control, Dock, Vollbild-Spaces und mehrere Displays werden unterstützt. Ohne erkannte Elemente öffnet Universal Grid automatisch. Normale Navigation wird lokal auf dem Mac verarbeitet.

[Datenschutz](https://github.com/RainLib/NaviX/blob/main/PRIVACY.md) · [Sicherheit](https://github.com/RainLib/NaviX/blob/main/SECURITY.md)

## Über dieses Repository

Navix-Intro enthält ausschließlich öffentliche Produktinformationen, Bedienungsanleitungen und Issue-Vorlagen. Website-Quellcode, Zahlungsintegration, Test- und Lizenzdienste, Signaturcode, Zugangsdaten und interne Betriebsunterlagen bleiben in separaten NaviX-Projektrepositories außerhalb dieses Einführungsrepositories.

## Feedback

[Fehler melden](https://github.com/RainLib/Navix-Intro/issues/new?template=bug_report.yml) · [Funktion vorschlagen](https://github.com/RainLib/Navix-Intro/issues/new?template=feature_request.yml) · [Alle Issues](https://github.com/RainLib/Navix-Intro/issues)

Bitte vor dem Erstellen eines Issues [CONTRIBUTING.md](CONTRIBUTING.md) lesen. Sicherheitslücken nicht öffentlich melden, sondern die NaviX-[Sicherheitsrichtlinie](https://github.com/RainLib/NaviX/blob/main/SECURITY.md) befolgen. Die macOS-Version befindet sich in der Validierung vor Veröffentlichung; Windows ist in Entwicklung.
