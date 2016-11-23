##Benötigte Software
* [Microsoft Visual Studio](https://www.visualstudio.com/free-developer-offers/)
* [Sourcetree](https://www.atlassian.com/software/sourcetree) (oder irgendwas anderes für Git)
* [PuTTY](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html)

##Visual Studio installieren

1. Den Installer über diesen [Link](https://www.visualstudio.com/free-developer-offers/) herunterladen. <br/>
Hierbei bitte Visual Studio Community auswählen.
<br/>
2. Die benutzerdefinierte Installation auswählen.
3. Folgende Features auswählen:<br/>
   * Programmiersprachen -> Visual C++ -> Allgemeine Tools für Visual C++ 2015 
   * Häufig verwendete Tools -> Alles (außer Git für Windows, falls ihr es schon habt)
   * Desweiteren könnt ihr abhaken was ihr wollt. Es empfiehlt sich aber die default Einstellungen zu übernehmen.
4. Schaltfläche "Installieren" anklicken. Let the magic begin!

__DONE__

##Git einrichten
1. Zuerst braucht ihr ein Paar Schlüssel. Um diese zu generieren bedient ihr euch des tollen Programmes "PUTTYGEN.EXE" der PuTTY-Reihe.
   1. Zuerst gebt ihr in das kleine Textfeld unten rechts im Fenster 4096 ein (Anzahl der Bits im Schlüssel)
   2. __"Generate"__ drücken und die Maus im grauen Feld unter der Progressbar, so lange "randomness" verlangt wird, bewegen.
   3. Einen __Passphrase__ eingeben um euren private Key (den ihr unter keinen Umständen weitergeben dürft!) zu schützen.
   4. Beide Keys __abspeichern__
2. Euren __private key__ (i. d. R. der mit der Endung .ppk) zur Anwendung __"PAGEANT.EXE"__ hinzufügen <br/>(Linksklick aufs Taskssymbol -> Add Key)
3. Euren __public key__ (den ihr problemlos weitergeben dürft) zu eurem __GitHub-Account__ hinzufügen:
   1. In euren Settings den Reiter __"SSH and GPG keys"__ auswählen -> Schaltfläche __"New SSH key"__
   2. Nen sinnvollen Titel auswählen und euren public key in das untenstehende Textfeld einfügen. <br/>(__Tipp:__ Die Datei könnt ihr einfach mit dem Editor öffnen.)

__DONE__

##Anmerkungen:
Ich habe keine Ahnung wie und was man für SourceTree machen muss, da ich wenig bis gar nicht damit arbeite. Hierzu kann Roman bestimmt einige Hinweise, Ratschläge, etc. geben.
