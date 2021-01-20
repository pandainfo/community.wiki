<br />
<p align="center">
  <a href="https://github.com/pandainfo">
    <img alt="Team Panda" src="https://avatars2.githubusercontent.com/u/48161788?s=200&v=4" height="100">
  </a>
</p>

# Projektbeschreibung

[➡ Startseite](Startseite)

1. [Überblick](#überblick)
2. [Projektkurzbeschreibung](#projektkurzbeschreibung)
3. [Abnahmekriterien](#abnahmekriterien)
4. [Rechtlicher Rahmen](#rechtlicher-rahmen)
5. [Ist-Zustand](#ist-zustand)
6. [Anforderungskatalog](#anforderungskatalog)
7. [Designanforderungen](#designanforderungen)
8. [Rollen und Verantwortlichkeiten](#rollen-und-verantwortlichkeiten)
9. [Produktfunktionen](#produktfunktionen)
10. [Spezifische Anforderungen](#spezifische-anforderungen)
11. [Entwicklungsanforderungen](#entwicklungsanforderungen)
12. [Frontend-Stack](#frontend-stack)
13. [Referenzprojekte](#referenzprojekte)

## Überblick

Als agiles Projekt vermeiden wir die klassische Trennung in Lastenheft und Pflichtenheft.

Softwareanforderungen (Software requirements specification), Systemanforderungen (System
requirements specification) sowie funktionale Anforderungen werden gemeinsam besprochen.

Das vorliegende Dokument wird anhand von Workshops, Interviews und Team-Meetings laufend
erweitert und umfasst Ziele, Anforderungen, Funktionen und Rahmenbedingungen des Projekts.

Das Dokument soll gleichermaßen Grundlage für die Entwicklung sowie für ein Handbuch sein.

## Projektkurzbeschreibung

> E-Commerce-Plattform mit ISBN- & EDI-Schnittstelle sowie CRM & ERP

[➡ Details](Ziele)

Für eine unabhängige Grätzlbuchhandlung benötigen wir eine Online-Plattform bestehend aus:

* **Webshop** für bequeme Bestellung & Bestellabwicklung über Smartphone, Tablet oder PC
* **CRM-System** inkl. Newsletterfunktionalität zur Kundenbetreuung sowie für Marketing-Kampagnen
* **Warenwirtschaft** für Inventur/Buchbestand sowie für automatisierte Bestellungen bei der Verlagsauslieferung.

## Abnahmekriterien

Es gelten keine besonderen Akzeptanzkriterien (Acceptance Criteria) oder spezielle Bedingungen
für Zufriedenheit (Conditions of Satisfaction). Bevor ein Task als abgeschlossen gilt, muss er
von einem weiteren Team-Member nach dem Vier-Augen-Prinzip einer kurzen Revision unterzogen
werden. Unsere pragmatische Beschreibung von erledigt (Definition of Done) lautet:

> Fertig ist, was funktioniert und vom Team akzeptiert vzw. im Team abgestimmt wurde.

Ziel ist die Einbindung möglichst vieler aktiver [Stakeholder](Stakeholder) in die
Systemkonzeption sowie in die laufende Produktentwicklung anhand von Feebackschleifen.

## Rechtlicher Rahmen

Die Einhaltung von Compliance-Richtlinien wird kontinuierlich in
einem automatisierten und in einem manuellen Prozess überprüft.

* [ ] Barrierefreiheit Stufe A lt. [EN 301 549] (z.B. keine Captchas)
* [ ] Privacy by Design gemäß Datenschutzgrundverordnung (DSGVO)
* [ ] [Datenschutzrecht in Österreich][DSG]
* [ ] Informationspflicht lt. §5 E-Commerce-Gesetz (ECG)
* [ ] Offenlegungspflicht lt. §25 Mediengesetz
* [ ] [Inhalt der Informationspflichten]
* [ ] [Österreichisches IT-Sicherheitshandbuch]
* [ ] BSI-Empfehlungen für [Sicheres Webhosting] (PDF, 143KB)
* [ ] BSI-Empfehlungen für [Sicheres Bereitstellen von Web-Angeboten – Kurzfassung] (PDF, 1MB)
* [ ] BSI-Empfehlungen für [Sicheres Bereitstellen von Web-Angeboten] (PDF, 3MB)

[EN 301 549]: https://www.amberscript.com/de/digitale-barrierefreiheit/digitale-barrierefreiheit-und-die-wcag-2-1-richtlinie "Digitale Barrierefreiheit und WCAG 2.1 Richtlinien"
[DSG]: https://www.dsb.gv.at/recht-entscheidungen/gesetze-in-oesterreich.html "Datenschutzgesetz (DSG)"
[Österreichisches IT-Sicherheitshandbuch]: https://www.sicherheitshandbuch.gv.at/ "Österreichisches Informationssicherheitshandbuch, Version 4"
[Sicheres Webhosting]: https://www.bsi.bund.de/ACS/DE/_/downloads/BSI-CS/BSI-CS_068.pdf "Handlungsempfehlungen für Webhoster"
[Sicheres Bereitstellen von Web-Angeboten – Kurzfassung]: https://www.bsi.bund.de/SharedDocs/Downloads/DE/BSI/Internetsicherheit/isi_web_server_leitlinie.pdf "BSI-Leitlinie zur Internet-Sicherheit"
[Sicheres Bereitstellen von Web-Angeboten]: https://www.bsi.bund.de/SharedDocs/Downloads/DE/BSI/Internetsicherheit/isi_web_server_studie.pdf "BSI-Studie – Technische Langfassung"
[Inhalt der Informationspflichten]: https://www.usp.gv.at/gruendung/gruendung-eines-online-shops/spezielle-informationspflichten-gegenueber-verbrauchern/inhalt-der-informationspflichten.html "USP: Spezielle Informationspflichten gegenüber Verbrauchern"

Diese Dokumente und Policies sind Teil der Projektvereinbarung.

* [ ] Kostenvoranschlag mit möglichst stundengenauer Vorkalkulation
* [ ] Rahmenvertrag inkl. vereinbarter Arbeitszeit und Arbeitskosten
* [ ] Support- & Wartungsvertrag inkl. Service-Level-Agreement (SLA)
* [ ] Muster eines Auftragsverarbeitungsvertrags (AV-Vertrag) nach DSGVO
* [ ] Datenschutzerklärung mit rechtlichen Hinweisen (Informationspflicht)
* [ ] Cookie-Policy mit detaillierter Auflistung verwendeter Cookies
* [ ] Widerrufserklärung für Online-Käufe über den Shop
* [ ] Nutzungsbedingungen für Website, Newsletter, Shop und Social Media
* [ ] Accessibility-Policy samt Infos zu kontinuierlicher Verbesserung
* [ ] Richtlinie zur Einhaltung der Open-Source-Lizenzbestimmungen
* [ ] Free/Libre Open Source Software (OSS) License Compliance Guidelines
* [ ] Copyright-Hinweis und Auflistung sämtlicher Libraries samt Lizenzen
* [ ] Verhaltenskodex für die Teilnahme am Projekt und an Teilprojekten

## Ist-Zustand

Der Webauftritt der Buchhandlung [radicalbookstore.com] ist unzeitgemäß und aufwändig zu warten
und gehört somit von Grund auf erneuert. Über unseren Kulturverein **assoziation panda –**
**Verein zur Förderung des kritischen literarischen Diskurses** möchten wir zudem in einem Blog
unter [pandainfo.org] Buchbesprechungen veröffentlichen. Wir haben hierfür Jekyll in Verbindung
mit [Netlify CMS] evaluiert (siehe [Demo]), uns nun aber aufgrund von Verbreitung, Useability
und Community für das WordPress-Derivat [ClassicPress] entschieden.

[radicalbookstore.com]: https://radicalbookstore.com/ "Buchhandlung & Café Librería Utopía"
[pandainfo.org]: https://pandainfo.org "Website von assoziation panda (TODO)"
[Demo]: https://redtux.github.io/pandainfo.org/
[Netlify CMS]: https://www.netlifycms.org/ "Content Management for Git"
[ClassicPress]: https://www.classicpress.net/ "The business-focused CMS"

## Anforderungskatalog

Die Anforderungsspezifikation entspricht dem Inhalt nach dem klassischen Lastenheft und
beschreibt die Projektanforderungen aus Produktperspektive, sprich aus (nicht-funktionaler)
Sicht der Auftraggeberin **Librería Utopía**.

* [ ] Benutzeroberfläche (User interface) – Frontend-Frameworks für PHP, HTML, CSS, JS
* [ ] Entwicklungstools (Development tools) – GitHub oder GitLab, Composer, NPM, Docker
* [ ] Hardwareanforderungen (Memory requirements) – CPU, RAM, Storage, Netzwerk etc.
* [ ] Kommunikationsschnittstellen (Communication Interfaces) – SFTP, REST APIs, EDI etc.
* [ ] Projektmanagementsoftware (PMS) – [Phabricator] CDE (Collaborative development environment)
* [ ] Systemanforderungen (System requirements) – Betriebssystem, Webserver, DB-System etc.

[Phabricator]: https://github.com/phacility/phabricator "Phabricator Engineering Platform"

## Designanforderungen

* [ ] Die CI beschränkt sich auf das Panda-Logo, die rote Akzentfarbe und die Schriftarten.
* [ ] Der Stil basiert auf [Material Design] und ist weniger verspielt als die alte Website.
* [ ] Die Landing Page `radicalbookstore.com/index.html` ist statisch und wird vom CMS generiert.
* [ ] Der Shop ist über `radicalbookstore.com/shop/` und `shop.radicalbookstore.com` erreichbar.
* [ ] Ein Karussell mit drei bis vier weboptimierten Bildern befindet sich auf jeder Hauptseite.
* [ ] Fonts, CSS, Javascript und Bilder dürfen nicht von Drittdomains nachgeladen werden (DSGVO).
* [ ] Ein schneller Seitenaufbau wird mittels Performancetests, CDN und Caching garantiert.
* [ ] Softwarekomponenten mit Drittanbieter-Cookies sind zu vermeiden bzw. zu deaktivieren.
* [ ] Es ist möglich, zwischen Standard-Theme, Hochkontrast und Dark-Mode zu wechseln.

[Material Design]: https://material.io/design "Material Design Guidelines by Google"

## Rollen und Verantwortlichkeiten

[➡ Stakeholder](Stakeholder)

Benutzer\*inneneigenschaften sowie Gruppen für die rollenbasierte Zugriffskontrolle (RBAC)
werden hier definiert. Ebenso müssen alle Projektverantwortlichkeiten klar festgelegt werden.

## Produktfunktionen

Dieser Bereich entspricht dem Inhalt nach dem klassischen Pflichtenheft und beschreibt das
Fachkonzept, also konkrete funktionale Anforderungen aus technischer Entwicklungsperspektive.

Hier werden auch die Leistungsbeschreibung (Statement of work, SOW) sowie Umfang und Grenzen
des Projekts (Scope statement) festgehalten.

## Spezifische Anforderungen

* [ ] Funktionsbeschreibungen (Functions descriptions)
* [ ] Anforderungen an die Produktimport-Schnittstelle (Product import interface requirements)
* [ ] Anforderungen an die EDI-Schnittstelle (B2B communication interface requirements)
* [ ] Systemanforderungen (System requirements)
* [ ] Leistungsanforderungen (Performance requirements)
* [ ] Datenbankanforderung (Database requirements)

## Entwicklungsanforderungen

* [ ] [Docker] >= v1.13
* [ ] Docker Compose >= v1.12
* [ ] PHP >= 7.1
* [ ] [PHPDocker.io]
* [ ] [Composer]
* [ ] [Bedrock]

[Docker]: https://docs.docker.com/get-docker/ "Get Docker"
[PHPDocker.io]: https://phpdocker.io/generator "PHP Docker Archive Generator"
[Composer]: https://getcomposer.org/doc/00-intro.md#installation-linux-unix-osx "PHP Composer – Installation"
[Bedrock]: https://roots.io/bedrock/ "WordPress Development Boilerplate"

## Frontend-Stack

* [ ] [gulp]
* [ ] [nvm] >= 0.37.0
* [ ] [node.js] >= v10.8.0
* [ ] [npm] >= 6.3.0
* [ ] [Sass] >= 1.32.0
* [ ] [Bootstrap] >= 4.0
* [ ] [Lumberjack]
* [ ] [Webpack]
* [ ] [Laravel Mix]
* [ ] [Vue.js]
* [ ] [BootstrapVue]
* [ ] [Gridsome]
* [ ] [WPGraphQL]

[gulp]: https://gulpjs.com/docs/en/getting-started/quick-start "gulp.js – Quick Start"
[nvm]: https://github.com/nvm-sh/nvm#installing-and-updating "Node Version Manager – Installing and Updating"
[node.js]: https://github.com/nodesource/distributions "Node.js Binary Distributions"
[npm]: https://docs.npmjs.com/cli/v6/configuring-npm/install "Node Package Manager – Install"
[Sass]: https://sass-lang.com/dart-sass "Sass CSS stylesheet language – Install"
[Bootstrap]: https://getbootstrap.com/ "Bootstrap Web Framework"
[Lumberjack]: https://lumberjack.rareloop.com/ "WordPress MVC Framework"
[Webpack]: https://webpack.js.org/ "JavaScript-Bundler"
[Laravel Mix]: https://laravel-mix.com/ "Laravel Mix Webpack Helper"
[Vue.js]: https://vuejs.org/ "Vue.js Framework"
[BootstrapVue]: https://bootstrap-vue.org/ "BootstrapVue Site Builder"
[Gridsome]: https://gridsome.org/ "Gridsome Vue.js CMS"
[WPGraphQL]: https://www.wpgraphql.com/ "GraphQL API for WordPress"

## Referenzprojekte

* [Gridsome WordPress and Bootstrap Starter](https://github.com/pehaa/gridsome-starter-wordpress-bootstrap)
* [WP Headless](https://github.com/aderaaij/wp-headless)
* [WP Headless Theme](https://github.com/aderaaij/wp-headless-theme)
* [Hinge Wordpress](https://github.com/hingeltd/wordpress-starter)
