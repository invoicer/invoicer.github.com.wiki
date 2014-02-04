Opis znajduje się na stronie: [fcgi, ssl, proxy](http://madar.com.pl/programy/urumoblinux.htm)

Informacje na stronie:

###     Integracja z domyślnym serwerem HTTP (via FastCGI)
Uruchomienie programu jako samodzielny serwer HTTP (via FastCGI):

`./madarmobile -d -fcgi PORT 2000`

Wpisanie polecenia spowoduje, że program będzie działał jako deamon (praca w tle), przełącza się w tryb Fastcgi i będzie słuchał na porcie 2000. Jeżeli nie zostanie podany parametr PORT - program domyślnie uruchomi się na porcie 8001. Istnieje możliwość uruchomienia aplikacji **na porcie 80**
*        Konfiguracja serwera Lighttpd

```XML
<?xml version="1.0" ?>
<Document-Order>
  <Order-Header>
    <OrderNumber>ZAM-12/11/12</OrderNumber>
    <OrderDate>2012-11-12</OrderDate>
    <DocumentFunctinCode>O</DocumentFunctinCode>
  </Order-Header>
  <Order-Parties>
    <Buyer>
      <Name>Klient online</Name>
      <Adress>ulica</Adress>
      <postalCode>ulica</postalCode>
      <City>Miasto</City>
      <email>klient@firma.com</email>
      <NIP>648-10-07-070</NIP>
    </Buyer>
    <Seller>
      <SelerID>Online  shop</SelerID>
    </Seller>
  </Order-Parties>
  <Order-Lines>
    <Line>
      <Line-Item>
        <LineNumber>1</LineNumber>
        <EAN>217000005260</EAN>
        <ItemDescription>bransoletka</ItemDescription>
        <OrderedQuantity>1.00</OrderedQuantity>
        <OrderedUnitNetPrice>115.00</OrderedUnitNetPrice>
      </Line-Item>
    </Line>
  </Order-Lines>
  <Order-Summary>
    <TotalLines>1</TotalLines>
    <TotalOrderedAmount>115.00</TotalOrderedAmount>
  </Order-Summary>
</Document-Order>
```

```## read proxy.txt for more info w katalogu proxy`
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