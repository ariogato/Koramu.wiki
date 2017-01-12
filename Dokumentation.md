# Inhaltsverzeichnis
* [Texturen](#texturen)
* [Logging](#logging)

## Texturen

Für die Singleton-Klasse `TextureManager` existiert ein typedef: `TheTextureManager`
Die Klasse kann Texturen __speichern__ und diese entsprechend __rendern__.

* [Texturen in den TextureManager laden](#texturen-in-den-texturemanager-laden)

### Texturen in den TextureManager laden
Einfach die Funktion `TextureManager::load` aufrufen und die entsprechenden Parameter übergeben.

__Parameterbeschreibung:__<br/>
1. id (string): Eine Id für die Textur, mit der später auf die Textur zugegriffen wird<br/>
2. fileName (string): Den __Pfad__ (nicht nur den Dateinamen) der .png-Datei<br/>
3. renderer (SDL_Renderer*): Einfach `TheGame::Instance()->getRenderer()`<br/>

## Logging
Wir haben eine Klasse `Logger`, auf die `Game` zwei Referenzen hat. Einmal für Fehlermeldungen und einmal für normale Logausgaben (`errorLog` & `standardLog`).

Um etwas zu Loggen müsst ihr nun einfach eine __Log-Funktion von `Game` (entweder `logError` oder `logStandard`) aufrufen__ und den zurückgegebenen Wert einfach wie `std::cout` behandeln. Um diese Funktion aufrufen zu können müsst ihr wiederum Game.h einbeziehen (`#include "Game.h"`).

_Anmerkung_: Es macht keinen Sinn, die Rückgabe in einer eigenen Variable zu speichern.

Bsp.:
```
//  In einer beliebigen Klasse

TheGame::Instance()->logError() << "Etwas ist schiefgelaufen!" << std::endl 
                                << "Außerdem ist dies eine schöne Zahl: " << 1000017 << std::endl;
```