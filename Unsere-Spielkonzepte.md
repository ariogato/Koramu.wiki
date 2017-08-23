# Inhaltsverzeichnis
* [State Machine](#state-machine)
* [Map](#map)
* [Collision Detection](#collision-detection)

# State Machine

Wir implementieren unser Spiel auf Basis einer __FSM (Finite State Machine)__.<br/>
Das heißt, dass unser Spiel zwischen verschiedenen __Zuständen__ (z.B. Pause, Menü) unterscheiden kann und in der Folge auch die zustandsspezifischen Operationen durchführen wird.
Hierzu muss unsere grundlegende Klasse `Game` eine Membervariable besitzen, die unsere ganzen Zustände verwaltet.

![Klassendiagramm](https://github.com/ariogato/Koramu/blob/master/Diagramme/Bilder/state_machine_classes.png)

Im Folgenden ein kleines Diagramm, das unser Konzept veranschaulichen soll:

![basic diagram](https://cloud.githubusercontent.com/assets/10105808/20834886/d24ca9a4-b897-11e6-987b-7a9f12220b88.png)

Die State machine wird als __Stapel__ implementiert (ja, du hast richtig gelesen, wir brauchen tatsächlich etwas, das wir in der Schule gelernt haben...). Der Einfachheit halber wurde auf die Trennung von Struktur und Inhalt verzichtet. Und ja die Ecken sind nicht abgerundet, passiert.

![Stapel Struktur](https://github.com/ariogato/Koramu/blob/master/Diagramme/Bilder/states_stack.png)

# Map
Unser Produkt ist ein 2D-Spiel. Zur Umsetzung der Map verwenden wir das Konzept einer Tile Map (in 64x64 große Bilder unterteilte Map). 
Aus dem Klassendiagramm wird die Zusammensetzung unserer Map ersichtlich:

![Map Struktur](https://github.com/ariogato/Koramu/blob/master/Diagramme/Bilder/Environment_Classes.PNG)
(Anmerkung: "GameState" verwaltet einen Stapel aus "Map"s)


Das Rendern der Spielumgebung geschieht nach folgendem Schema: 
![Rendern](https://github.com/ariogato/Koramu/blob/master/Diagramme/Bilder/Rendern_Map.png)

# Collision Detection
Jegliche Kollision in unserem Spiel wird über die Kollision von Rechtecken modelliert. So besitzen Spielobjekte Kollisionsrechtecke. Tiles mit denen Kollision stattfindet werden in "Tiled" im "CollisionLayer" plaziert. Soll nicht mit dem gesamten Tile kollidiert werden, so müssen zusätzlich in "Tiled" Kollisionsboxen definiert werden (Tiled -> Tilesets -> Tileset mit dem gewünschten Tile -> Tileset bearbeiten -> Tile auswählen -> Kachelkollisions-Editor am rechten Rand).

Die Rechtecke sind alle "axis-aligned" (entlang der Koordinatenachsen ausgerichtet), Kollision kann also nach folgendem Prinzip ermittelt werden:
![Rectangle Collision](https://github.com/ariogato/Koramu/blob/master/Diagramme/Bilder/collision_detection.PNG)

Wurde eine Kollision erkannt, so wird die Bewegung des Objekts in diese Richtung rückgängig gemacht.