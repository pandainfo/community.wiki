# Module

> [➡ **Details**](Ziele)

Das Projekt wird in fünf Module oder Milestones unterteilt.
Jedes Modul wiederum besteht aus mehreren Entwicklungsphasen.

1. [Prototyp](#prototyp)
2. [Theme-Entwicklung](#theme-entwicklung)
3. [CRM-System](#crm-system)
4. [Produktimporter](#produktimporter)
5. [EDI-Schnittstelle](#edi-schnittstelle)
6. [Kalkulation](#kalkulation)

## Prototyp

> [➡ **pandastic.press**](https://pandastic.press/)

Konzeption, Installation und öffentliche Demo-Version eines Webshops mit Default-Theme
und ohne Schnittstellen für CRM-System, Produktimport (ONIX) und B2B-Bestellung (EDI).

* [ ] Öffentliche Beta zum Testen durch die Community samt Staging-Instanz
* [ ] Suche, Darstellung und Bestellung von Büchern (Artikel)
* [ ] Als SKU / Artikelnr. soll die ISBN/EAN verwendet werden.
* [ ] Zudem existieren Artikel ohne ISBN/EAN wie antiquarische Bücher oder Büchergutscheine.
* [ ] Anbindung zu SumUp, PayPal, Klarna und Stripe für die Bezahlung
* [ ] Module und Themes müssen FLOSS-Software sein.
* [ ] Freie Software / "Open Source": GPL, AGPL, MIT, Apache 2.0 etc.
* [ ] Für Prototyp optional (reicht in einem späteren Schritt):
  * [ ] CRM
  * [ ] Kassensystem
  * [ ] ERP/WaWi
  * [ ] FiBU

## Theme-Entwicklung

> [➡ **pandastic-Theme**](https://github.com/pandainfo/pandastic)

* [ ] Light und Dark Theme mit roter Akzentfarbe (Secondary)
* [ ] [Material Design for Bootstrap]
* [ ] Customized Header samt [Karussell] auf allen [Seiten](Seiten)
* [ ] Statische Landing Page

[Material Design for Bootstrap]: https://mdbootstrap.com/
[Karussell]: https://www.w3schools.com/bootstrap/bootstrap_ref_js_carousel.asp "Bootstrap JS Carousel"

## CRM-System

> [➡ **Details**](CRM)

* [ ] Konzeption, Installation und Demo-Version eines CRM-Systems
* [ ] Erfassung von Kundenaccounts
* [ ] Newsletter-Verwaltung für Marketingkampagnen und Veranstaltungseinladungen
* [ ] Social-Media-Marketing (Facebook, Instagram, Google, Twitter, Yelp)
* [ ] Bestellmanagement

## Produktimporter

> [➡ **Details**](Produktimport)

* [ ] Ablage von Artikeln in einer eigenen MySQL-Datenbank mit und ohne ISBN/EAN
* [ ] Import von Büchern via ONIX-Schnittstelle
* [ ] Import von Metadaten (Titelbilder, Klappentexte, Preise
* [ ] Bestandskatalog der Auslieferungen samt Meldenummern

## EDI-Schnittstelle

> [➡ **Details**](Buchbestellungen)

* [x] Automatischer Datenaustausch bei Bestellungen via [EDI-Schnittstelle]
* [ ] Implementierung der [EDIfact-Nachrichtentypen] ORDERS, ORDRSP, INVOIC, DESADV
* [ ] Bereitstellung elektronischer Lieferscheine (ELS) via FTP, E-Mail etc.
* [ ] Abfrage von Katalogdaten und Bestandsdaten bei der Auslieferung
* [ ] Einbindung einer gängigen EDIfact-Bibliothek für [PHP] oder [JS] (für Parser & Generator)
* [ ] Referenz: [Tools to process EDI messages in UN/EDIFACT format](https://github.com/php-edifact/edifact)

[EDI-Schnittstelle]: https://www.seeburger.com/de/info/was-ist-edifact/ "SEEBURGER: Was ist EDIFACT?"
[EDIfact-Nachrichtentypen]: http://www.unece.org/trade/untdid/d10b/trmd/trmdi1.htm
[PHP]: https://packagist.org/package/search?query=EDIFACT
[JS]: https://asset-packagist.org/package/search?query=EDIFACT&platform=bower%2Cnpm

## Kalkulation

Die Module werden hintereinander abgearbeitet. Die Projektlaufzeit beträgt zwei Jahre.

| **ID** | **Beschreibung** | **Menge**   | **Einzelpreis** | **Gesamtpreis** |
|--------|------------------|-------------|-----------------|-----------------|
| 1      | Prototyp         | 10,00 Std.  | 40,00 EUR       | 400,00 EUR      |
| 2      | Theme            | 20,00 Std.  | 40,00 EUR       | 800,00 EUR      |
| 3      | CRM              | 10,00 Std.  | 40,00 EUR       | 400,00 EUR      |
| 4      | Importer         | 20,00 Std.  | 40,00 EUR       | 800,00 EUR      |
| 5      | EDI-Modul        | 345,00 Std. | 40,00 EUR       | 13.800,00 EUR   |
| –      | Budgetrahmen     | 405,00 Std. | exkl. 20% USt.  | 16.200,00 EUR   |
