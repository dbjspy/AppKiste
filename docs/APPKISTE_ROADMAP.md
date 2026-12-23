# AppKiste · Roadmap für den Plattformkern

## Ziel und Umfang

AppKiste ist ein eigenständiges Node.js-Projekt für die Anmeldung, die Auswahl verfügbarer Anwendungen und die zentrale Systemverwaltung. Die Plattform kann beliebige eigenständige Fachanwendungen anbinden. BelegKiste ist ein möglicher erster Integrationspartner. ImmoKiste ist ein möglicher weiterer Partner. Die Fachlogik, Portierung und Entwicklung dieser Anwendungen gehören zu ihren eigenen Projekten und sind außerhalb dieser Roadmap.

Jede Fachapp darf eigenständig betrieben werden. Im Plattformbetrieb nutzt sie die vereinbarte Identitäts- und Integrationsschnittstelle. AppKiste führt keine fachlichen Rechnungs- oder Immobiliendaten. Eine neue App soll ohne Änderung am Plattformkern für jede einzelne Fachfunktion angebunden werden können.

## Zielbild

- Eigenes Repository AppKiste, Node.js mit festgeschriebener Laufzeit und Lockdatei.
- Plattformdienste für Identität, Organisationen, Mitgliedschaften, App-Freigaben, Systemverwaltung und Audit.
- App-Register für bekannte, konfigurierte Anwendungen mit stabiler ID, Name, Icon, Zieladresse und Versions-/Kompatibilitätsangaben.
- Gemeinsame Anmeldung über einen geprüften Identitätsanbieter und einen standardisierten OIDC-Vertrag. Fachapps prüfen eigene Fachrechte.
- Lokale Entwicklungsadressen über einen Reverse Proxy. Hostnamen, Ports und TLS sind konfigurierbar. Bestehende Portbelegungen vor Vergabe prüfen. Für lokale Namen .test prüfen, da .local mit mDNS kollidieren kann.
- Keine Ausführung beliebiger fremder Plugins im Plattformprozess.

## Oberfläche und Startverhalten

Die Anmeldung erhält links einen dunkelblauen Bereich mit AppKiste-Logo und zwei Spalten auswählbarer App-Kacheln. Rechts steht das helle Anmeldeformular mit E-Mail, Passwort, Sichtbarkeitsschalter und Wiederherstellung. Aktive Kachel erhält Rahmen und Häkchen. Auf kleinen Bildschirmen stehen Auswahl und Formular untereinander. Tastatur und Screenreader müssen die Auswahl bedienen können.

Ein direkter App-Aufruf hat Vorrang. Beim Aufruf von AppKiste wird die zuletzt erfolgreich geöffnete App vorgewählt, falls sie verfügbar ist. Sonst gilt die systemweite Standard-App. Fehlt diese, bleibt die Auswahl offen. Vorwahl führt zu keiner automatischen Anmeldung. Nur die App-ID wird im Browser gespeichert. Sie ist keine Berechtigung. localStorage ist je Origin getrennt. Für Besuche auf anderen Hosts braucht es einen abgesicherten Rückweg oder eine serverseitige Präferenz mit Synchronisierung. Ungültige Werte werden ignoriert. Nach Anmeldung werden Berechtigungen geprüft.

Der App-Wechsler befindet sich oben links in den Fachapps. Er zeigt die aktive App und erlaubte Ziele. Plattformübersicht und Systemverwaltung bleiben direkt erreichbar. Änderungen in offenen Fachformularen werden vor einem Wechsel geschützt.

## Sicherheit und Daten

AppKiste verwaltet Organisationszugehörigkeit, App-Freigaben und Systemrollen. Fachapps verwalten ihre fachlichen Daten und Rechte. Die Zuordnung von Identitäten erfolgt über stabile verifizierte Kennungen, niemals allein über gleiche E-Mail-Adressen. Bestehende Konten werden nur mit geprüfter Zuordnung übernommen.

