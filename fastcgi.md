Opis znajduje się na stronie: [fcgi, ssl, proxy](http://madar.com.pl/programy/urumoblinux.htm)

Informacje na stronie:

###     Integracja z domyślnym serwerem HTTP (via FastCGI)
Uruchomienie programu jako samodzielny serwer HTTP (via FastCGI):

`./madarmobile -d -fcgi PORT 2000`

Wpisanie polecenia spowoduje, że program będzie działał jako deamon (praca w tle), przełącza się w tryb Fastcgi i będzie słuchał na porcie 2000. Jeżeli nie zostanie podany parametr PORT - program domyślnie uruchomi się na porcie 8001. Istnieje możliwość uruchomienia aplikacji **na porcie 80**
*        Konfiguracja serwera Lighttpd

```XML
## read proxy.txt for more info w katalogu proxy
proxy.debug = 1
proxy.server = ( "/proxy/" =>
( "localhost" =>
```

```## read proxy.txt for more info w katalogu proxy
proxy.debug = 1
proxy.server = ( "/proxy/" =>
( "localhost" =>
(
"host" => "127.0.0.1",
"port" => 8001
)
)
) ```
*        Konfiguracja serwera Apache
*        Skrypt uruchomienia programu 

###    Uruchamianie programu jako samodzielny program HTTP
*        Wariant via proxy 

###    Transmisja szyfrowana SSL
*        Generowanie certyfikatów i kluczy SSL
*        Integracja serwera Apache z SSL 

###    Skrypty do programu
*        Stop Madar Mobile
*        Aktualizacja i start Madar Mobile 
*     Problemy mogące wystąpić przy uruchamianiu Madar Mobile 