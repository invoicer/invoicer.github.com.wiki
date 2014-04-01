Na komputerze, do którego podłączone jest urządzenie, wgrać w osobnym katalogu programy:

* [mfisk.exe](http://emadar.eu/demo/mfisk.exe)

* konfig.txt 

Przykład:
```txt
$18	COM10:19200:MUX0:1	5	Elzab
$17	COM8:19200:MUX0:1	5	Elzab
```
** kasa nr 18 na porcie COM10
**kasa nr 17 na porcie COM8

* WinIP.dll 

***
Wywołanie programu mfisk z parametrami:

`mfisk HTTP adresIP @nrKASY`

gdzie:

adresIP - adres, na którym uruchomiony jest madarmobile 

nrKASY - numer mfisk wybrany w konfiguracji


Przykład:

`mfisk.exe HTTP http://77.253.228.169 @2+`
