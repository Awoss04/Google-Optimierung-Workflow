# Local-SEO-Dienstleistung — Master-Leitfaden (End-to-End-Ablauf)

> **Verbindliche Arbeitsregeln:** Es gelten die globalen Regeln (`~/.gemini/GEMINI.md` bzw. Workspace-Root `../GEMINI.md`: STOPP-Pflicht vor Änderungen, 100 % DSGVO / 0 US-Requests, keine Dummy-/KI-Metadaten, Pflicht-Backup vor Live-Deploy, technische & visuelle Verifikation).

Standardisierter 6-Phasen-Workflow für lokale Unternehmens-Websites mit dem Ziel: **Platz 1 in der lokalen Google-Suche & Google Maps** bei 100 % DSGVO-Konformität und grünen Core Web Vitals.

---

## Phase 0 — Kunden-Intake (Stammdaten & Ziel-Keywords)

Vor dem ersten Eingriff werden alle verbindlichen Stammdaten (NAP = Name, Address, Phone) erfasst:

1. **Unternehmensname:** Exakte Schreibweise wie im Google Unternehmensprofil.
2. **Branche & Schema-Untertyp:** Passenden Schema.org-Typ aus der Tabelle unten wählen.
3. **Adresse:** Straße + Hausnummer, PLZ, Ort, Bundesland, Land (`DE`).
4. **Geodaten:** Latitude & Longitude + offizieller Google-Maps-Link.
5. **Kontakt:** Telefon (E.164 im Schema + formatierte Anzeige), Domain (`https://.../`).
6. **Öffnungszeiten:** Exakte Zeiten für Montag–Sonntag (inkl. Ruhetagen).
7. **Einzugsgebiet (`areaServed`):** Hauptstadt + 4–6 umliegende Orte / Landkreis.
8. **Bewertungen:** Aktueller Google-Score (`ratingValue`) & Anzahl (`reviewCount`).
9. **Leistungen & Preise:** Top-4 bis Top-6 Kernleistungen mit realen Preisen und Beschreibungen.
10. **Ziel-Keywords:** 3–5 Hauptsuchbegriffe (z. B. `<Branche> <Stadt>`, `<Kernleistung> <Stadt>`).

### Referenz-Tabelle: Branchen-Untertypen für `02_SCHEMA_VORLAGE.json`

| Branche | Empfohlenes `@type`-Array im JSON-LD |
|---|---|
| **Friseur & Barbershop** | `["HairSalon", "BarberShop"]` |
| **Restaurant / Café** | `["Restaurant"]` / `["CafeOrCoffeeShop"]` |
| **Zahnarzt / Arztpraxis** | `["Dentist"]` / `["MedicalClinic"]` |
| **KFZ-Werkstatt** | `["AutoRepair"]` |
| **Handwerksbetrieb (SHK, Elektro, Bau)** | `["HomeAndConstructionBusiness"]` (oder `["Electrician"]`, `["Plumber"]`) |
| **Rechtsanwalt / Steuerberater** | `["LegalService"]` / `["AccountingService"]` |
| **Fitnessstudio / Physiotherapie** | `["HealthClub"]` / `["Physiotherapy"]` |
| **Allgemeines lokales Gewerbe** | `["LocalBusiness"]` |

---

## Phase 1 — IST-Analyse & Planung (STOPP-Pflicht)

Vor jeder Code-Änderung erfolgt eine rein lesende Bestandsaufnahme (Prompt 1):

* **Head & Meta:** `<title>` (50–60 Zeichen), `<meta name="description">` (140–155 Zeichen), Canonical, Geo-Tags, OpenGraph.
* **Schema.org:** Vorhandenes JSON-LD auf Lücken prüfen (`AggregateRating`, `OpeningHoursSpecification` inkl. aller offenen Wochentage, `areaServed`, `FAQPage`).
* **Semantik & Headings:** Genau eine `<h1>` (mit Haupt-Keyword + Ort). `<h2>` nur für echte Leistungs- und Inhaltssektionen (keine dekorativen USP-Kacheln als `<h2>`).
* **Bilder & Alt-Texte:** Aussagekräftige Alt-Texte mit lokalem Bezug ohne Keyword-Stuffing.
* **LCP & Performance:** Größtes sichtbares Element (Hero-Bild oder Video-Poster) identifizieren; prüfen, ob `<link rel="preload" as="image" fetchpriority="high">` mit absolutem Pfad (`/images/...`) gesetzt ist.
* **DSGVO-Check:** Null externe US-Requests (keine Google Fonts CDNs, kein externes Analytics ohne Consent).
* **Freigabe einholen:** Plan dem Kunden/Projektleiter vorlegen, erst nach explizitem „Go“ umsetzen.

---

## Phase 2 — Technisches On-Page & Schema.org

