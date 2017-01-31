# Uruchamianie Madar Mobile
## OS Linux
Program może być uruchamiany z następującymi parametrami:
* ./madarmobile ## uruchomienie programu
* ./madarmobile -d ## uruchomienie programu jako deamon'a
* ./madarmobile -d PORT 8004 ## uruchomienie programu jako deamon'a na porcie 8004
* ./madarmobile -ssl ## uruchomienie aplikacji na SSL
* ./madarmobile -fcgi ## uruchomiemie programu na fcgi

Uruchamianie Madar Mobile od startu systemu (Ubuntu):
* sudo update -rc.d mobile_start defaults

Więcej informacji znajduje się na stronie: [konfiguracja linux](http://madar.com.pl/programy/urumoblinux.htm)

## OS Windows
Z wiersza poleceń program można uruchamiać z następującymi parametrami:
* madarmobile.exe ## uruchomienie programu
* madarmobile.exe -d ## uruchomienie programu jako deamon'a
* madarmobile.exe -d PORT 8004 ## uruchomienie programu jako deamon'a na porcie 8004
* madarmobile.exe -ssl ## uruchomienie aplikacji na SSL

Uruchamianie od startu systemu:
* Dodanie madarmobile.exe jako usługi przy pomocy [srvany](http://support.microsoft.com/kb/137890/pl) 
* [StackOverflow](http://stackoverflow.com/questions/23398520/creating-service-from-executable-instsrv-exe-and-srvany-exe-error-service-s)