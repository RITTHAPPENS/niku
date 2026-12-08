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
