
## Wann ist ein POST-Request statt eines GET-Requests zu verwenden? ##

Wenn mit dem HTTP-Request Daten vom Client zur REST-API (Geschäfts-)Daten übertragen werden sollen,
die gespeichert werden sollen (z.B. in einer Datenbank), dann ist statt eines GET-Requests ein
POST-Request zu verwenden.
Wenn zur Erstellung von Statistiken z.B. Suchbegriffe in einer Datenbank gespeichert werden, dann
handelt es sich hierbei nicht um Geschäftsdaten, es kann also ein GET-Request verwendet werden.

Im Gegensatz zu einem GET-Request kann ein POST-Request nicht einfach durch Laden einer URL im Web-Browser
erzeugt werden; es werden spezielle Programme oder Browser-Erweiterungen benötigt, von denen auf dieser
Seite einige Beispiele vorgestellt werden.

`GET` und `POST` sind übrigens sog. HTTP-Verben, es gibt aber noch weitere, siehe z.B. [hier](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods).

<br>


## Rest-Methode für POST-Requests in *Spring Boot* ##

Damit eine Rest-Methode in einer mit *Spring Boot* erstellten Applikation einen POST-Request entgegennimmt muss
in der entsprechenden Annotation `@RequestMapping` das Attribut `method = RequestMethod.POST` gesetzt sein.
Beispiel:

    @RequestMapping(value    = "/datenViaPostRequestEmpfangen", 
                    method   = RequestMethod.POST, 
                    produces = MediaType.TEXT_PLAIN_VALUE)    
    public String datenViaPostRequestEmpfangen( @RequestBody String payloadString) {                    
        
        LOGGER.info("Daten via Post-Request empfangen: \"{}\"", payloadString);
                
        String antwortString = "Daten (" + payloadString.length() + " Zeichen) empfangen.";
        
        return antwortString; 
    }

<br>


## POST-Request in Chrome-Browser mit "Restlet Client" ##

Im Browser *Google Chrome* kann z.B. mit der Erweiterung 
["Restlet Client - REST API Testing"](https://restlet.com/modules/client/)
ein POST-Request abgesetzt werden, was der folgende Screenshot zeigt:

Diese Erweiterung kann im *Chrome Web Store* unter 
[dieser URL](https://chrome.google.com/webstore/detail/restlet-client-rest-api-t/aejoelaoggembcahagimdiliamlcdmfm)
installiert werden.

![Screenshot von "Restlet Client" in Chrome-Browser](screenshots/Chrome_RestletClient_PostRequest.png)

<br>

## POST-Request in Firefox-Browser mit "RESTClient" ##

Im Browser *Mozilla Firefox* kann z.B. mit dem Add-on [RESTClient von Chao ZHOU](https://addons.mozilla.org/fr/firefox/addon/restclient/) ein POST-Request abgesetzt werden, was der folgende Screenshot zeigt:

![Screenshot von "RESTClient" in Firefox-Browser](screenshots/Firefox_RestClient_PostRequest.png)

<br>


## POST-Request mit Stand-Alone-Programm "WizTools.org RESTClient" ##

Außer Browser-Erweiterungen gibt es auch eigentständige Programme, mit denen man POST-Request absetzen kann.
Eines dieser Programme ist ["WizTools.org RESTClient"](https://github.com/wiztools/rest-client).
Da es sich hierbei um ein Java-Programm handelt ist es auf allen gängigen Desktop-Betriebssystemen (also Windows, MacOS und Linux) lauffähig.

Laden Sie [auf dieser Seite](https://github.com/wiztools/rest-client/releases) die neueste Version der Datei "restclient-ui-fat-<version>.jar" herunter.
Öffnen Sie eine Shell (z.B. `cmd.exe` unter Windows, ein Terminal-Fenster unter MacOS oder eine Shell unter Linux) im Verzeichnis mit dieser JAR-Datei und geben Sie die folgenden Befehl ein (bitte genauen Dateinamen der heruntergeladenen JAR-Datei verwenden):

    java -jar restclient-ui-fat-3.7.1.jar

Darauf sollte das Programm starten. Im Tab "Method" wählen Sie `POST` aus und geben die URL der REST-Methode ein:

![Screenshot 1 von WizTools RESTClient](screenshots/WizTools_RESTClient_1.png)

Danach wechseln Sie auf den Tab "Body", wählen "String Body" in der Combobox aus und geben einen kurzen Text in das Eingabefeld darunter ein:

![Screenshot 2 von WizTools RESTClient](screenshots/WizTools_RESTClient_2.png)

Nach Click auf den "Go!"-Button rechts (grüner Doppelpfeil) wird der POST-Request abgeschickt und das Ergebnis im unteren Teil des Programms dargestellt:

![Screenshot 3 von WizTools RESTClient](screenshots/WizTools_RESTClient_3.png)

<br>