OIDC Authorization Code mit PKCE, state, nonce, exakte erlaubte Redirect-URIs, geprüfte Issuer/Audience/Signatur und sichere hostgebundene Sitzungen vorsehen. Keine Tokens oder Passwörter in localStorage. CSRF, Sitzungsablauf, Sperrung, Abmeldung und Widerruf prüfen. Systemadministration besonders schützen, MFA und Notfallzugang konzipieren. Bei Ausfall des zentralen Anbieters kein stiller Rückfall auf lokale Anmeldung. Geheimnisse getrennt verwalten. Keine personenbezogenen Daten in Testprotokollen.

## Aufgaben und Abnahmen

Alle Aufgaben beginnen OFFEN. Ergebnisse je Aufgabe mit Commit, Testbefehl, Ergebnis, offenen Risiken und Rückfallweg dokumentieren. Freigaben beziehen sich auf den tatsächlich geprüften Stand.

### AK-01 · Bestand und Entscheidungen
Repository-Zugriff und vorhandenen Code prüfen, lokale Änderungen erhalten. Architekturentscheidungen zu Identitätsanbieter, Datenbank, Hostnamen, Betriebsarten und Versionsvertrag dokumentieren. Bedrohungsmodell und Rückfallweg erstellen.
Abnahme: Entscheidungen und offene Punkte nachvollziehbar, keine produktiven Daten verändert.

### AK-02 · Projektgrundlage
Eigenständiges Node.js-Projekt mit Konfiguration, Lockdatei, Datenbankmigrationen, Healthcheck, Fehlerbehandlung, strukturierten bereinigten Logs und CI aufsetzen. Entwicklungs-, Test- und Produktionskonfiguration trennen.
Abnahme: Frischer Start, isolierte Tests und Build reproduzierbar.

### AK-03 · App-Register und Verträge
Schema für App-ID, Name, Icon, erlaubte Zieladresse, Verfügbarkeit und Kompatibilität definieren. Systemweite Aktivierung und Freigabe je Organisation serverseitig prüfen. Registrierung und Deaktivierung testen. Ziele ausschließlich aus kontrollierter Konfiguration übernehmen.
Abnahme: Ein zweiter Testadapter lässt sich ohne neue fachliche Kernlogik registrieren. Unbekannte oder gesperrte Ziele werden abgewiesen.

### AK-04 · Anmeldeseite und Auswahl
Split-Layout mit zwei Kachelspalten, Auswahlzustand, Passwortanzeige, Fehlern und Wiederherstellung umsetzen. Startpriorität, lokale Präferenz und Origin-Grenzen wie oben berücksichtigen. Barrierearme und responsive Darstellung prüfen.
Abnahme: Desktop, Tablet, Smartphone, Tastatur, direkte Ziele, leerer Bestand und ungültige Präferenz geprüft.

### AK-05 · Identität und Sitzungen
Geprüften Identitätsanbieter anbinden. Login, Logout, Sitzungserneuerung, Sperrung, Wiederherstellung und MFA für Administration einrichten. Redirects und Tokens validieren. Geheimnisse rotierbar halten.
Abnahme: Positiv- und Negativtests für abgelaufene Sitzungen, falsche Ziele, manipulierte Tokens, CSRF und gesperrte Konten bestehen.

### AK-06 · Organisationen und Rechte
Organisationen, Mitgliedschaften, Systemrollen und App-Freigaben implementieren. API-Zugriffe serverseitig prüfen. Kontenübernahme mit Vorschau und expliziter Zuordnung vorbereiten.
Abnahme: Zwei Organisationen mit unterschiedlichen Rollen bleiben isoliert. Änderungen und Ablehnungen sind überprüfbar.

### AK-07 · Systemverwaltung
Geschützte Oberfläche für Standard-App, App-Freigaben, Organisationen, Benutzer, Systemrollen und Audit erstellen. Zustandsübersicht und Konfigurationsprüfung ergänzen. Systemweite Änderungen protokollieren.
Abnahme: Nichtadministratoren können auch direkt per API keine Systemänderung ausführen. Standard-App und Freigaben wirken nachweislich.

### AK-08 · Integrationsschnittstelle
Dokumentierten versionierten Vertrag für Anmeldung, Organisationskontext, App-Freigaben, Rücksprung und Abmeldung bereitstellen. Beispieladapter als unabhängige Testapp bauen. Fachapps entscheiden selbst über lokale Fachrechte und können optional einen lokalen Identitätsanbieter nutzen.
Abnahme: Zwei Testapps funktionieren über SSO und separat. Direkte Links, Wechsel, Rechteentzug und Ausfall des Anbieters sind getestet. Kompatibilitätsmatrix vorhanden.

