#Inhaltsverzeichnis
* [Klassen erstellen](#klassen-erstellen)

## Klassen erstellen
Die Klassen wird in __zwei Dateien__ aufgeteilt:
  1. Die __Headerdatei__:
<br/>In diese Datei gehören die __Definitionen__ der Klasse und ihrer Member (Attribute und Methoden)
<br/>Bsp.:

```
// foo.h

#pragma once

class Foo {
public:
   Foo();       // Konstruktor
   ~Foo();    // Destruktor
private:
   // Membervariablen (Attribute)
   int x;
   int y;
public:
   // Memberfunktionen (Methoden)
   void doSomething(int someValue);

   // kleine get-Funktionen können auch in der Headerdatei definiert werden
   int getX() { retrun x; }
   int getY() { return y; }
};
```

  2. Die __Quelldatei__:
<br/>In diese Datei gehören die Deklarationen der Memberfunktionen (und evtl. auch die Initialisierung der statischen Membervariablen)
<br/>Bsp.:
```
// foo.cpp

#include "foo.h"

void Foo::doSomething(int someValue)
{}

```

<br/>
Sobald ihr __extra Dateien__ wie z.B. `iostream` einbeziehen (`#include`) wollt, müsst ihr das in der Headerdatei, unter der Zeile `#pragma once` machen.

<br/>Bitte vergesst außerdem nicht eine kurze Beschreibung der Klasse anzuführen. (siehe unser [Ehrenkodex](https://github.com/ariogato/Koramu/wiki/Unser-Ehrenkodex#artikel-1-kommentare-im-code))