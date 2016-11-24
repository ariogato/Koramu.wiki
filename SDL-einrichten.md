##SDL herunterladen
1. Development Library herunterladen
  * Durch den Aufruf dieses [Links](http://libsdl.org/release/SDL2-devel-2.0.5-VC.zip) sollte alles automatisch heruntergeladen werden
  * Falls obiger Link nicht funktionieren sollte, ist es auch möglich die Dateien manuell über diese [Seite](http://libsdl.org/download-2.0.php) herunterzuladen. Die SDL2-devel-2.0.5-VC.zip ist gewollt.
2. Nun den zip-Ordner dekomprimieren (entzippen) und den Ordner SDL2-2.0.5 an einem sinnvollen Ort speichern<br/>(nicht in Downloads, sonst wird euer Dateisystem irgendwann verdammt unübersichtlich)

##Systemvariable erstellen
Nun muss eine Systemvariable erstellt werden, damit Visual Studio weiß unter welchem __Pfad__ es nach den ganzen SDL-Dateien suchen soll.
Es bestünde auch die Möglichkeit nur den Pfad an Visual Studio zu übergeben, jedoch entstehen dadurch zahlreiche Komplikationen.

Die Systemvariable soll __`SDL2`__ heißen und soll auf den __SDL-Ordner__ zeigen.

###So wird sie angelegt:
1. 