### AK-09 · Lokaler und produktionsnaher Betrieb
Reverse Proxy, konfigurierbare Ports, DNS/TLS, Healthchecks und Start-/Stop-Anleitung dokumentieren. Sicherung von Plattformdaten und Identitätskonfiguration, Wiederherstellung auf frischer Umgebung, Aufbewahrung und Schlüsselrotation prüfen. Monitoring und Wiederanlauf ergänzen.
Abnahme: Restore und Versionsrückfall in isolierter Umgebung nachgewiesen. Betriebsanleitung enthält Zuständigkeiten und Grenzen.

### AK-10 · Abnahme und Übergabe
Gesamte Sicherheits-, UI-, Integrations- und Betriebsmatrix ausführen. Fehler beheben, Versionsvertrag und Bedien-/Integrationshandbuch veröffentlichen. Marken- und Datenschutzprüfung als gesonderte Freigaben festhalten.
Abnahme: Keine kritischen Sicherheits- oder Datenintegritätsfehler, nachvollziehbarer Build und dokumentierte Freigabeentscheidung.

## Pausenpunkt BelegKiste

Vor weiteren Arbeiten an einer eigenen zentralen Systemverwaltung oder Modulregistrierung in BelegKiste die Schnittstellenentscheidung treffen. Im dortigen Plan betrifft das besonders TASK-010, TASK-025 bis TASK-027 und die plattformweiten Anteile von TASK-028 bis TASK-032. Fachliche Fehlerbehebung, Sicherheitskorrekturen und Datenintegrität können weitergehen. Bestehende Prüfungen TASK-021 und TASK-024 anhand des aktuellen Stands abschließen. Umfang und tatsächlichen Status im BelegKiste-Projekt erneut prüfen.

Nach erfolgreichem Integrationsnachweis mit einer Fachapp, bestandenen Regressionstests und Rückfallprobe kann BelegKiste ihre Fachentwicklung fortsetzen. Weitere Apps müssen dafür noch nicht integriert sein. Änderungen in Fachapp-Repositories erfolgen nur nach jeweiliger Freigabe.

## Weitere Grundlagen

- Verantwortliche für Plattformbetrieb, Datenschutz, Sicherheitsvorfälle und Versionskompatibilität festlegen.
- Lizenz und Wartungskosten des Identitätsanbieters bewerten.
- Datenklassifikation, Aufbewahrung, Wiederanlaufziele und Backup-Schlüssel dokumentieren.
- Produktionsdomains und Markenname vor Vermarktung prüfen.
- CI, Testdaten, Freigabeprozess und getrennte Umgebungen einrichten.
- Integrationsvertrag und Beispieladapter als veröffentlichbare Entwicklerdokumentation pflegen.

## Gemeinsame Regeln und KisteCore

Ein zusätzliches KisteCore-Repository ist zunächst nicht nötig. AppKiste bleibt Eigentümer der Plattformdienste. Gemeinsame Entwicklungsregeln und Design-Tokens werden zunächst versioniert in einem klar abgegrenzten Bereich von AppKiste gepflegt. Fachapps übernehmen veröffentlichte Versionen über ein Paket oder einen versionierten Regelstand. Keine Laufzeitabhängigkeit von einem laufenden AppKiste-Server für den eigenständigen Betrieb schaffen.

Ein eigenes KisteCore-Repository lohnt sich, wenn mehrere Projekte tatsächlich dieselben unabhängig versionierten UI-Komponenten oder Bibliotheken benötigen und deren Veröffentlichung getrennt von AppKiste erfolgen soll. Dann nur gemeinsam genutzte, fachneutrale Pakete auslagern. Identitäten, Organisationen und App-Freigaben bleiben Zuständigkeit von AppKiste. Keine zweite Plattform bauen.

