## HTTP-Response-Headers & Status-Code setzen

In der Klasse `DatumUndZeitRestController` gibt es eine Methode, die das Setzen von eigenen 
[HTTP-Response-Headern](https://developer.mozilla.org/en-US/docs/Glossary/Response_header) zeigt:

    @RequestMapping(value    = "/datumUndZeitMitResponseEntity", 
                    method   = RequestMethod.GET, 
                    produces = MediaType.TEXT_PLAIN_VALUE)
    public ResponseEntity<String> datumUndZeitMitResponseEntity() {
        
        Date heuteDate = new Date();

        String heuteDatumString = heuteDate.toString();
        
        HttpHeaders eigeneResponseHeader = new HttpHeaders();
        eigeneResponseHeader.set( "Server"       , "Spring Boot RestController" );
        eigeneResponseHeader.set( "Cache-Control", "no-cache"                   );
                  
        return new ResponseEntity<String>( heuteDatumString, 
                                           eigeneResponseHeader, 
                                           HttpStatus.ACCEPTED // 202
                                         );
    }

Auch der HTTP-Status-Code wird auf einen speziellen Wert gesetzt, nämlich [`ACCEPTED` (202)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/202).

<br>

## HTTP-Response-Headers & Status-Code anzeigen

Die HTTP-Status-Code und den HTTP-Response-Header kann man sich mit den Entwickler-Tools der gängigen Browser anschauen.
Im Firefox-Browser erreicht man diese z.B. unter *"Tools | Web Developer | Network"* (siehe auch Screenshot unten).
Nach Öffnen des Tools ist die entsprechende URL zu laden, z.B. bei lokaler Ausführung unter der folgenden URL: 

    http://localhost:8080/rest1/datumUndZeitMitResponseEntity

<br>    

![Screenshot von Tab "Network" in den Web-Developer-Tools von Browser "Firefox"](screenshots/Firefox_NetworkTab.png)

