# Trinkwasser

[](https://trinkwasser.oklab-potsdam.de/)https://trinkwasser.oklab-potsdam.de/

siehe Protokoll 10.5.

*   EWP anrufen und nach Daten als Tabelle fragen
*   Daten in erforderliches Format umwandeln

----

[](https://github.com/opendata-heilbronn/trinkwasser/tree/master/src)https://github.com/opendata-heilbronn/trinkwasser/tree/master/src

Weiterentwicklung: [](https://github.com/opendata-heilbronn/tapwater)https://github.com/opendata-heilbronn/tapwater

Daten für Potsdam (nur pdf)

[](https://www.swp-potsdam.de/swp/de/wasser/beratung-ewpw/fragen-und-antworten-ewpw/fragen-und-antworten.php)https://www.swp-potsdam.de/swp/de/wasser/beratung-ewpw/fragen-und-antworten-ewpw/fragen-und-antworten.php

Daten wurden uns für die Jahre 2008 und 2011-2015 gegeben

Beispiele

[Heilbronn](http://opendatalab.de/projects/trinkwasser/)

[Berlin](http://berlin.codefor.de/trinkwasser/) ([](http://berlin.codefor.de/trinkwasser/))http://berlin.codefor.de/trinkwasser/)

Karte der Brunnen:

[](http://www.swp-potsdam.de/swp/media/03-wasser_1/pdf-wasser_1/2016-03_ewp_versorgung_wasserwerke.pdf)http://www.swp-potsdam.de/swp/media/03-wasser_1/pdf-wasser_1/2016-03_ewp_versorgung_wasserwerke.pdf

als Geodaten im GeoJSON-Format: [](https://github.com/hfs/trinkwasser-potsdam/blob/master/wasserwerke_potsdam.geojson)https://github.com/hfs/trinkwasser-potsdam/blob/master/wasserwerke_potsdam.geojson

EWP Kontakt

Karsten  Zühlke Sachgebietsleiter Wassermanagement Energie und Wasser Potsdam  GmbH Steinstraße 101 14480 Potsdam   Tel.: 0331 661-2180 Fax: 0331  661-2303 Funk: 0178 37 91 707

Die Stadteile Potsdams sind in der OSM leider nur als Punkte für die Beschriftung, aber nicht als Gebiete erfasst:

![](https://hackpad-attachments.s3.amazonaws.com/odpdm.hackpad.com_trinkwasser_p.626747_1464193923466_osm-babelsberg.tiff)

Dann müsste man jetzt noch klären

*   wie die EWP das Einzugsgebiet der Brunnen definiert (im besten Fall nach Stadteilen)

*   → eine Mischung aus Stadtteilen und Entfernung zum Wasserwerk

*   Brauchen wir noch die Umrisse der Stadtteile von der Stadt Potsdam oder würde obige GeoJSON-Datei über einem OSM-Hintergrund ausreichen?

**Umsetzung Trinkwasser Potsdam**

Baustellenseite: [](http://trinkwasser.h201.com/)http://trinkwasser.h201.com/

trinkwasser.potsdam.io

*   Datenerfassung in Joomla
*   Dateneingabe

*   Datenausgabe Json
*   Anpassung Frontend auf Basis Berlin (fork)
*   Bau einer Karte die als Landingpage den Einzugsbereich der Brunnen zeigt @ [Seba](/ep/profile/vFuPn2e8jVY) wäre das was für dich?

*   Martin redet nochmal mit dem Wassermensch wegen Kartendaten, Restalkalität & möglicher Führung durchs Wasserwerk