Als Ausgangspunkt die vorhandenen Regeln aus BelegKiste prüfen, insbesondere AGENTS.md, UI_RULES.md, ARCHITECTURE.md, MODULES.md und TESTING.md. Die Übernahme als gemeinsamen Standard ausdrücklich dokumentieren. BelegKiste bleibt bis zur freigegebenen Übernahme unverändert. Gemeinsame Regeln erhalten Versionsnummer, Änderungsverlauf und Kompatibilitätsangaben.

Verbindliches Vorgehen für alle Projekte

- Vor Änderungen Projektregeln und betroffene Module lesen. Vorhandene Komponenten, Fachregeln und Tests suchen.
- Klare Zuständigkeiten und benannte Schnittstellen festlegen. Keine zyklischen Abhängigkeiten oder kopierten Geschäftsregeln.
- Tests vor oder zusammen mit der Änderung ergänzen. Tatsächliche Ergebnisse und offene Prüfungen dokumentieren.
- Gemeinsame UI-Tokens, Komponenten, Formulare, Tabellen, Dialoge, Auswahlkacheln und Fokuszustände verwenden. Keine parallelen Komponentenfamilien oder lokalen Farbdefinitionen.
- Navigation innerhalb jeder Fachapp bleibt deren eigener Vertrag. AppKiste ergänzt den App-Wechsel, ohne eine zusätzliche globale Ebene in den Fachseiten zu erzwingen.
- Desktop, Tablet, Smartphone und Tastatur prüfen. Ungespeicherte Eingaben schützen. Bei fehlender Browserprüfung den Umfang offen nennen.
- Mandantentrennung und Rechte im Backend prüfen. Daten und bestehende URLs erhalten. Schemaänderungen über neue Migrationen mit Sicherung und Wiederherstellung.
- Keine Geheimnisse, echten personenbezogenen Daten oder Produktionszugriffe in Tests. Keine produktiven Änderungen oder externen Veröffentlichungen ohne Auftrag.

## Einzelprompts für Sonnet 5.5

Jeder folgende Prompt ist einzeln ausführbar. Den jeweiligen Projektpfad und die Roadmap im Arbeitskontext bereitstellen. Die gemeinsamen Regeln oben gelten bei jedem Auftrag.

### AK-01 · Bestand und Architektur

Du arbeitest ausschließlich am freigegebenen AppKiste-Projekt. Lies AGENTS.md und APPKISTE_ROADMAP.md sowie vorhandene Architektur-, UI- und Testregeln. Prüfe Repository, Branch, Commit und lokale Änderungen. Erhalte fremde Änderungen. Erfinde keinen vorhandenen Projektstand.

1. Inventarisiere vorhandenen Code, Startbefehle, Datenhaltung und Abhängigkeiten. Prüfe, welche Regeln aus BelegKiste als gemeinsamer Standard geeignet sind.
2. Dokumentiere Entscheidungen zu OIDC-Anbieter, lokalen und zentralen Sitzungen, Organisationszuordnung, App-Register, Hosts und Ports.
3. Definiere die Grenze zwischen Plattformdiensten und Fachapps sowie die Voraussetzungen für ein späteres KisteCore-Paket.
4. Erstelle ein Bedrohungsmodell für Anmeldung, Rechte, Redirects und Systemadministration. Beschreibe Migration und Rückfall.
5. Liefere Entscheidungsdokumente, offene Fragen und einen überprüfbaren Arbeitsstand. Ändere in diesem Paket keinen Anwendungscode.

### AK-02 · Projektgrundlage

Lies Projektregeln, Roadmap und Entscheidungen aus AK-01. Prüfe vorhandenen Code und ergänze nur fehlende Grundlagen.

1. Richte eine versionierte Node.js-Laufzeit, Lockdatei, klare Module für HTTP, Fachregeln und Persistenz sowie validierte Umgebungskonfiguration ein.
2. Erstelle Datenbankmigrationen, Healthcheck und bereinigte strukturierte Fehlerprotokolle. Trenne Entwicklungs-, Test- und Produktionskonfiguration.
3. Übernimm die vereinbarten UI-Tokens und Komponentenregeln. Dokumentiere deren Herkunft und Version.
4. Ergänze CI und isolierte Tests. Prüfe einen frischen Start, Build und Migration auf einer temporären Datenbank.
5. Liefere geänderte Dateien, Testbefehle, Ergebnisse und bekannte Einschränkungen. Keine produktive Datenbank öffnen.

