## Benötigte Software
* [Microsoft Visual Studio](https://www.visualstudio.com/free-developer-offers/)
* [Sourcetree](https://www.atlassian.com/software/sourcetree) (oder irgendetwas anderes für Git)
* [PuTTY](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html)
* [UMLet](http://www.umlet.com/umlet_14_2/umlet-standalone-14.2.zip)
* [Tiled](https://thorbjorn.itch.io/tiled/download/eyJleHBpcmVzIjoxNDgyMzU4NjA0LCJpZCI6Mjg3Njh9.Rr9C%2bpoI8oKVgB8oDoEHL36GGcc%3d)
* [Lua](https://sourceforge.net/projects/luabinaries/files/5.3.4/Windows%20Libraries/Dynamic/lua-5.3.4_Win64_dllw4_lib.zip/download)
* [Lua Extension für Visual Studio](https://marketplace.visualstudio.com/items?itemName=VisualCPPTeam.VisualStudioExtensionforLua)


## Visual Studio installieren

1. Den Installer über diesen [Link](https://www.visualstudio.com/free-developer-offers/) herunterladen. 
Hierbei bitte Visual Studio Community auswählen.
2. Die benutzerdefinierte Installation auswählen.
3. Folgende Features auswählen:<br/>
   * Programmiersprachen -> Visual C++ -> Allgemeine Tools für Visual C++ 2015 
   * Häufig verwendete Tools -> Alles (außer Git für Windows, falls ihr es schon habt)
   * Desweiteren könnt ihr abhaken was ihr wollt. Es empfiehlt sich aber die default Einstellungen zu übernehmen.
4. Schaltfläche "Installieren" anklicken. Let the magic begin!

## Git einrichten
1. Zuerst braucht ihr ein Paar Schlüssel. Um diese zu generieren bedient ihr euch des tollen Programmes "PUTTYGEN.EXE" der PuTTY-Reihe.
   1. Zuerst gebt ihr in das kleine Textfeld unten rechts im Fenster 4096 ein (Anzahl der Bits im Schlüssel)
   2. __"Generate"__ drücken und die Maus im grauen Feld unter der Progressbar, so lange "randomness" verlangt wird, bewegen.
   3. Einen __Passphrase__ eingeben um euren private Key (den ihr unter keinen Umständen weitergeben dürft!) zu schützen.
   4. Beide Keys __abspeichern__
2. Euren __public key__ (den ihr problemlos weitergeben dürft) zu eurem __GitHub-Account__ hinzufügen:
   1. In euren Settings den Reiter __"SSH and GPG keys"__ auswählen -> Schaltfläche __"New SSH key"__
   2. Nen sinnvollen Titel auswählen und euren public key in das untenstehende Textfeld einfügen. <br/>(__Tipp:__ Die Datei könnt ihr einfach mit dem Editor öffnen.)

## Sourcetree einrichten
1. Sofern noch nicht geschehen, erstellt euch bitte einen kostenlosen Sourcetree bzw. Atlassion Account. Bei der                     Installation von Sourcetree werdet ihr dazu aufgefordert.
2. Ihr müsst noch dafür sorgen, dass euer Key in Sourcetree zur Verfügung steht. Damit ihr nicht jedes mal manuell den Key laden müsst befolgt die Anweisungen [auf dieser Website](http://www.fragenportal.eu/putty-systemstart-pageant-autostart/) (Im Video unten wird es auch nochmal ganz gut erklärt).
2. Öffnet Sourcetree und klickt oben auf _Klonen/Neu_.
3. Im Dialog gebt unter _Source Pfad / URL_ den Link zum Repository ein: `git@github.com:ariogato/Koramu.git`<br/>
Unter _Projektarchiv Typ_ muss stehen _Dies ist ein Git Repository_. Anderenfalls klickt auf Details, um die                                      Fehlerbeschreibung zu sehen.
4. Erstellt einen neuen Ordner, in den das Repository geklont wird - z.B. koramu.
5. Gebt in Sourcetree unter `Zielpfad` eben diesen Pfad an.
6. Klickt auf _Klonen_. Es werden nun alle Projektdateien vom Git-Server auf euren PC geladen.

### Anmerkungen:
Ich habe keine Ahnung wie und was man für SourceTree machen muss, da ich wenig bis gar nicht damit arbeite. Hierzu kann Roman bestimmt einige Hinweise, Ratschläge, etc. geben. 
(Roman hofft sein Eintrag "Sourcetree einrichten" ist hilfreich)

## UMLet
Ihr müsst eigentlich __nichts installieren__. Einfach die heruntergeladenen .zip-Ordner entpacken und die .exe Datei ausführen.

## Tiled
Einfach irgendwo installieren und ihr seid good to go.

## Lua
1. Über den Link herunterladen
2. Eine Systemvariable mit Namen "LUA" erstellen, die den Pfad zum lua Ordner enthält

## Lua Extension für Visual Studio
Herunterladen und Ausführen.
