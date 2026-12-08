# NiKu Chemie: 301-Weiterleitungen alte Seite -> neue Seite

Quelle: niku-chemie.de/sitemap.xml der alten Seite (Stand 08.12.2026, alte Seite lief extern auf 216.162.200.200).

| Alt | Neu |
|---|---|
| /autopflege | /produkte/fahrzeugpflege-professionell/ |
| /haushaltsreiniger | /private-label/ |
| /industriereiniger | /produkte/industriereiniger/ |
| /lohnabfullung | /lohnabfuellung-lohnverpackung/ |
| /unsere-produkte | /produkte/ |
| /private-label-ubersicht | /private-label/ |
| /uber-uns | /ueber-uns/ |
| /karriere, /impressum, /datenschutz | gleiche Slugs, WordPress ergänzt den Slash |

## .htaccess (ganz oben, vor # BEGIN WordPress, Ordner html/niku-chemie.de)

```apache
# 301 alte Seite -> neue Seite
RedirectMatch 301 ^/autopflege/?$ /produkte/fahrzeugpflege-professionell/
RedirectMatch 301 ^/haushaltsreiniger/?$ /private-label/
RedirectMatch 301 ^/industriereiniger/?$ /produkte/industriereiniger/
RedirectMatch 301 ^/lohnabfullung/?$ /lohnabfuellung-lohnverpackung/
RedirectMatch 301 ^/unsere-produkte/?$ /produkte/
RedirectMatch 301 ^/private-label-ubersicht/?$ /private-label/
RedirectMatch 301 ^/uber-uns/?$ /ueber-uns/
```

## Zusatzdomains (per 301 weiterleiten)
- autopflege-privatelabel.de, privatelabel-chemie.de, privatelabel-reinigungsmittel.de -> https://niku-chemie.de/private-label/
- niku-gmbh.de, niku-chemicals.de -> https://niku-chemie.de/
