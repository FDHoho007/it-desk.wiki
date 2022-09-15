Die Gerätetypen sind stark im Code verankert. Sollte ein neuer Typ hinzugefügt werden erfordert dies manuelle Arbeit im Code.

1. Lege unter include/model/device eine Klasse für den neuen Gerätetyp an. Diese muss von Device oder einer Unterklasse (siehe include/model/device/abstract) erben. Ein Konstruktor muss vorhanden sein. Die Klassenkonstante ID muss auf den kleinsten positiven nicht verwendeten Wert gesetzt werden. Also auf den bisherigen höchsten Wert+1.

2. In include/util/Constants.php müssen die Klassenkonstanten ARTIKEL und TYPES angepasst werden indem an der Artikel und Name des neuen Gerätetyps an das Ende des jeweiligen Arrays angehängt werden.

Sollte der neue Gerätetyp zusätzliche Attribute erfordern muss zusätzlich das Datenbankschema in include/util/Database.php und manuell in der Datenbank angepasst werden und in allen abstrakten Unterklassen von Device in include/model/device/abstract die save Method entsprechend erweitert werden.
+ wordpress/admin/devices.php
(Dieser Fall wurde bis jetzt nicht getestet.)