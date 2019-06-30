
## Wann ist ein POST-Request statt eines GET-Requests zu verwenden?

Wenn mit dem HTTP-Request Daten vom Client zur REST-API (Geschäfts-)Daten übertragen werden sollen,
die gespeichert werden sollen (z.B. in einer Datenbank), dann ist statt eines GET-Requests ein
POST-Request zu verwenden.
Wenn zur Erstellung von Statistiken z.B. Suchbegriffe in einer Datenbank gespeichert werden, dann
handelt es sich hierbei nicht um Geschäftsdaten, es kann also ein GET-Request verwendet werden.

Im Gegensatz zu einem GET-Request kann ein POST-Request nicht einfach durch Laden einer URL im Web-Browser
erzeugt werden; es werden spezielle Programme oder Browser-Erweiterungen benötigt, von denen auf dieser
Seite einige Beispiele vorgestellt werden.

<br>


## Rest-Methode für POST-Requests in *Spring Boot*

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


## POST-Request in Chrome-Browser mit "Restlet Client"

Im Browser *Google Chrome* kann z.B. mit der Erweiterung 
["Restlet Client - REST API Testing"](https://restlet.com/modules/client/)
ein POST-Request abgesetzt werden, was der folgende Screenshot zeigt:

Diese Erweiterung kann im *Chrome Web Store* unter 
[dieser URL](https://chrome.google.com/webstore/detail/restlet-client-rest-api-t/aejoelaoggembcahagimdiliamlcdmfm)
installiert werden.

![Screenshot von "Restlet Client" in Chrome-Browser](screenshots/Chrome_RestletClient_PostRequest.png)

<br>

## POST-Request in Firefox-Browser mit "RESTClient"

Im Browser *Mozilla Firefox* kann z.B. mit dem Add-on [RESTClient von Chao ZHOU](https://addons.mozilla.org/fr/firefox/addon/restclient/) ein POST-Request abgesetzt werden, was der folgende Screenshot zeigt:

![Screenshot von "RESTClient" in Firefox-Browser](screenshots/Firefox_RestClient_PostRequest.png)