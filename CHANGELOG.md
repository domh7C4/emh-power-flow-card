# Changelog

## [1.0.4] – Vier Status-Badges und Einheitenanzeige stabilisiert

- Der zuletzt korrigierte Stand mit **vier frei konfigurierbaren Infoanzeigen links oben** ist als eigenständige Release-Version veröffentlicht.
- Info-Badges verwenden dieselbe Höhe und Schriftgröße wie LIVE, mit normaler Beschriftung, **fettem Messwert** und definierter Containerbreite auf Desktop und Mobilgeräten.
- Korrigierte Einheitenanzeige der Individual-Zusatzwerte (`secondary_mode: entity` und numerischer `secondary_mode: state`), sowohl automatisch als auch mit manueller Einheit.
- Die **Push-Animation**, automatisches Ein-/Ausblenden der Hauptzweige und die bisherige mobile Anordnung bleiben erhalten.
- **Keine Smart-Sync-Engine.** Keine neue Sensorzuordnung notwendig; Dateiname und Custom-Card-Typ bleiben unverändert.
- Interne Versionskennung und HACS-/GitHub-Dokumentation auf `1.0.4` aktualisiert.

## [1.0.3] – Push-Animation, korrigierte Individual-Einheiten und vier linke Infozeilen

- **Darstellungsfix für vier Infozeilen:** dieselbe Badge-Höhe, Schriftgröße und Form wie LIVE; bessere Abstände zwischen Bezeichnung und fettem Messwert.


- **Basierend auf v1.0.2 ohne Smart Sync.** Keine Synchronisierung oder Glättung enthalten.
- Neue Animationsart **Push**: eingehende Quellkometen nach HOME, anschließend gleichzeitige ausgehende Kometen zu Netz (Einspeisung) und Batterie (Ladung); Größen proportional zum Anteil in jeder Flussphase. Bei 100 % doppelte Standard-Kometgröße, bei 50/50 je Standardgröße.
- Individual-Zusatzsensoren: fehlerhafte Unterdrückung unterhalb der Leistungsschwelle korrigiert, wenn `secondary_show_above_enabled: false`; automatische/manuelle Einheitenanzeige und Dezimaldarstellung verbessert.
- Vier frei konfigurierbare Messwertzeilen links oben (`display.top_left_1_*` bis `display.top_left_4_*`) mit Name, Entität und optionaler Einheit; unabhängig von LIVE rechts oben.
- Aktualisierte Anleitung und Offline-Demo; bewährte Autovisibilität und Hausbilanz aus v1.0.2 beibehalten.

- Linke Informationsanzeigen jetzt in **LIVE-Pillenoptik** mit **fetten Werten** und gleicher Schriftgröße wie LIVE. Alle vier Zeilen besitzen einzeln Name, Entität und optionale Einheit.
- Für Individual-Zusatzzeilen werden automatische bzw. manuelle Einheiten sowohl bei `secondary_mode: entity` als auch bei numerischen `secondary_mode: state` unterstützt.
- Textzustände bleiben unverändert, längere Zusatzwerte dürfen auf schmalen Kacheln umbrechen.
- **Keine Smart-Sync-Engine.**

## [1.0.2] – Vollständige automatische Zweigerkennung

- Alle zu einem Haupt-Knoten gehörenden Entitäten werden für die Sichtbarkeit berücksichtigt, auch Ring-, Warn- und Status-Entitäten.
- Keine manuelle Knoten-deaktivieren-Option; alte `show`-Einträge werden ignoriert.
- Nur bei vollständig leerer Konfiguration eines Energiezweigs verschwinden Kreis, Ring, Verbindung und Animation.
- Editor-Kacheln heißen PV, NETZ, BATTERIE und HOME.
- Funktionalität der bisherigen v1.0.1-Demo und Darstellung beibehalten.


## [1.0.1] – Automatische Sichtbarkeit & reale Browser-Demo

- Haupt-Kacheln im Editor als **PV**, **NETZ**, **BATTERIE**, **HOME** bezeichnet.
- Manuellen Schalter für die Sichtbarkeit dieser vier Haupt-Kacheln entfernt.
- PV-/Netz-/Batteriezweige erscheinen nur bei konfigurierten zugehörigen Entitäten; beim Speicher wird auch die SOC-Entität berücksichtigt.
- HOME nur mit mindestens einer Quelle oder einem direkt konfigurierten Hausverbrauchssensor.
- Verbindungen und Partikel ausgeblendeter Zweige verschwinden mit den Kacheln.
- Neue Karten starten ohne vorausgewählte Entitäten und ohne Individual-Kacheln.
- Interaktive Offline-Demo anhand des unveränderten Karten-Renderings mit fiktiven Zuständen und Original-Screenshots für Desktop und Mobil.

## [1.0.0] – Erste öffentliche Veröffentlichung

- Interaktive Energieflussanzeige mit farbigen Leistungsringen und Hausverbrauchsbilanz.
- Bis zu sechs Individual-Kacheln, Animationen und responsive Darstellung.
- Grafischer Editor, HACS-Unterstützung, GPL-3.0-only und optionale Spendenlinks.
