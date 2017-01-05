# Inhaltsverzeichnis
* [Logging](#logging)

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