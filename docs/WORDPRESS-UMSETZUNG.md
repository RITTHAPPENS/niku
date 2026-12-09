# NiKu Chemie: Übergabe für die WordPress-Umsetzung

Stand 08.12.2026. Diese Datei ist der Einstieg für jede Session, die die Seite in WordPress/Elementor auf https://niku-chemie.de baut.

## Grundlage
- Der statische Prototyp in diesem Repo ist die Vorlage (live: https://ritthappens.github.io/niku/). Inhalte, Texte und Struktur 1:1 übernehmen.
- Design: DESIGN.md im Repo-Root (Abperleffekt). Farben, Radien 20/32px, Pill-Buttons, Archivo-Font (assets/fonts).
- SEO: docs/seo-keyword-map.md ist verbindlich. Titles, H1, Meta-Descriptions und JSON-LD aus dem Prototyp übernehmen.
- Weiterleitungen: docs/301-weiterleitungen.md.

## Hosting
- Alfahosting, Docroot html/niku-chemie.de. DNS läuft über Alfahosting (cns1-3.alfahosting.info), A @ und * auf 81.88.34.56. MX/Mail-Einträge nicht anfassen.
- WordPress installiert, Tabellenpräfix nk_, HTTPS aktiv. Theme Hello Elementor plus Elementor.
- "Suchmaschinen davon abhalten" bleibt bis zum Livegang an.

## Regeln
- Keine Gedankenstriche (– oder —) in Texten.
- Produkte bekommen keine eigenen Seiten, nur Karten auf den drei Kategorieseiten.
- Lieferzeit Private Label: 4 bis 6 Wochen.
- Datenblatt-Buttons als "Datenblatt auf Anfrage" (oder ausgeblendet), fehlende Handel-Bilder als "Bild folgt", bis der Kunde liefert.
- Keine erfundenen Aussagen über die Firma.

## Reihenfolge
1. Wartungsseite (wartung/index.html) als Elementor-Vorlage, Elementor > Wartungsmodus "Wartung" (503).
2. Globale Farben/Fonts in Elementor, Header und Footer.
3. Seiten nach Prototyp aufbauen.
4. Formular, .htaccess-301s, Zusatzdomains, Suchmaschinen-Sperre aus, Wartungsmodus aus.

## Checkliste nach Angebot AG0042 (angenommen, 2.200 € netto)

Stand 08.12.2026. Vor dem Weiterarbeiten jeden Punkt auf der Live-Seite prüfen und abhaken. [x] = erledigt, [ ] = offen, [~] = teilweise.

### Pos. 1 Screendesign
- [x] Prototyp aller Seiten (dieses Repo), vom Kunden abgenommen

### Pos. 2 Umsetzung WordPress
- [ ] Wartungsseite aktiv (Elementor Wartungsmodus, 503)
- [ ] Globale Farben, Fonts (Archivo lokal), Header, Footer
- [ ] Startseite (private label reinigungsmittel, reinigungsmittel hersteller)
- [ ] /private-label/
- [ ] /lohnabfuellung-lohnverpackung/
- [ ] /produkte/ (Einstieg in die drei Linien)
- [ ] /produkte/fahrzeugpflege-professionell/ (11 Produkte)
- [ ] /produkte/fahrzeugpflege-handel/ (5 bis 6 Produkte plus Händleranfrage)
- [ ] /produkte/industriereiniger/ (4 Produkte)
- [ ] /ueber-uns/
- [ ] /karriere/ (inkl. JobPosting-Schema)
- [ ] /anfrage/ mit Formular und Qualifizierungsfeldern (Anfrageart, Produkt, Menge, Gebinde), Vorbelegung per ?typ=&produkt=, Mailversand testen
- [ ] 20 Produkte je mit Bild, Kurzbeschreibung, Gebinden, Datenblatt. Bis Kundenlieferung: Handel-Bilder "Bild folgt", Buttons "Datenblatt auf Anfrage"

### Pos. 3 Rechtliche Grundlagen
- [ ] Impressum über eRecht24-Generator (Projekt "NiKu Chemie") erstellen und einbinden
- [x] Datenschutzerklärung in eRecht24 erstellt (Alfahosting, CCM19 mit AVV, Server-Logs, Kontaktformular, Anfrage per E-Mail/Telefon, Google Fonts lokal, Bewerberdaten)
- [ ] Datenschutzerklärung auf /datenschutz/ einbinden (eRecht24-Sync oder HTML)
- [x] Cookie-Banner in eRecht24/CCM19 konfiguriert (unten, Farben NiKu, nur essenzielle WordPress-Cookies)
- [ ] CCM19-Script im <head> aller Seiten einbinden:
      `<script src="https://cloud.ccm19.de/app.js?apiKey=9bf6c069b80f6b3ab65a0964614ef64aa02f408c17c1fdcc&domain=6b181f11c5f96d59be09cf13" referrerpolicy="origin"></script>`
- [ ] Prüfen, dass keine externen Dienste ohne Einwilligung laden (keine Google Fonts extern, keine Maps, kein YouTube)
- [ ] AV-Vertrag mit Alfahosting (macht Lukas), danach Datenschutzerklärung aktualisieren

### Pos. 4 SEO Onpage
- [ ] SEO-Plugin (Rank Math oder Yoast), Titles und Meta-Descriptions aus dem Prototyp übernehmen
- [ ] H1/H2-Struktur wie im Prototyp (Hauptkeyword in H1, Produkt-H2 im exakten Suchbegriff)
- [ ] Permalinks mit ue/oe/ae statt Umlauten, Struktur wie im Prototyp
- [ ] 301-Weiterleitungen aus docs/301-weiterleitungen.md in .htaccess, alte URLs testen (löst doppelte Startseite und doppelte Produktseite auf)
- [~] Zusatzdomains per 301 (SSL per Let's Encrypt automatisch aktiv; niku-gmbh.de und niku-chemicals.de stehen in CloudPit noch auf Webseite /html statt Weiterleitung): autopflege-privatelabel.de, privatelabel-chemie.de, privatelabel-reinigungsmittel.de -> /private-label/, niku-gmbh.de, niku-chemicals.de -> /
- [ ] Ladezeit und Mobile: Caching, Bilder WebP mit width/height, Lighthouse mobil prüfen
- [ ] Strukturierte Daten: Organization/LocalBusiness plus Schemas aus dem Prototyp (ItemList, Product, FAQPage, BreadcrumbList, JobPosting)
- [x] Google Search Console verifiziert und XML-Sitemap eingereicht (Lukas, 09.12.2026)
- [ ] Interne Verlinkung mit Keyword-Ankertexten zwischen Leistungs- und Kategorieseiten
- [ ] Besucherstatistik WP Statistics einrichten (laut Projektvertrag Anhang 1 A), IP-Anonymisierung an, danach Datenschutzerklärung bei eRecht24 um WP Statistics ergänzen

### Livegang
- [ ] Kunde hat WordPress-Zugang Admin_NiKu26 (Anleitung als PDF übergeben)
- [ ] Einstellungen > Lesen: "Suchmaschinen davon abhalten" aus
- [ ] Wartungsmodus aus
- [ ] Formular, Weiterleitungen, Cookie-Banner, mobile Ansicht final testen
- [ ] Kunde informieren, Abschlussrechnung (zweite 50 %)
