# Installation – EMH Power Flow Card v1.0.4

## Über Marketplace (Home Assistant 2026.11+)

1. Öffne **Einstellungen → Marketplace → ⋮ → Add from link**.
2. Gib die **öffentliche GitHub-URL** deines Repositories ein.
3. Installiere die Card als Dashboard-Element und lade das Dashboard neu.
4. Füge eine neue Karte mit dem Typ `custom:emh-power-flow-card` hinzu.

Die Card ist zunächst ein **benutzerdefiniertes** Repository, nicht automatisch im allgemeinen Katalog.

## Über HACS

HACS → Benutzerdefinierte Repositories → GitHub-Repository-URL → **Dashboard** → installieren.

## Manuell

- `emh-power-flow-card.js` nach `/config/www/` kopieren.
- Unter **Einstellungen → Dashboards → Ressourcen** als **JavaScript-Modul** eintragen:
  `/local/emh-power-flow-card.js?v=1.0.4`
- Dashboard neu laden. Alle alten EMH Power Flow-Ressourcen entfernen.

## Kontrolle

```javascript
window.EMHPowerFlowVersion // '1.0.4'
customElements.get('emh-power-flow-card') // registrierte Custom-Element-Klasse
```

Bei doppelter Registrierung ausschließlich den aktuellen Ressourcenpfad verwenden. Für Veröffentlichung, Release und Installationsbadge siehe [PUBLISHING.md](PUBLISHING.md).

## Funktionsumfang und Hinweise zu v1.0.4

Das Update ist kompatibel mit bestehenden v1.0.2-YAML-Konfigurationen. **Smart Sync wurde nicht übernommen.**
Push lässt sich im Editor unter **Animation → Animationsart → Push** aktivieren. Für die vier zusätzlichen Messwertzeilen links oben den Bereich **Sichtbarkeit** öffnen und Namen, Entitäten und optionale Einheiten eintragen. Individual-Zusatzeinheiten gelten im Modus **Numerischer Sensorwert** und bei numerischen **Entitätszuständen**.

Die Resource-URL bei manueller Installation lautet `/local/emh-power-flow-card.js?v=1.0.4`. Bei HACS bleibt der Ressourcen-Dateiname `emh-power-flow-card.js` unverändert.
