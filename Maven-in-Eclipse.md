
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

<br>

![Screenshot von Eclipse: Maven in der Liste der Plug-ins](screenshots/Eclipse_CheckMavenPlugin.png)

<br>

## *Run Configuration* in Eclipse 

Es ist wie folgend beschrieben eine *Run Configuration* für das Maven-Goal `spring-boot:run` anzulegen:

* In einer geeigneten Perspektive (z.B. Perspektive "Java") den Menü-Punkt "Run | Run Configuration ..." aufrufen.

* Im Fenster "Run Configurations" links im Baum unter "Maven Build" einen neuen Eintrag anlegen.

* Der neuen Konfiguration im Feld "Name" einen Namen geben, z.B. "REST-Demo mit Spring Boot". 

* Im Feld "Base directory" den Wert `${project_loc:restapidemo}` eingeben.

* Im Feld "Goals" den Wert `spring-boot:run` eingeben; dies besagt, dass das Goal "run" vom Plugin "spring-boot" ausgeführt werden soll.

<br>

![Screenshot vom Anlegen einer "Run Configuration" in Eclipse](screenshots/Eclipse_RunConfigurationMaven.png)

<br>

Nach dem Start dieser *Run Configuration* sollte im View "Console" von Eclipse sich in etwa folgendes Bild ergeben:

![Screenshot von View "Console" in Eclipse nach erfolgreichem Start Der Anwendung](screenshots/Eclipse_Console.png)

<br>

Durch Klick auf den roten Button ("Terminate") in der Toolbar dieses Views wird die Applikation beendet.