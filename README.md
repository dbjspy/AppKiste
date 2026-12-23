# AppKiste

AppKiste ist als eigenständiger Node.js-Plattformkern für mehrere unabhängige Anwendungen geplant. Sie verbindet Anmeldung, Organisationen, App-Auswahl und Systemverwaltung über eine versionierte Integrationsschnittstelle.

## Projektstand

Die [Roadmap](docs/APPKISTE_ROADMAP.md) beschreibt Zielarchitektur, zehn Arbeitspakete, Abnahmekriterien, Einzelprompts und Masterprompt. Die Umsetzung erfolgt schrittweise. Die beschriebenen Funktionen sind Zielumfang und gelten erst nach erfolgreicher Prüfung als implementiert.

## Architektur

- **AppKiste** verwaltet Plattformidentitäten, Organisationen, App-Freigaben und Systemadministration.
- **Fachanwendungen** behalten ihre Daten und Geschäftslogik. Sie unterstützen eigenständigen Betrieb und die Anbindung an AppKiste.
- **Integration** erfolgt über einen dokumentierten, versionierten Vertrag und einen etablierten OIDC-Identitätsanbieter.

BelegKiste und ImmoKiste sind mögliche Integrationspartner. Ihre Fachentwicklung und Portierung erfolgen in eigenen Projekten. Weitere Anwendungen können denselben Vertrag verwenden.

## Oberfläche

Geplant sind ein dunkelblauer Bereich mit App-Kacheln in zwei Spalten und ein helles Anmeldeformular. Direkte App-Adressen bestimmen das Anmeldeziel. Auf der Plattform wird die letzte erfolgreich besuchte App vorgewählt, sonst der Systemstandard. Die Browserpräferenz gewährt keine Rechte.

Der App-Wechsler bleibt in den Fachanwendungen erreichbar. Systemeinstellungen und Standard-App werden zentral verwaltet.

## Entwicklungsregeln

Die Roadmap beschreibt gemeinsame Regeln für Architektur, UI-Tokens, Komponenten, Tests und sichere Mandantentrennung. AppKiste ist Eigentümer der Plattformdienste. Ein eigenes KisteCore-Repository wird erst bei Bedarf für unabhängig versionierte gemeinsame Pakete erwogen.

Vor Änderungen vorhandene AGENTS.md und projektspezifische Regeln lesen. Bestehende Arbeit erhalten, Tests dokumentieren und keine Produktionsdaten für Entwicklung verwenden.

## Einstieg

```bash
git clone https://github.com/dbjspy/AppKiste.git
cd AppKiste
```

Für die Umsetzung mit Codex im Projektverzeichnis:

```bash
codex "Lies docs/APPKISTE_ROADMAP.md und die geltenden Projektregeln. Führe den Masterprompt aus, beginnend mit AK-01. Dokumentiere je Arbeitspaket Änderungen, Tests und offene Risiken."
```

Für Claude Code kann derselbe Auftrag als Nachricht verwendet werden. Die detaillierten Prompts stehen in der Roadmap.

## Lokaler Betrieb

Ports, Hostnamen und Reverse Proxy werden im Rahmen der Roadmap festgelegt und konfiguriert. Vorgesehene lokale Namen sind appkiste.local und die konfigurierten Adressen der Fachapps. Lokale Namensauflösung und TLS erfordern eine passende Einrichtung.

Start-, Build-, Test- und Wiederherstellungsbefehle werden mit der Implementierung ergänzt.

## Dokumentation

- [Integrationsroadmap und Ausführungsprompts](docs/APPKISTE_ROADMAP.md)

## Verbindliche UI-Referenz

![AppKiste Anmeldeseite mit zwei Kachelspalten](docs/assets/appkiste-login-reference.jpg)

Das Bild ist die visuelle Referenz für AK-04. Responsive Verhalten, Fokus und Zustände folgen dem gemeinsamen UI-Standard.