0. **Quellstruktur-Check:** Vor der ersten Änderung prüfen, ob ein `src/`-Verzeichnis mit Build-Pipeline (Vite/Next.js) existiert oder `index.html` direkt die Auslieferungsquelle ist — **niemals** manuell im kompilierten `dist/`-Bundle editieren, wenn echte `src/`-Dateien existieren.
1. **`index.html` optimieren:**
   * Title, Meta-Description, Geo-Tags und OpenGraph-Business-Tags einpflegen.
   * `<link rel="preload" as="image" href="/images/<hero-bild>" fetchpriority="high" />` in den `<head>` setzen.
   * JSON-LD aus `02_SCHEMA_VORLAGE.json` befüllen und als `<script type="application/ld+json">` einbinden.
2. **Komponenten & Semantik bereinigen:**
   * Dekorative Kacheln von `<h2>` auf `<p>` umstellen.
   * Text-Widersprüche (z. B. abweichende Öffnungstage zwischen Fließtext, Tabelle und Schema) auflösen.
   * Alt-Texte lokal präzisieren.
3. **Sitemap & Robots:**
   * `public/sitemap.xml` auf aktuelles `<lastmod>`-Datum (`YYYY-MM-DD`) setzen.
   * `public/robots.txt` auf `Allow: /` + `Sitemap: https://<domain>/sitemap.xml` prüfen.

---

## Phase 3 — Build, Server-Backup & Live-Deployment

1. **Lokale Prüfung:** `npm run lint` und `npm run build` fehlerfrei ausführen; JSON-LD in `dist/index.html` per Node-Einzeiler parsen und validieren.
2. **Server-Backup (Pflicht vor Überschreiben):** Aktuelle `index.html`, `sitemap.xml`, `.htaccess` bzw. das gesamte Webroot (`/<domain>/httpdocs/` bei Plesk/Netcup) auf dem Webserver **außerhalb** des öffentlichen Webroots (z. B. `/<domain>/_archiv/` oder `/backups/`) in ein datiertes `.tar.gz`-Archiv sichern.
3. **Deployment (Schutz bestehender Unterverzeichnisse):** Nur geänderte Dateien gezielt per `scp` übertragen oder bei `rsync` bestehende Produktiv-Unterordner und Schutzdateien (`/app/`, `/subproject/`, `/storage/`, `.htaccess`, `.htpasswd*`, `.secrets.php`) explizit per `--exclude` schützen — **kein** blindes `rsync --delete` auf das gesamte Webroot. Rechte setzen (`755` Ordner, `644` Dateien); Security-Header & CSP (`default-src 'self'`) in `.htaccess` prüfen.
4. **Live-Verifikation (`curl`):**
   * `https://<domain>/` → `HTTP/2 200` + Security-Header.
   * `https://<domain>/sitemap.xml` → `HTTP 200` + aktuelles `<lastmod>`.
   * Live-HTML auf JSON-LD, Preload und `ZERO_EXTERNAL_TRACKERS` prüfen.

---

## Phase 4 — Google Search Console & Rich-Results-Test

1. **Eingebauten Browser-Subagenten nutzen (100 % autonom):** Für Phase 4 primär den **eingebauten Antigravity Browser-Subagenten** (`browser`) einsetzen (Navigation, DOM/Text-Auslesen, Search Console, Rich-Results-Test) — keine manuellen Links an den Kunden/Projektleiter zurückgeben, solange der eingebaute Browser-Subagent verfügbar ist. Nur falls noch kein Remote-Debugging aktiv ist, `chrome://inspect/#remote-debugging` im offenen Chrome aktivieren.
2. **HTML-Meta-Tag-Verifizierung:**
   * In der Google Search Console Property (`URL-Präfix: https://<domain>/`) hinzufügen → Methode **HTML-Tag** wählen.
   * `<meta name="google-site-verification" content="..." />` auslesen, in `index.html` einbauen, neu bauen (`npm run build`) und auf den Server deployen.
   * In der Search Console auf **BESTÄTIGEN** klicken.
3. **Sitemap & Indexierung:**
   * Unter **Sitemaps** `sitemap.xml` einreichen.
   * In der **URL-Prüfung** `https://<domain>/` testen und auf **Indexierung beantragen** klicken.
4. **Rich-Results-Test:**
   * `https://search.google.com/test/rich-results?url=https%3A%2F%2F<domain>%2F` im selben eingeloggten Browser ausführen.
   * Ergebnis dokumentieren (0 Fehler, 0 Warnungen; erkannte Elemente wie *Lokale Unternehmen*, *Unternehmen*, *Rezensions-Snippets*).

---

## Phase 5 — Git-Sicherung & Kunden-Übergabe

1. Alle Änderungen sauber committen und auf `origin/main` pushen.
2. Das Dokument `03_KUNDEN_ABLAUF_UND_NACHWEIS.md` mit den Kundendaten befüllen.
3. Mit dem Kunden gemeinsam die NAP-Daten im **Google Unternehmensprofil** 1:1 abgleichen und den Leistungsnachweis übergeben.
