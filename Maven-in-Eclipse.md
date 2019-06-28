
## Maven-Plugin für Eclipse

Für die folgenden Schritte muss das Plugin [M2Eclipse (Maven Integration for Eclipse)](http://www.eclipse.org/m2e/) installiert sein.
Die Eclipse-Package "Eclipse IDE for Java Developers " und "Eclipse IDE for Enterprise Java Developers" enthalten dieses Plugin
bereits.

<br>

Nachschauen, ob dieses Plugin in Eclipse installiert ist:

* Menü-Punkt "Help | About Eclipse IDE".
* Button "Installation Details".
* Tab "Plug-ins"
* Suchbegriff "maven".

![Screenshot von Eclipse: Maven in der Liste der Plug-ins](screenshots/Eclipse_CheckMavenPlugin.png)

<br>

## *Run Configuration* in Eclipse 

Es ist die folgende *Run Configuration* für das Maven-Goal `spring-boot:run` anzulegen:

![Screenshot vom Anlegen einer "Run Configuration" in Eclipse](screenshots/Eclipse_RunConfigurationMaven.png)

<br>

Nach dem Start dieser *Run Configuration* sollte im View "Console" von Eclipse sich in etwa folgendes Bild ergeben:

![Screenshot von View "Console" in Eclipse nach erfolgreichem Start Der Anwendung](screenshots/Eclipse_Console.png)

<br>

Durch Klick auf den roten Button ("Terminate") in der Toolbar dieses Views wird die Applikation beendet.