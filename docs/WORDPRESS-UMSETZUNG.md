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

## Stand der Umsetzung
- 08.12.2026, Schritt 1 erledigt: Wartungsseite als Elementor-Vorlage "Neue Website in Kürze" (Typ Seite, ID 17, V4/Atomic-Elemente, Layout Canvas). Elementor > Wartungsmodus aktiv: Modus "Wartung" (HTTP 503, Retry-After 600), Ausnahme "eingeloggte Benutzer".
- Mediathek: Logo dunkel (ID 13), Produktbild private-label-produktauswahl.webp (ID 14).
- Schrift: Archivo variabel über die WordPress Font Library hochgeladen (Font-Family ID 15, Datei /wp-content/uploads/fonts/archivo-variable.woff2). Eingebunden per @font-face im Custom CSS der Vorlage 17. Für Schritt 2 die Schrift global anlegen (Elementor Pro > Eigene Schriftarten, gleiche Datei) und das @font-face aus Vorlage 17 dann entfernen.
- Elementor > Einstellungen > Google Fonts ist deaktiviert (keine Anfragen an Google, DSGVO). Kit-Standardschriften Roboto/Roboto Slab werden daher nicht geladen.
- Icons auf der Wartungsseite: Font Awesome (solid phone/envelope) statt Phosphor, da SVG-Uploads in WordPress gesperrt sind.
- Logo: im Prototyp wird es auf der Wartungsseite durch Flex-Stretch verzerrt. In WordPress unverzerrt, Höhe 52 px Desktop und 40 px ab Tablet (wie Header).
- Offen: WordPress-Website-Titel lautet "NIku Chemie" (Tippfehler), sollte "NiKu Chemie" heißen.
