Serwer drukarki fiskalnej [tutorial](http://emadar.com/fpc/mxweb.htm)



program [mfisk](http://madar.com.pl/demo/mfisk.exe) należy zainstalować na komputerze z podłączoną drukarką fiskalną

* uruchomienie w podłączeniu do serwera mobilnego
`C:/mfisk/MFISK.EXE HTTP http://192.168.10.199:8001`

* Z wywołaniem razem z konfiguracją

Przykłady:

`C:/mfisk HTTP http://94.23.59.221:8001/ ELZAB COM1`
`C:/mfisk HTTP http://94.23.59.221:8001/ POSNET COM2`
`C:/mfisk HTTP http://94.23.59.221:8001/ ELEMIS COM3`

* format pliku (poszczególne pola rozdzielone tabulatorem)
```txt
@NAGL "Firma handlowo - usługowa PUSTYNNA 49 42-198 MIKOŁÓW
@LINIA 1 Sprzedawany towar szt 1,000 A 12,200 12,20
@STOPKA 0 0,00 12,20 FA 6/M00/07 
```

* test działania - **fisk.1** to plik zawierający treść paragonu w w/w formacie
`curl -d fisk.1 http://adres-drukarki`