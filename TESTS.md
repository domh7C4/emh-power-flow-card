# Testprotokoll – EMH Power Flow v1.0.3

**Basis:** Vorherige funktionierende v1.0.2 AutoVisibility; Smart Sync ist nicht enthalten.

## Durchgeführte Prüfungen (Chromium, simulierte Home-Assistant-Zustände)

- `node --check emh-power-flow-card.js`: erfolgreich.
- Custom Elements `emh-power-flow-card` und `emh-power-flow-card-editor` registrieren sich; `window.EMHPowerFlowVersion` zeigt `1.0.3`.
- Grafik und Editor mit zugewiesenen Entitäten werden ohne JavaScript-Ausnahme gerendert.
- Zusatzeinheit der Individual-Kacheln bei einer Hauptleistung von 125 W und einem Schwellenwert von 500 W: **23,5 °C** wird angezeigt, solange `secondary_show_above_enabled` ausgeschaltet ist; eigene Einheit **K** wird als `23,5 K` angezeigt.
- Zwei Statuszeilen links oben zeigen Bezeichnung, Entitätszustand und Einheit (z. B. `Außen: 11,25 °C`, `Raum: 23,5 K`).
- Push: PV 3.200 W, Netz-Einspeisung 500 W, Batterieladung 500 W → Hausverbrauch 2.200 W. Anteile: PV-Kometskalierung 2,0; Netz 1,0; Batterie 1,0.
- Push Phase 1: PV aktiv, Netz/Batterie noch verborgen. Phase 2: PV verborgen, Netz und Batterie gleichzeitig aktiv. Richtungen HOME → Netz und HOME → Batterie geprüft.
- Offline-Demo (Desktop und Mobil) mit Push sowie den Szenarien `all` und `empty` ohne Laufzeitfehler gerendert.
- Mobile Kartendarstellung mit zwei linken Infowerten und sechs Individual-Kacheln geprüft; die alte automatische Sichtbarkeitsregel bleibt unverändert.

**Grenze der Tests:** Kein tatsächlicher Zugriff auf die Home-Assistant-Installation, keine reale Messung der Performance auf Android-Companion-Geräten. Push ist eine visualisierte Näherung, keine separate Herkunfts- oder Energiemessung.
