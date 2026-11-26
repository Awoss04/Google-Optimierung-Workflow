# Google-Optimierung-Workflow (Local SEO & Search Console)

Standardisierter, wiederverwendbarer End-to-End-Workflow für lokale Unternehmens-Websites — von der strukturierten Bestandsaufnahme über Schema.org JSON-LD, Performance (LCP) und DSGVO-Prüfung bis hin zur Verifizierung in der Google Search Console und dem Google Rich-Results-Test.

## Struktur

| Datei | Zweck |
|---|---|
| `00_LEITFADEN_ABLAUF.md` | Master-Leitfaden für den 6-Phasen-Workflow (Intake, IST-Analyse, On-Page & Schema, Build & Backup/Deploy, Search Console & Rich-Results-Test, Übergabe) |
| `01_AGENTEN_PROMPTS.md` | Copy-&-Paste-Prompts mit STOPP-Pflicht (Plan vor Ausführung) für Analyse, Umsetzung, Deployment und Search-Console-Automation |
| `02_SCHEMA_VORLAGE.json` | Vorlage für Schema.org JSON-LD (`LocalBusiness`, Branchen-Untertyp, `AggregateRating`, `OpeningHoursSpecification`, `OfferCatalog`, `FAQPage`) |
| `03_KUNDEN_ABLAUF_UND_NACHWEIS.md` | Checkliste für den 1:1-Abgleich mit dem Google Unternehmensprofil sowie Vorlage für den technischen Leistungsnachweis |

## Ablauf im Überblick

1. **Phase 0 — Intake:** NAP-Stammdaten (Name, Adresse, Telefon), Branchen-Untertyp, Öffnungszeiten, Einzugsgebiet, Leistungen und Ziel-Keywords erfassen.
2. **Phase 1 — IST-Analyse & Planung (STOPP-Pflicht):** Rein lesende Prüfung von Meta-Tags, JSON-LD, Überschriften-Hierarchie, LCP-Preload, `sitemap.xml`, `robots.txt` und DSGVO-Konformität (0 externe US-Requests).
3. **Phase 2 — Technisches On-Page & Schema.org:** Meta-Daten, Preload-Header, JSON-LD-Graph und Sitemap/Robots in den Quelldateien aktualisieren.
4. **Phase 3 — Build, Backup & Live-Deploy:** Lokaler Build + JSON-LD-Validierung, verpflichtendes Server-Backup vor dem Überschreiben, gezielter Sync ohne Überschreiben bestehender Unterverzeichnisse und Live-Prüfung per `curl`.
5. **Phase 4 — Google Search Console & Rich-Results-Test:** HTML-Tag-Verifizierung, Sitemap-Einreichung (`sitemap.xml`), Indexierungsantrag und Live-URL-Prüfung im Rich-Results-Test (0 Fehler, 0 Warnungen).
6. **Phase 5 — Übergabe & Abgleich:** Git-Sicherung, 1:1-Abgleich mit dem Google Unternehmensprofil und Übergabe des Leistungsnachweises.

## Verwendung

1. Repository klonen oder Vorlagen in ein Kundenprojekt kopieren.
2. Alle Platzhalter (`{{...}}` bzw. `[...]`) durch die verifizierten Unternehmensdaten ersetzen.
3. Vor jeder Änderung und jedem Live-Deployment den jeweiligen Freigabe- und Backup-Schritt einhalten.
