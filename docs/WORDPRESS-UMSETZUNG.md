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
- Website-Titel von "NIku Chemie" auf "NiKu Chemie" korrigiert (08.12.2026).

### Schritt 2: komplette Website (08.12.2026)
Alle Seiten aus dem Prototyp sind 1:1 als native Elementor-V4-Elemente gebaut (im Editor bearbeitbar). Abgleich per Screenshot gegen den Prototyp bei 1440, 1024, 768 und 390 px: gleiche Seitenhöhen, Unterschiede nur durch Bildskalierung und Animationszeitpunkt.

Seiten (Vorlage "Elementor Vollbreite", Titel ausgeblendet):
| Seite | ID | Pfad |
|---|---|---|
| Startseite (Front Page) | 269 | / |
| Private Label | 323 | /private-label/ |
| Lohnabfüllung und Lohnverpackung | 346 | /lohnabfuellung-lohnverpackung/ |
| Produkte | 358 | /produkte/ |
| Fahrzeugpflege Professionell | 371 | /produkte/fahrzeugpflege-professionell/ |
| Fahrzeugpflege für den Handel | 387 | /produkte/fahrzeugpflege-handel/ |
| Industriereiniger | 398 | /produkte/industriereiniger/ |
| Über uns | 402 | /ueber-uns/ |
| Karriere | 411 | /karriere/ |
| Anfrage | 469 | /anfrage/ |
| Impressum | 421 | /impressum/ |
| Datenschutz | 428 | /datenschutz/ |

Theme Builder: Header (ID 225, inkl. Skip-Link und Mega-Menü) und Footer (ID 226), beide seitenweit. Der Header-Wrapper ist sticky.

So ist es aufgebaut:
- Design: Das Prototyp-Stylesheet assets/css/site.css liegt umgeschrieben im Custom CSS des Kits (Elementor > Website-Einstellungen > Custom CSS, Kit-ID 6). Jede Regel hat das Präfix `body:not(.elementor-maintenance-mode) .elementor:not(#nk)`, damit sie die Elementor-Grundstile schlägt und die Wartungsseite nicht berührt. Änderungen am Design deshalb in site.css machen und neu übertragen, nicht einzeln in Elementor.
- Klassen: Die Klassen aus dem Prototyp (z. B. hero, btn, faq) sind globale Klassen in Elementor. Ihr Inhalt ist nur ein Platzhalter (`--nk: 1;`), die Stile kommen aus dem Kit-CSS. Klassen nicht löschen oder umbenennen.
- Tags, die Elementor V4 nicht kennt (ul, li, dl, strong, details usw.), sind als div/span mit einer Klasse `t-<tag>` gebaut (z. B. `t-li`). Das Kit-CSS behandelt sie wie die echten Tags.
- Icons (Phosphor) sind CSS-Masken: Element mit Klasse `icon` plus `i-<name>`, z. B. `i-arrow-right`. Grund: SVG-Upload ist in WordPress gesperrt.
- Verhalten (Mobilmenü, aktiver Menüpunkt, Füll-Animation der Tropfen, Produkte-Untermenü, FAQ auf- und zuklappen, Anfrageformular) als Custom Code "NiKu Verhalten" (ID 268, body end).
- FAQ: aufklappbare Buttons statt details/summary, gleiche Optik und Funktion.
- Bilder: Alt-Texte wie im Prototyp je Einbau gesetzt (Attribut am Bild), nicht in der Mediathek.
- Hello-Theme-Stylesheet ist abgeschaltet (Theme-Einstellungen), es würde das Prototyp-CSS stören.

