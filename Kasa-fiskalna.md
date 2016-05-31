⇐ [Home](Home) ⇐ [mfisk](mfisk)

***

### Instalacja na komputerze
Na komputerze, do którego podłączone jest urządzenie, wgrać w osobnym katalogu pliki:

1. [mfisk.exe](mfisk)
1. WinIP.dll 
1. konfig.txt 

Przykład:
```txt
$18	COM10:19200:MUX0:1	5	Elzab
$17	COM8:19200:MUX0:1	5	Elzab
```
> kasa nr 18 na porcie COM10

> kasa nr 17 na porcie COM8

### Wywołanie
Wywołanie programu mfisk z parametrami:

`mfisk HTTP adresIP @nrKASY`

> adresIP - adres, na którym uruchomiony jest madarmobile 

> nrKASY - numer mfisk wybrany w konfiguracji

Przykład:

`mfisk.exe HTTP http://77.253.228.169 @2`

### Konfiguracja programu Madar Mobile
W opcji **administracja - konfiguracja** zakładka **inne**