### AK-03 · App-Register

Lies Projektregeln und AK-01/02. Implementiere ein zentrales Register für bekannte Apps.

1. Definiere validierte stabile IDs, Namen, Icons, kontrollierte Zieladressen, Version und Aktivierungsstatus.
2. Trenne systemweite Aktivierung von Freigaben je Organisation und Benutzer. Erzwinge sie serverseitig.
3. Liefere eine lesende Schnittstelle für den App-Wechsler. Erlaube keine beliebigen Redirect-Ziele.
4. Teste doppelte IDs, falsche Ziele, deaktivierte Apps, fehlende Rechte und zwei unabhängige Testadapter.
5. Dokumentiere Schema und Erweiterung einer App. Halte die Fachlogik außerhalb des Registers.

### AK-04 · Anmeldung und App-Kacheln

Lies UI_RULES.md beziehungsweise den versionierten gemeinsamen UI-Standard und vorhandene Komponenten. Verwende den gewählten Entwurf mit dunkler linker Fläche und hellem Formular rechts.

1. Zeichne zwei Spalten skalierbarer App-Kacheln mit Icon, Name, sichtbarem Auswahlzustand und Fokus.
2. Ergänze E-Mail, Passwort, Sichtbarkeit, Fehlerzustände und Wiederherstellung über den vorgesehenen Identitätsanbieter.
3. Priorität ist direktes App-Ziel, gültige zuletzt erfolgreich geöffnete App, Systemstandard, dann freie Auswahl. Beachte getrennte Browser-Origins. Speichere nur die App-ID.
4. Prüfe Tastatur, Screenreader-Beschriftung, mobile Anordnung und fehlende Apps. Halte die Plattformübersicht erreichbar.
5. Führe UI- und Browserprüfungen durch und dokumentiere nicht ausführbare Prüfungen.

### AK-05 · Identität

Lies die Architekturentscheidungen und Sicherheitsregeln. Nutze eine etablierte OIDC-Implementierung.

1. Konfiguriere Authorization Code mit PKCE, state, nonce und exakt erlaubten Redirect-URIs.
2. Prüfe Issuer, Audience, Signatur und Ablauf. Nutze sichere hostgebundene serverseitige Sitzungen.
3. Implementiere Abmeldung, Sperrung, Wiederherstellung und MFA für Systemadministratoren gemäß Architekturentscheidung.
4. Teste manipulierte Rücksprünge, CSRF, ungültige Tokens, Ablauf und Ausfall des Anbieters. Kein stiller lokaler Anmeldefallback im Plattformbetrieb.
5. Dokumentiere Sitzungslebenszyklus, Schlüsselrotation und sichere Betriebsparameter ohne Geheimnisse.

### AK-06 · Organisationen und Rechte

Lies Projektregeln und Identitätsvertrag. Verwende stabile verifizierte Identitätskennungen.

1. Implementiere Organisationen, Mitgliedschaften, Systemrollen und App-Freigaben mit klaren Datenbankbeziehungen.
2. Prüfe bei jeder geschützten API Identität, Organisationsmitgliedschaft und nötige Rechte.
3. Plane Kontenzuordnung mit Vorschau und expliziter Bestätigung. Gleiche E-Mail-Adressen dürfen keine automatische Zusammenführung auslösen.
4. Teste zwei Organisationen, Rollenwechsel, entzogene Rechte und direkte unerlaubte Zugriffe.
5. Dokumentiere Berechtigungsmatrix und Audit-Ereignisse.

### AK-07 · Systemverwaltung

Lies UI-Standard, Rechtevertrag und bestehende Komponenten.

1. Erstelle geschützte Ansichten für Standard-App, App-Freigaben, Organisationen, Benutzerzuordnung und Systemrollen.
2. Ergänze Zustandsübersicht und Audit mit datensparsamen Ereignissen.
3. Prüfe Standard-App gegen aktive Registrierung und Freigaben. Definiere Verhalten bei Deaktivierung.
4. Teste direkte API-Aufrufe ohne Systemrecht sowie Änderungen mit gültigem Recht und MFA.
5. Prüfe Desktop, Tablet und Smartphone und dokumentiere die Betriebsgrenzen.

