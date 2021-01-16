# Seiten

Die beschriebenen Seiten werden bei jeder Neuinstallation automatisch angelegt.

## Nomenklatur

Der Seitentitel wird stets groß groß geschrieben, während der Seitenname
klein geschrieben wird. Standardsprache ist Deutsch. Übersetzungen auf
Englisch landen in `/en/`. Alle Seitennamen auf Deutsch benötigen zudem
eine permanente Weiterleitung (302) zu den Seitennamen auf Englisch.

Beispiel für die Kontaktseite:

* [ ] Titel *DE*: **Kalender**
* [ ] Titel *EN*: **Calendar**
* [ ] Adresse *DE*: `/kalender/`
* [ ] Adresse *EN*: `/en/calendar/`
* [ ] Redirect *DE*: `/calendar/ -> /kalender/`
* [ ] Redirect *EN*: `/en/kalender/ -> /en/calendar/`

## Grundstruktur

* [ ] Startseite (Home)
* [ ] Blog (Posts)
* [ ] Veranstaltungen (Events)
* [ ] Kalender (Calendar)
* [ ] Kontakt (Contact)
* [ ] Seiten (Sites) [Multisite-Netzwerk]
* [ ] Über uns (About)

## Shop

Dieser Bereich ist für Shop-Besucher\*innen.

* [ ] Kasse (Checkout)
* [ ] Kundenportal [gendern?]
* [ ] Mein Konto (My account)
* [ ] Shop
* [ ] Warenkorb (Cart)

## Social Media

Dieser Bereich ist für Feeds sozialer Netzwerke.

* [ ] FB Reviews
* [ ] Facebook
* [ ] Instagram
* [ ] Reviews (Google)
* [ ] Twitter

## Members

Dieser Bereich ist registrierten User\*innen vorbehalten.

* [ ] Aktivität (Activity)
* [ ] Gruppen (Groups)
* [ ] Mitglieder (Members)

## Compliance

Unsere Compliance-Regeln umfassen Unternehmensrichtlinien und gesetzlich vorgeschriebene Dokumente.

* [ ] Barrierefreiheit (Accessibility) – siehe [WCAG]
* [ ] Cookie-Policy (Cookie Policy)
* [ ] Datenschutzerklärung (Privacy Policy)
* [ ] Impressum (Imprint) inkl. Copyright
* [ ] Lizenz (License)
* [ ] Nutzungsbedingungen (Terms of Service)
* [ ] [OpenChain]
* [ ] Verhaltenskodex (Code of Conduct)
* [ ] Widerrufserklärung (Declaration of Revocation)

[WCAG]: https://www.w3.org/WAI/standards-guidelines/wcag/ "Web Content Accessibility Guidelines by W3C"
[OpenChain]: https://www.openchainproject.org/ "International Standard for Open Source License Compliance"

## Fehlerseiten

Für diese HTTP-Statuscodes existieren dedizierte Seiten.

* [ ] 400: Fehlerhafte Anfrage (Bad request)
* [ ] 401: Authentifizierung erforderlich (Authorization required)
* [ ] 403: Zugriff verboten (Forbidden)
* [ ] 404: Seite nicht gefunden (Page not found)
* [ ] 500: Unerwarteter Serverfehler (Internal server error)

## Taxonomie

Dieser Bereich ist Teil der Suchmaschinenoptimierung (SEO) und
dient neben strukturierter Klassifizierung und Clusteranalyse
insbesondere der besseren Auffindbarkeit von Website-Inhalten.

Im Rahmen des Semantic Web dient die Taxonomie der maschinellen
Nutzung und Verarbeitung von Daten im Internet ([RDF]-Ressourcen).

Zusätzlich zu den gewohnten Metadaten werden alle Seiten mit Tags &
strukturierten Daten für [schema.org] und [Open Graph] angereichert.

Tags, tags, tags! Beschlagwortung, Indexierung, Tagging for the win!

* [ ] Atom Feed / JSON / RSS
* [ ] Kategorien (Categories)
* [ ] Schlagworte (Tags)
* [ ] Sitemap
* [ ] Thema (Tag) [`/tag/label1`, `/tag/label2` etc.]

[RDF]: https://www.w3.org/RDF/ "Resource Description Framework"
[schema.org]: https://schema.org/
[Open Graph]: https://ogp.me/ "The Open Graph protocol"