Anfrageformular (/anfrage/): natives Elementor-Formular (e-form) mit Feldern wie im Prototyp. Aktionen: E-Mail an info@niku-chemie.de (Betreff "Neue Anfrage über niku-chemie.de", Antwort an die eingegebene E-Mail) und Speichern unter Elementor > Einsendungen. Spam-Schutz per Honeypot. Prüfung, Händleradresse und URL-Parameter (?typ=haendler, ?produkt=...) wie im Prototyp. Den Hinweis "Im Entwurf wird noch nichts verschickt" aus dem Prototyp gibt es in WordPress nicht mehr. Ein Versandtest (nur Speichern, ohne E-Mail) lief erfolgreich, die Testeinsendung liegt im Papierkorb. Mailversand über SMTP mit dem Plugin FluentSMTP (Postfach noreply@niku-chemie.de, host187.alfahosting-server.de, Port 465 SSL/TLS, Passwort trägt RITT HAPPENS selbst ein). Absender im Formular: "NiKu Chemie Website" <noreply@niku-chemie.de>. Empfänger info@niku-chemie.de (Zustellung am 08.12.2026 mit einer Testadresse geprüft, danach zurückgestellt). E-Mail an das Team: eigene HTML-Vorlage statt [all-fields] (Betreff "Neue Anfrage: <Anfrageart> von <Firma>", Tabelle mit allen Angaben, Nachricht abgesetzt, Datenschutz-Haken nur als Satz). Die Felder werden darin per [field id="<Element-ID>"] eingesetzt; bei der Anfrageart stehen alle fünf Radio-IDs hintereinander, nur die gewählte ist gefüllt. Die Radio-Werte sind deshalb Klartext ("Produkte kaufen" usw.), das Skript arbeitet mit den IDs anfrageart-<typ> (für ?typ= und die Händleradresse). Falle: Elementor nimmt die Element-ID als Feldschlüssel; ist sie rein numerisch, wird das Feld in Mail und Einsendung zu "0", "1" usw. Firma und Ansprechpartner wurden deshalb neu angelegt (IDs 5eb5a3f4 und 5f32f09). Wer Felder neu anlegt oder dupliziert, muss die Vorlage anpassen. Zweite Falle: Elementor entfernt beim Speichern alle HTML-Tags aus der Mail-Nachricht, wenn der Text keinen Zeilenumbruch enthält, und das nicht immer nachvollziehbar. In der Vorlage steht deshalb nach </h2> und nach </table> je ein Zeilenumbruch; nach dem Speichern prüfen, ob die Tags noch da sind.

SEO:
- JSON-LD aus dem Prototyp je Seite als Custom Code im head (IDs 506 bis 515, Bedingung jeweils die Seite). Bild- und Logo-URLs zeigen auf die Mediathek.
- Canonical setzt WordPress selbst. Robots steht wegen "Suchmaschinen davon abhalten" auf noindex, das bleibt bis zum Livegang so.
- Rank Math SEO läuft (08.12.2026). Je Seite gesetzt: Title, Meta-Description, Canonical, Robots (Impressum und Datenschutz noindex, follow), OG-Titel, OG-Beschreibung und OG-Bild exakt aus dem head des Prototyps. Das Schema-Modul von Rank Math ist aus, das JSON-LD kommt aus dem Custom Code. Solange "Suchmaschinen davon abhalten" an ist, gibt Rank Math überall noindex aus und lässt den Canonical weg, das ist normal.
- In Rank Math eingestellt und geprüft (08.12.2026): Website-Name "NiKu Chemie" (og:site_name), Titel-Trennzeichen "|", Slack-Vorschau aus. Alle 12 Seiten: Title, Description und og:site_name wie im Prototyp, keine Lesedauer-/Verfasst-von-Labels mehr.
- Bekannte Abweichung: Die Wartungsseite (Vorlage 17) läuft nicht über Rank Math, ihr Title kommt aus dem WordPress-Kern: "Neue Website in Kürze – NiKu Chemie" mit Gedankenstrich. Ohne PHP-Filter (document_title_separator) nicht änderbar; entfällt mit dem Livegang, die Seite ist ohnehin noindex.
- Abweichung: Rank Math setzt auf Unterseiten og:type "article", im Prototyp "website". Dafür gibt es keine Einstellung, für Google ohne Bedeutung.
- Favicon: Variante A (U mit Pfeil auf Weiß) als WordPress-Website-Icon gesetzt (Mediathek ID 516). Dateien in assets/brand/favicon/.
- 301-Weiterleitungen der alten Unterseiten (Liste in docs/301-weiterleitungen.md) über Rank Math > Weiterleitungen statt .htaccess eingerichtet, alle 7 mit und ohne Schrägstrich geprüft (08.12.2026).
- 09.12.2026: Zusatzdomains vom Kunden beim Domain-Anbieter eingerichtet, alle per 301 auf https://niku-chemie.de/private-label/ (auch niku-gmbh.de und niku-chemicals.de, abweichend vom ursprünglichen Plan "auf /").
- 09.12.2026: Elementor-Wartungsmodus ausgeschaltet (elementor_maintenance_mode_mode leer, Vorlage 17 bleibt erhalten). Alle Seiten liefern 200 für nicht eingeloggte Besucher. Suchmaschinen-Sperre bleibt bis zum Livegang an.
- 09.12.2026: Suchmaschinen-Sperre vom Kunden ausgeschaltet. Geprüft: alle 10 Inhaltsseiten "index, follow" mit Canonical, Impressum und Datenschutz "noindex, follow", robots.txt mit Sitemap, Sitemap mit 10 URLs, http und www leiten per 301 auf https://niku-chemie.de/. Untertitel (Einstellungen > Allgemein) gesetzt: "Private Label Reinigungsmittel und Lohnabfüllung aus Deutschland". Startseite hat jetzt ein OG-Bild (felgen-detailing.jpg, im Prototyp fehlte eins).


