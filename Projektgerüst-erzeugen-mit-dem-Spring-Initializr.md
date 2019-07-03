Auf der Webseite **Spring Initializr** kann man sich ein Projektgerüst für eine auf *Spring Boot* basierende Java-Anwendung konfigurieren und anschließend als ZIP-Datei herunterladen.

Der *Spring Initializr* findet sich unter der folgenden URL: https://start.spring.io/

Der *Spring Intializr* besteht aus Nutzersicht aus einem Web-Formular, auf dem man z.B. die benötigten Abhängigen auswählen kann. Für unseren Fall ist hierfür auf jeden Fall die Komponente "Spring Web Starter" auszuwählen:


![Screenshot von "Restlet Client" in Chrome-Browser](screenshots/SpringInitializr_AddDependencyWeb.png)

<br>

Letztendlich ist durch Klick auf den Button *"Generate the project"* die ZIP-Datei mit Projektgerüst zu erzeugen und herunterladen. Diese ZIP-Datei enthält eine Ordnerstruktur, die auf dem Entwickler-Rechner zu entpacken ist und die dann in eine Entwicklungsumgebung importiert werden kann. Unter Eclipse geht dies über den Menü-Punkt "File | Import..." und dann die Auswahl der Option "Existing Maven Projects". Es ist der Ordner mit der Datei `pom.xml` zu wählen.