### AK-08 · Integrationsvertrag

Lies Architektur und Registerschema. Entwickle einen versionierten Vertrag und zwei unabhängige Testadapter.

1. Dokumentiere Anmeldung, Organisationskontext, App-Freigabe, Rücksprung, Abmeldung und Fehlerantworten.
2. Definiere Kompatibilitätsregeln und Konfiguration für eigenständigen Betrieb mit lokalem Anbieter.
3. Prüfe Wechsel zwischen Hosts, direkte Links, Rechteentzug und Ausfall eines Dienstes.
4. Zeige die Registrierung einer weiteren App ohne Änderung fachlicher Plattformlogik.
5. Liefere API-Dokumentation, Beispiele und automatisierte Vertragstests.

### AK-09 · Betrieb

Lies Betriebs- und Sicherheitsregeln. Verwende ausschließlich isolierte Umgebungen für Schreibtests.

1. Dokumentiere Proxy, lokale Namensauflösung, TLS, Ports und Konfiguration.
2. Erstelle Sicherungs- und Wiederherstellungsverfahren für Plattformdaten und Identitätskonfiguration.
3. Prüfe Wiederherstellung auf frischer Umgebung und Rückfall auf einen vorherigen Build.
4. Ergänze Monitoring, Fehlerdiagnose, Schlüsselrotation und Aufbewahrung.
5. Liefere ein nachvollziehbares Betriebsbuch mit getesteten Befehlen und Einschränkungen.

### AK-10 · Gesamtprüfung

Lies Roadmap und alle Nachweise. Prüfe den tatsächlich zusammengeführten Stand.

1. Führe Build, Unit-, Integrations-, Sicherheits- und UI-Tests durch.
2. Prüfe SSO, Einzelbetrieb, direkte Ziele, letzte App, Standard-App und fehlende Rechte.
3. Prüfe Mandantentrennung, Audit, Sicherung und Wiederherstellung.
4. Vergleiche UI und Vorgehen mit dem vereinbarten Standard. Erfasse fehlende Browserprüfungen ausdrücklich.
5. Liefere einen Freigabebericht mit Build-ID, Ergebnissen, offenen Risiken und Rückfallweg. Keine Produktionsfreigabe behaupten.

## Masterprompt

```text
Du entwickelst ausschließlich den AppKiste-Plattformkern nach
APPKISTE_ROADMAP.md. Lies zuerst alle geltenden AGENTS.md und die dort
referenzierten Architektur-, UI- und Testregeln. Prüfe Repository,
Branch, lokale Änderungen und vorhandene Entscheidungen. Erhalte
fremde Arbeit. Nutze die gemeinsamen Regeln und dokumentiere ihre Version.

Arbeite AK-01 bis AK-10 in Abhängigkeitsreihenfolge ab. Prüfe vor jedem
Paket den tatsächlichen Stand und bestehende Komponenten. Implementiere
nur fehlende Funktionen. Schreibe Tests zusammen mit Änderungen und
prüfe den zusammengeführten Stand. Dokumentiere Ergebnis, Testbefehle,
offene Risiken und Rückfallweg nach jedem Paket.

AppKiste verwaltet Identität, Organisationen, App-Freigaben und
Systemadministration. Fachapps bleiben unabhängig und nutzen einen
versionierten Integrationsvertrag. Verwende zwei neutrale Testapps.
Portiere keine Fachanwendung. Prüfe Rechte serverseitig und halte
Systemrollen von Fachrollen getrennt.

Verwende den gemeinsamen UI-Standard mit zentralen Tokens und Komponenten.
Die Anmeldung erhält links dunkelblaue App-Kacheln in zwei Spalten und
rechts das helle Formular. Beachte direkte Ziele, letzte erfolgreich
besuchte App, Systemstandard und getrennte Browser-Origins. Prüfe
Tastatur, Desktop, Tablet und Smartphone.

Bewerte einen separaten KisteCore nur bei nachgewiesenem Bedarf für
unabhängig versionierte gemeinsame Pakete. Erzeuge kein weiteres
Repository ohne entsprechenden Auftrag. AppKiste bleibt Eigentümer
der Plattformdienste.

Nutze etablierte Identitätsstandards und isolierte Testdaten. Ändere
keine Produktionsdaten. Keine externen Pushes oder Deployments ohne
Auftrag. Bei kritischen Sicherheits- oder Datenfehlern behebe die
Ursache vor Fortsetzung des betroffenen Pakets. Melde tatsächliche
Testergebnisse und konkrete Blocker. Schließe mit Freigabebericht.
```

