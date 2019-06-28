In der Klasse `DatumUndZeitRestController` gibt es eine Methode, die das Setzen von eigenen HTTP-Response-Headern zeigt:

    @RequestMapping(value = "/datumUndZeitMitResponseEntity", method = RequestMethod.GET, produces = MediaType.TEXT_PLAIN_VALUE)
    public ResponseEntity<String> datumUndZeitMitResponseEntity() {
        
        Date heuteDate = new Date();

        String heuteDatumString = heuteDate.toString();
        
        HttpHeaders eigeneResponseHeader = new HttpHeaders();
        eigeneResponseHeader.set("Server"       , "Spring Boot RestController");
        eigeneResponseHeader.set("Cache-Control", "no-cache"                  );
                  
        return new ResponseEntity<String>(heuteDatumString, eigeneResponseHeader, HttpStatus.ACCEPTED);
    }
        

Die HTTP-Response-Header kann man sich mit den Entwickler-Tools der gängigen Browser anschauen.
Im Firefox-Browser erreicht man diese z.B. unter "Tools | Web Developer | Network".
Nach öffnen der Tools ist die entsprechende URL zu laden, z.B. http://localhost:8080/rest1/datumUndZeitMitResponseEntity bei lokaler Ausführung der Spring-Boot-Applikation.

