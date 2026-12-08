# Testprotokoll – EMH Power Flow v1.0.4 (mit Testhistorie v1.0.3)

**Basis:** Vorherige funktionierende v1.0.2 AutoVisibility; Smart Sync ist nicht enthalten.

## Durchgeführte Prüfungen (Chromium, simulierte Home-Assistant-Zustände)

- `node --check emh-power-flow-card.js`: erfolgreich.
- Custom Elements `emh-power-flow-card` und `emh-power-flow-card-editor` registrieren sich; `window.EMHPowerFlowVersion` zeigt `1.0.3`.
- Grafik und Editor mit zugewiesenen Entitäten werden ohne JavaScript-Ausnahme gerendert.
- Zusatzeinheit der Individual-Kacheln bei einer Hauptleistung von 125 W und einem Schwellenwert von 500 W: **23,5 °C** wird angezeigt, solange `secondary_show_above_enabled` ausgeschaltet ist; eigene Einheit **K** wird als `23,5 K` angezeigt.
- Vier Statuszeilen links oben zeigen Bezeichnung, Entitätszustand und Einheit (z. B. `Außen: 11,25 °C`, `Raum: 23,5 K`).
- Push: PV 3.200 W, Netz-Einspeisung 500 W, Batterieladung 500 W → Hausverbrauch 2.200 W. Anteile: PV-Kometskalierung 2,0; Netz 1,0; Batterie 1,0.
- Push Phase 1: PV aktiv, Netz/Batterie noch verborgen. Phase 2: PV verborgen, Netz und Batterie gleichzeitig aktiv. Richtungen HOME → Netz und HOME → Batterie geprüft.
- Offline-Demo (Desktop und Mobil) mit Push sowie den Szenarien `all` und `empty` ohne Laufzeitfehler gerendert.
- Mobile Kartendarstellung mit vier linken Infowerten und sechs Individual-Kacheln geprüft; die alte automatische Sichtbarkeitsregel bleibt unverändert.

**Grenze der Tests:** Kein tatsächlicher Zugriff auf die Home-Assistant-Installation, keine reale Messung der Performance auf Android-Companion-Geräten. Push ist eine visualisierte Näherung, keine separate Herkunfts- oder Energiemessung.

## Individual-Einheiten und vier linke Infozeilen

Die ergänzten Testfälle im Testbericht unten prüfen beide Zusatzzeilen-Modi und automatische/manuelle Einheiten.


### Unit regression test – Chromium (390 px and 1000 px)

- `secondary_mode: state`: numeric 23.95 with unit_of_measurement °C produces `tt · 23,95 °C`.
- Manual `secondary_unit: °F` overrides sensor °C in state mode.
- Manual `secondary_unit: K` appears even if the sensor has no unit.
- `secondary_mode: entity` continues to work with automatic and manual units.
- Both numeric dot and comma decimal inputs tested in state mode.
- State `on` remains translated as `Ein`, without attaching nonsensical temperature unit.
- Editor change event persists `secondary_unit` to `config.individual[0].secondary_unit`.
- On mobile, `.device-secondary` uses wrapping instead of clipping the unit.
- `window.EMHPowerFlowVersion` = `1.0.3`, JS syntax (`node --check`) valid.
- All cases run in a simulated HA frontend; real Companion App not tested.

## Neue Prüfungen – vier linke Messwerte

- Browserdarstellung mit **320, 390 und 1100 px** erfolgreich.
- Vier unabhängig konfigurierte Entitäten zeigen Werte und automatische bzw. manuelle Einheiten.
- Alle vier Entitätswerte werden in der Schriftstärke **800** dargestellt.
- Infozeilen haben dieselbe Schriftgröße wie LIVE (mobil 10 px, Desktop 11 px).
- Zeilen ohne zugewiesene Entität werden vollständig ausgeblendet.
- Editor: Konfiguration von Zeile 4 einschließlich manuell gesetzter Einheit wird per `config-changed` gespeichert und nach erneutem `setConfig` wiederhergestellt.
- Beide Desktop-/Mobil-Screenshots wurden mit dem echten Card-JavaScript und simulierten HA-Sensoren erstellt.
- Kein Smart-Sync-Code enthalten.

## Korrektur – Info-Badges, Desktop und Mobil

- Container der Infozeilen besitzt eine **explizite Breite**. Frühere `width:max-content`/`max-width:100%`-Abhängigkeit konnte auf Desktop bis auf 0 px zusammenfallen.
- Dieselbe Badgehöhe und Schriftgröße wie LIVE im tatsächlichen Chromium-Layout: **Desktop 34 px/11 px**, **Mobil 30 px/10 px**.
- Die vier Werte bleiben sichtbar, auch bei schmalen Viewports (320/390 px) und breiten Ansichten (1073/1100 px).
- Separates Label normal, Entitätswert fett (800), kleiner blauer Messwertpunkt.
- Browser-Registrierung `emh-power-flow-card` und Version `1.0.3` geprüft.
- Für Desktop-Fallback ist `ha-card` als Blockelement definiert.
- Tatsächliche Home-Assistant-/Companion-App-Ansicht nicht direkt getestet.

## Release-Prüfung v1.0.4

- Die neue Version nutzt **identische Kartenlogik und CSS** wie der zuletzt getestete Stand v1.0.3; nur interne Versionskennung und Release-Dateien sind aktualisiert.
- JavaScript-Syntaxprüfung, Browserregistrierung, Anzeige von vier linken Info-Badges und deren Höhe im Vergleich zu LIVE werden für v1.0.4 erneut ausgeführt.
- Historische v1.0.3-Ergebnisse oben dokumentieren die ursprünglichen Browsertests; sie sind nicht als Test einer realen Home-Assistant-Installation zu verstehen.
- Die aktualisierte Release-Datei wird auf Smart-Sync-Freiheit, ZIP-Integrität und feste HACS-Dateinamen geprüft.

### Verifizierte Release-Ergebnisse

- Browser: 320, 390, 1073 und 1100 px erfolgreich; vier Infoanzeigen mit derselben Höhe/Schriftgröße wie LIVE, kein abgeschnittener Wert.
- `window.EMHPowerFlowVersion` zeigt in allen vier Fällen `1.0.4`.
- Eigenständige HTML-Demo lädt das eingebettete v1.0.4-JavaScript und rendert die Card ohne JavaScript-Fehler.
- HACS-ZIP und JavaScript-ZIP geprüft; Syntax `node --check` gültig.