## Visuelle Referenz für AK-04

![Gewählter AppKiste-Anmeldeentwurf](assets/appkiste-login-reference.jpg)

Den Entwurf mit dunkelblauer linker Fläche, zwei Kachelspalten und hellem Formular rechts als visuelle Referenz verwenden. Responsivität, Barrierefreiheit und Fehlerzustände zusätzlich gemäß UI-Standard umsetzen.


## Getrennte Entwicklung und spätere Übergabe

BelegKiste wird bis zum vereinbarten Übergabepunkt im bisherigen Entwicklungsumfeld weiterentwickelt. AppKiste entsteht bereits im getrennten Entwicklungsbereich als eigenes Repository. Eine dort vorhandene BelegKiste-Kopie ist eine Momentaufnahme und wird bis zur Übergabe nicht parallel weiterentwickelt.

### Übergabepunkt

Die Übergabe vorbereiten, bevor weitere Arbeiten an systemweiter Anmeldung, zentraler Benutzerverwaltung oder Modulregistrierung in BelegKiste beginnen. Laufende Prüfungen, Sicherheitskorrekturen und Datenintegritätsarbeiten abschließen. Den tatsächlichen Stand der Aufgaben und offene Änderungen prüfen. Die Fachentwicklung kann bis zu diesem Punkt weitergehen.

### Übergabe in den getrennten Entwicklungsbereich

1. Einen eindeutigen Quellstand festhalten und lokale, noch nicht eingecheckte Änderungen erfassen. Die Übergabe mit dem Verantwortlichen abstimmen.
2. Quellcode, Dokumentation und benötigte versionierte Dateien in eine getrennte Arbeitskopie übernehmen. Keine Zugangsdaten, personenbezogenen Daten, produktiven Datenbanken, Sicherungen oder privaten Protokolle übertragen. Beispielkonfigurationen mit Platzhaltern verwenden.
3. Die vorhandene Momentaufnahme mit dem aktuellen Stand vergleichen. Keine zwischenzeitlichen Änderungen ungeprüft überschreiben. Herkunft, Commit und übernommene lokale Änderungen dokumentieren.
4. Abhängigkeiten installieren und Build sowie relevante BelegKiste-Tests mit synthetischen Testdaten ausführen. Abweichungen und fehlende Prüfungen festhalten.
5. AppKiste und BelegKiste in einer isolierten lokalen Integrationsumgebung starten. Konfigurierbare Ports und Proxy verwenden. Anmeldung, App-Wechsel, Rechte, Mandantentrennung und eigenständigen Betrieb prüfen.
6. Erst nach erfolgreicher Integrations- und Rückfallprobe den neuen Entwicklungsbereich als maßgeblichen Ort für die gemeinsame Integration festlegen. Den bisherigen Stand bis zur bestätigten Übergabe erhalten.

### Umfang der AppKiste-Roadmap

Die Portierung oder fachliche Weiterentwicklung anderer Anwendungen bleibt in deren eigenen Projekten. Weitere Apps nutzen den allgemeinen Integrationsvertrag. Für den ersten gemeinsamen Test genügt BelegKiste. Produktivdaten und produktive Umschaltungen sind von lokalen Tests ausgeschlossen.

### Ergänzende Abnahme

Die lokale Integrationsumgebung muss einen reproduzierbaren Start beider Anwendungen und getrennte Testdaten ermöglichen. Eine veraltete Kopie darf nicht als aktueller Übergabestand gelten. Bei fehlenden Zugriffsrechten oder unvollständiger Übergabe bleibt die bisherige Entwicklung maßgeblich.
