⇐ [Home](Home) ⇐ [mfisk](mfisk)

***

Serwer drukarki fiskalnej [tutorial](http://emadar.com/fpc/mxweb.htm)


Program [mfisk](mfisk) należy zainstalować na komputerze z podłączoną drukarką fiskalną

### Podłączenie bez konfiguracji drukarki
```
mfisk HTTP adresIP
```
Rodzaj drukarki fiskalnej i nr portu wybrac w opcji **konfiguracja**.

Przykład:

`C:/mfisk/MFISK.EXE HTTP http://192.168.10.199:8001`

### Podłączenie drukarki fiskalnej
* Z wywołaniem razem z konfiguracją 
```
mfisk HTTP https://madar7.pl:8001/ RodzajDRUK nrCOM
```
* Parametry
```
ELZAB POSNET NOVITUS VENTO ELEMIS FAREX
COM1 COM2 COM3 COM4 COM5 COM6 COM7 COM8
```
Przykłady:
```
mfisk HTTP https://madar7.pl:8001/ ELZAB COM1
mfisk HTTP https://madar7.pl:8001/ POSNET COM2
mfisk HTTP https://madar7.pl:8001/ ELEMIS COM3
```

### Format pliku
* format pliku (poszczególne pola rozdzielone tabulatorem)
```txt
@NAGL "Firma handlowo - usługowa PUSTYNNA 49 42-198 MIKOŁÓW
@LINIA 1 Sprzedawany towar szt 1,000 A 12,200 12,20
@STOPKA 0 0,00 12,20 FA 6/M00/07 
```

* `NAGL` - do 3 linni
* `LINIA` - lp,nazwa, jm, ilosc, stawka VAT, cena brutto, wartość
* `STOPKA` - rabat, wpłata, razem, uwagi, tryb płatności


### Test działania drukarki
* test działania - **fisk.1** to plik zawierający treść paragonu w w/w formacie
`curl -d fisk.1 http://adres-drukarki`