Datenschutzerklärung (08.12.2026): Text von eRecht24 (vom Kunden geliefert) unverändert eingebaut, im Prototyp datenschutz/index.html und auf Seite 428 (Gedankenstriche bleiben im Rechtstext, so gewünscht). Weggelassen, weil nicht im Einsatz: Abschnitt "Analyse-Tools und Tools von Drittanbietern". Kleinigkeiten: Punkt nach "(nachfolgend Alfahosting)" ergänzt, Alfahosting-Link ohne neues Fenster, E-Mail der verantwortlichen Stelle verlinkt. Wenn Analyse, Karten oder Videos dazukommen, die Erklärung bei eRecht24 neu erzeugen. CSS für .legal h3, h4, ul in assets/css/site.css.

Cookie-Banner CCM19 (08.12.2026): Skript als Custom Code "CCM19 Cookie-Banner" (ID 565, head, Priorität 1, ganze Website). Aussehen über assets/css/ccm19.css, wird ans Kit-CSS angehängt: Karte unten links (mobil unten über die Breite), Archivo, Pillen-Buttons wie auf der Website, "Alles ablehnen" gleich groß wie "Alles akzeptieren", Einstellungsfenster im gleichen Stil. Das Cookie-Symbol unten links ist ausgeblendet; stattdessen steht im Footer "Cookie-Einstellungen" (Link auf #CCM.openWidget, CCM19 öffnet damit den Banner). Farben und Texte des Banners selbst kommen aus dem CCM19-Konto; das CSS hier überschreibt nur das Aussehen.

Weitere Änderungen 08.12.2026: Karriere nennt die Bewerbungsadresse info@niku-chemie.de im Text. Produktbild-Platzhalter auf "Fahrzeugpflege für den Handel" zeigen "Bild folgt" statt "Bild fehlt", ohne die interne Fotobeschreibung.

## Checkliste nach Angebot AG0042 (angenommen, 2.200 € netto)

Stand 08.12.2026, Ist-Stand auf https://niku-chemie.de per REST/MCP und eingeloggtem Browser geprüft. [x] = erledigt, [ ] = offen, [~] = teilweise. "manuell prüfen" = von hier aus nicht prüfbar.

Ist-Stand kurz: 12 Seiten veröffentlicht, alle mit Elementor (Vorlage elementor_header_footer), Startseite = Seite 269 (/startseite/ leitet per 301 auf /). Theme Hello Elementor 3.5.2. Aktive Plugins: Elementor 4.4.2, Elementor Pro 4.4.2, Rank Math SEO 1.0.284, FluentSMTP 2.5.0; inaktiv: Akismet, Hello Dolly. Kein Caching-Plugin, kein separates Formular-Plugin (Formular = Elementor Pro). Wartungsmodus seit 09.12.2026 aus (Seiten öffentlich, 200). Permalinks "Beitragsname" (/anfrage/ usw.). Suchmaschinen-Sperre seit 09.12.2026 aus (Inhaltsseiten index, Impressum und Datenschutz noindex). Rank-Math-Sitemap unter /sitemap_index.xml. Custom Code: CCM19 (565), JSON-LD je Seite (506 bis 515), Verhalten (268).

### Pos. 1 Screendesign
- [x] Prototyp aller Seiten (dieses Repo), vom Kunden abgenommen

### Pos. 2 Umsetzung WordPress
- [x] Wartungsseite aktiv (Elementor Wartungsmodus, 503), am 09.12.2026 wieder ausgeschaltet
- [x] Globale Farben, Fonts (Archivo lokal), Header, Footer (Farben/Fonts über das Kit-CSS, Header 225 und Footer 226 im Theme Builder)
- [x] Startseite (private label reinigungsmittel, reinigungsmittel hersteller)
- [x] /private-label/
- [x] /lohnabfuellung-lohnverpackung/
- [x] /produkte/ (Einstieg in die drei Linien)
- [x] /produkte/fahrzeugpflege-professionell/ (11 Produkte)
- [x] /produkte/fahrzeugpflege-handel/ (6 Produktkarten plus Händleranfrage)
- [x] /produkte/industriereiniger/ (4 Produkte)
- [x] /ueber-uns/
- [x] /karriere/ (inkl. JobPosting-Schema)
- [x] /anfrage/ mit Formular und Qualifizierungsfeldern (Anfrageart, Produkt, Menge, Gebinde), Vorbelegung per ?typ=&produkt=, Mailversand getestet (SMTP, Empfänger info@niku-chemie.de)
- [~] 20 Produkte je mit Bild, Kurzbeschreibung, Gebinden, Datenblatt. Bilder, Texte, Gebinde da; Handel-Bilder zeigen "Bild folgt". OFFEN: Buttons stehen noch als "Datenblatt (PDF)" mit Hinweis "PDF folgt" (21 Stück auf den drei Kategorieseiten), müssen "Datenblatt auf Anfrage" werden

### Pos. 3 Rechtliche Grundlagen
- [~] Impressum: Seite /impressum/ ist online (Inhalt aus dem Prototyp), aber nicht aus dem eRecht24-Generator. manuell prüfen: in eRecht24 erzeugen und abgleichen bzw. einbinden
- [x] Datenschutzerklärung in eRecht24 erstellt (Alfahosting, CCM19 mit AVV, Server-Logs, Kontaktformular, Anfrage per E-Mail/Telefon, Google Fonts lokal, Bewerberdaten)
- [x] Datenschutzerklärung auf /datenschutz/ einbinden (eRecht24-HTML, ohne Abschnitt Analyse-Tools)
- [x] Cookie-Banner in eRecht24/CCM19 konfiguriert (unten, Farben NiKu, nur essenzielle WordPress-Cookies)
- [x] CCM19-Script im <head> aller Seiten einbinden (Custom Code 565, ganze Website; Banner gestylt, Footer-Link "Cookie-Einstellungen")
      `<script src="https://cloud.ccm19.de/app.js?apiKey=9bf6c069b80f6b3ab65a0964614ef64aa02f408c17c1fdcc&domain=6b181f11c5f96d59be09cf13" referrerpolicy="origin"></script>`
- [x] Prüfen, dass keine externen Dienste ohne Einwilligung laden: auf allen 12 Seiten nur cloud.ccm19.de (der Banner selbst); gravatar nur bei eingeloggten Nutzern über die Admin-Leiste
- [ ] AV-Vertrag mit Alfahosting (macht Lukas), danach Datenschutzerklärung aktualisieren. manuell prüfen

### Pos. 4 SEO Onpage
- [x] SEO-Plugin (Rank Math), Titles und Meta-Descriptions aus dem Prototyp übernommen (alle 12 Seiten geprüft)
- [x] H1/H2-Struktur wie im Prototyp (je Seite genau eine H1, Produkt-H2 wie im Prototyp)
- [x] Permalinks mit ue/oe/ae statt Umlauten, Struktur wie im Prototyp
- [x] 301-Weiterleitungen aus docs/301-weiterleitungen.md: über Rank Math > Weiterleitungen statt .htaccess, alle 7 alten URLs liefern 301 aufs neue Ziel. manuell prüfen: .htaccess selbst (nicht einsehbar), ob es weitere alte URLs gibt
- [x] Zusatzdomains per 301: alle (autopflege-privatelabel.de, privatelabel-chemie.de, privatelabel-reinigungsmittel.de, niku-gmbh.de, niku-chemicals.de) auf /private-label/, vom Kunden am 09.12.2026 eingerichtet. Von hier nicht prüfbar (Netz gesperrt), einmal im Browser testen.
- [~] Ladezeit und Mobile: alle Bilder mit width/height, 15 von 28 Mediendateien WebP (Rest JPG/PNG), kein Caching-Plugin, Lighthouse mobil noch nicht gemessen
- [x] Strukturierte Daten: Organization, Service, CollectionPage, ItemList, FAQPage, BreadcrumbList, JobPosting wie im Prototyp (JSON-LD per Custom Code, Rank-Math-Schema aus)
- [ ] Google Search Console verifizieren (DNS-TXT bei Alfahosting) und XML-Sitemap (/sitemap_index.xml) einreichen. manuell prüfen, sinnvoll erst zum Livegang
- [x] Interne Verlinkung mit Keyword-Ankertexten zwischen Leistungs- und Kategorieseiten (1:1 aus dem Prototyp)

### Livegang
- [x] Einstellungen > Lesen: "Suchmaschinen davon abhalten" aus (09.12.2026)
- [x] Wartungsmodus aus (09.12.2026)
- [~] Formular, Weiterleitungen, Cookie-Banner, mobile Ansicht final testen (alles einzeln getestet, Abschlusstest nach dem Livegang)
- [ ] Kunde informieren, Abschlussrechnung (zweite 50 %)
