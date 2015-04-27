Die ADFCHHmap soll eine Programm werden um GIS Daten einfach aufzubereiten, so dass ein Anwender sie gut ansehen kann.


Dazu gibt es folgende Features:

* Datenquellen anlegen. minimal: eine CSV Datei mit Lat/Lon in einer Spalte importieren
* Benutzer verwalten: minimal: es gibt einen Admin User mit festen Passwort. Der Admin kann Datenquellen anlegen und Karten erstellen
* Karten erstellen (Hintergrund Layer auswählen, Datenquellen auswählen, angeben wie die Icons von den POIs ausehene sollen, ob nur bestimte POIs (Filter) angezeigt werden sollen.
* Karten freigeben: eine freigegebene Karte kann durch jeden angezeigt werden

Ausbaustufen
* Ein Typo3 plugin für http://hamburg.adfc.de
* Ein Tool, ähnlich wie "Frag den Staat" für Radprobleme in Hamburg, Beispiel: 
 * ein Radfahrer macht ein Foto von einem zugewachsenen Radweg 
 * gibt die Daten mit Standort in die Karte ein
 * die Daten werden evtl. durch freiwillige durchgesehen
 * automatisch per Mail Brief oder Fax an die richtige Stelle (Zuordnung über Bezirks/Stadtteilgrenzen) geschickt.
 * Die Behörde antwortet per E-Mail an unseren Server
 * Der Server Archiviert die Antwort und schickt sie weiter an den Radfahrer.
 * Der Radfahrer bewertet die Antwort
 * Andere Radfahrer sehen den Vorgang
 * Politisch aktive Radfahrer können sich die Vorgänge ansehen und sie z.B. zu Forderungen des ADFCs Hamburg machen.

Technologien:
* Git
* Nodejs
* Postgis Datenbank  / Alternative: SpartiaLite
* Clientseitige Libraries / Werkzeuge, die vermutlich zum Einsatz kommen:
 * Leaflet (für Kartendarstellung)
 * Bootstrap (für moderne und responsive Standard-Designelemente und Formulare)
 * JQuery (für diverse clientseitige Aktionen und Effekte wie Ein-/Ausblenden von Elementen)


Alternativen:

* http://umap.openstreetmap.fr/de/ ist fertig und könnte man ggf. auch irgendwo neu installieren.
* http://docs.geoserver.org/stable/en/user/


Links

* http://codefor.de/hamburg/


