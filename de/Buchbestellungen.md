# B2B-Buchbestellungen via EDI

> EDI steht für Electronic Data Interchange.
> UN/EDIFACT ist der internationale EDI-Standard der Vereinten Nationen.

## Zieldefinition

Unsere Projektziele für die  **EDIFACT-Schnittstelle**  (die eigentliche Herausforderung) sind wie folgt (Verkäufer\*innenansicht):

1. Über den Webshop wird angezeigt, ob ein Titel auf Lager ist:
   1. in der Buchhandlung (Lagerbestand beim Anlegen manuell eingetragen) oder
   2. bei der Auslieferung (automatische Abfrage via EDIFACT-Schnittstelle, DB oder Product-Feed)
2. Wird ein Titel aus dem Lagerbestand der Buchhandlung bestellt, erhalte ich eine Mail.
3. Ist ein Titel in der Buchhandlung nicht lagernd, wird die Bestellung automatisiert an die Auslieferung weitergeleitet.
4. Versandavis und Lieferschein/Rechnung erhalte ich automatisiert (z.B. via FTP).

Bei ONIX geht es also um den Produktimport, bei EDIFACT um B2B-Buchbestellungen direkt bei der Auslieferung.

Wie bei ONIX (XML-File) findet die Kommunikation bei EDIFACT asynchron via FTP/SFTP statt. Eine Konvertierung der Daten in XML und zurück würde wahrscheinlich vollkommen ausreichen.

## Nachrichtentypen

Folgende EDIFACT-Nachrichtentypen (Standards EANCOM D.96A bzw. EANCOM D.01B Media) werden benötigt:

1. EDIFACT Bestelldaten (Nachrichtentyp: ORDERS)
2. EDIFACT Auftragsbestätigung (Nachrichtentyp: ORDRSP)
3. EDIFACT Rechnungsdaten (Nachrichtentyp: INVOIC)
4. EDIFACT Lieferavis (Datenformat: DESADV)

## Programmbibliotheken

PHP- & JS-Bibliotheken etc. (Parser, Generatoren) für EDIFACT sind ebenfalls vorhanden:

* [https://packagist.org/package/search?query=EDIFACT](https://packagist.org/package/search?query=EDIFACT)
* [https://www.npmjs.com/search?q=EDIFACT](https://www.npmjs.com/search?q=EDIFACT)

Am Vielversprechendsten sieht für mich das hier aus: [Tools to process EDI messages in UN/EDIFACT format](https://github.com/php-edifact/edifact "https://github.com/php-edifact/edifact")

## EDI-Standard

Dieser EDI-Standard wird übrigens auch von vielen anderen Branchen genutzt, so dass sich ein solches Plugin bestimmt schnell großer Beliebtheit erfreuen würde. Die API-Dokumentation (Spezifikationen, Schemadefinitionen, Best Practices usw.) ist [hier](https://www.gs1.org/eancom/print/overview), [hier](https://xchange.gs1.org/sites/faq/Pages/if-i-want-to-use-the-gs1-xml-standards-what-documents-should-i-download.aspx) (GS1 EDI) und [hier](https://www.editeur.org/93/Release-3.0-Downloads/) (ONIX) verfügbar.
