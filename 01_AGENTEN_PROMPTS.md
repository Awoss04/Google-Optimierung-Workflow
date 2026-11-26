# Wiederverwendbare Agenten-Prompts (Copy & Paste)

Ersetze vor dem Absenden die eckigen Platzhalter (`[...]`) durch die jeweiligen Kundendaten.

---

## Prompt 1 — IST-Analyse & Planungs-Modus (STOPP-Pflicht)

```text
STOPP! NUR PLANUNGS-MODUS – NOCH KEINE CODE-ÄNDERUNGEN!

Wir starten die Local-SEO-Optimierung für "[UNTERNEHMENSNAME]" ([DOMAIN]) mit dem Ziel: Platz 1 bei Google für lokale Suchanfragen in [STADT] & Umgebung.

WICHTIGES GESETZ FÜR DIESEN SCHRITT:
ERST PLANEN, DANN AGIEREN!
Du darfst in diesem Durchlauf KEINE Dateien bearbeiten, KEINEN Code schreiben und KEINE Befehle ausführen, die das Projekt verändern.

DEINE AUFGABE JETZT:
1. SKILL-BESTANDSAUFNAHME: Prüfe deine relevanten Skills für SEO, LCP/Web-Performance, Accessibility und Schema-Markup und nenne die konkreten Regeln, die du anwendest.
2. IST-ANALYSE (REIN LESEND): Prüfe Head-Metadaten, vorhandenes Schema.org, H1–H3-Hierarchie, Alt-Texte, sitemap.xml, robots.txt, LCP-Element und DSGVO-Status (0 externe US-Requests).
3. DETAILLIERTER AUSFÜHRUNGSPLAN: Lege mir einen phasenweisen Plan vor für:
   - Technisches Local SEO & Schema.org (JSON-LD)
   - On-Page & Keyword-Strategie (ohne Design-Veränderungen)
   - Performance (LCP-Preload) & 100 % DSGVO-Sicherheit
   - Build- & Live-Verifikation

STOPPE nach dem Plan und warte auf meine explizite Freigabe!
```

---

## Prompt 2 — Umsetzung & Lokale Verifikation (nach Freigabe)

```text
FREIGABE ERTEILT – STARTE JETZT DIE UMSETZUNG!

Setze den genehmigten Plan jetzt Schritt für Schritt um und beachte dabei zwingend folgende Qualitätsregeln:
0. Prüfe vorab die Quellstruktur (`src/` vs. direkte HTML-Auslieferung) und editiere ausschließlich in den echten Quelldateien.
1. Alle generierten Meta-Beschreibungen, Alt-Texte und FAQ-Texte müssen frei von KI-Metadaten, frei von generischen Floskeln und komplett ohne Dummy-/Platzhalterdaten erstellt werden (nur echte Fakten aus dem Projekt).
2. Nutze für das `<link rel="preload">` des LCP-Hero-Bildes im `<head>` den absoluten Root-Pfad (z. B. `/images/...` passend zur Vite/Build-Config) mit `fetchpriority="high"`.
3. Achte auf 100 % Konsistenz bei Öffnungszeiten und NAP-Daten zwischen JSON-LD, Fließtext und Öffnungszeiten-Tabelle.
4. Aktualisiere `public/sitemap.xml` auf das heutige Datum (`lastmod`).
5. Führe abschließend `npm run lint`, `npm run build` sowie eine JSON-LD-Syntax-Prüfung auf `dist/index.html` und einen DSGVO-Check auf externe Tracker durch.

Melde dich mit dem fertigen Verifikations-Report!
```

---

## Prompt 3 — Server-Backup, Production-Deployment & Live-Check

```text
AUFGABE: PRODUCTION DEPLOYMENT & LIVE-SEO-CHECK ([DOMAIN])

Der lokale Build (`dist/`) ist verifiziert. Wir deployen diesen Stand jetzt sauber auf den Production-Server:

1. PRE-DEPLOY & BACKUP-CHECK:
   - Prüfe das Deploy-Skript sowie die Server-Verzeichnisstruktur (z. B. `/<domain>/httpdocs/` bei Plesk/Netcup).
   - Lege vor dem Überschreiben auf dem Server zwingend ein datiertes Backup (`.tar.gz`) außerhalb des öffentlichen Webroots (z. B. `/<domain>/_archiv/`) an.
2. SAUBERER DEPLOYMENT-SYNC (OHNE DATENVERLUST):
   - Übertrage nur geänderte Dateien gezielt per `scp` (oder `rsync` mit expliziten `--exclude`-Regeln); bestehende Unterverzeichnisse und Schutzdateien (`/app/`, `/subproject/`, `/storage/`, `.htaccess`, `.htpasswd*`, `.secrets.php`) dürfen NICHT gelöscht oder überschrieben werden.
   - Stelle Dateirechte (`644` Dateien, `755` Ordner) sowie CSP (`default-src 'self'`) sicher.
3. LIVE-VERIFIKATION PER CURL:
   - Prüfe `https://[DOMAIN]/` (HTTP 200 + Security-Header) und `https://[DOMAIN]/sitemap.xml` (HTTP 200 + aktuelles `lastmod`).
   - Verifiziere im ausgelieferten Live-HTML das vollständige JSON-LD (`AggregateRating`, `OpeningHoursSpecification`, `areaServed`, `FAQPage`), das `<link rel="preload">` und 0 externe Tracker.

Melde dich nach erfolgreichem Live-Check mit dem Status-Bericht!
```

---

## Prompt 4 — Google Search Console & Rich-Results-Test (autonom via Browser-Subagent)

```text
AUFGABE: GOOGLE SEARCH CONSOLE & RICH-RESULTS-TEST SELBSTSTÄNDIG ABSCHLIESSEN

Erledige die Google Search Console Bestätigung und den Rich-Results-Test 100 % autonom über den eingebauten Antigravity Browser-Subagenten (`browser`). Gib keine manuellen Links zur Selbstprüfung zurück, solange der Browser-Subagent verfügbar ist.

VORGEHEN:
1. Starte den eingebauten Browser-Subagenten (`browser`) im offenen Google Chrome Browser (falls Remote Debugging noch fehlt, nenne nur den direkten `chrome://inspect/#remote-debugging` Hinweis).
2. INHABERSCHAFT BESTÄTIGEN (HTML-TAG-METHODE):
   - Öffne in der Search Console die Property `https://[DOMAIN]/`, wähle „HTML-Tag“ und lies `<meta name="google-site-verification" ... />` direkt aus dem DOM aus.
   - Baue den Meta-Tag in den `<head>` von `index.html` ein, führe `npm run build` aus und deploye auf den Server.
   - Klicke anschließend in der Search Console auf „BESTÄTIGEN“, reiche `sitemap.xml` ein und beantrage bei der URL-Prüfung für `https://[DOMAIN]/` die Indexierung.
3. RICH-RESULTS-TEST:
   - Öffne im selben Browser-Fenster `https://search.google.com/test/rich-results?url=https%3A%2F%2F[DOMAIN]%2F`, führe den Test durch (falls ein Captcha erscheint, sag mir kurz Bescheid) und dokumentiere alle erkannten Elemente sowie Fehler/Warnungen.
```
