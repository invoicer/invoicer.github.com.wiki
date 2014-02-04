Program `mfisk.exe` pozwala na współpracę programu "w chmurze" z urządzeniami podłączonymi lokalnie do komputerów. Należy na komputerze, do którego podłączone jest urządzenie, wgrać program mfisk.

1. Podłączenie bez konfiguracji drukarki
```
mfisk HTTP adresIP
```
Rodzaj drukarki fiskalnej i nr portu wybrac w opcji **konfiguracja**.
1. Podłączenie drukarki fiskalnej 
```
mfisk HTTP http://94.23.59.221:8001/ RodzajDRUK nrCOM
```

Przykłady:
```
mfisk HTTP http://94.23.59.221:8001/ ELZAB COM1
mfisk HTTP http://94.23.59.221:8001/ POSNET COM2
mfisk HTTP http://94.23.59.221:8001/ ELEMIS COM3
```

1. Zdalne uruchomienie odczytu z kas fiskalnych
```
mfisk HTTP adresIP @nrKASY
```
Przykład:
```
mfisk.exe HTTP http://94.23.59.221:8001 @2
```
1. Zdalne uruchomienie drukarki metek
```
mfisk HTTP adresIP drukarka 
```
Przykład:
```
mfisk.exe HTTP http://94.23.59.221:8001 drukarka
```

## UWAGI: 
1. Skrót z wywołaniem należy wgrać do autostartu.
2. Użyte symbole:
* adresIP - oznacza adres, na którym uruchomiony jest madarmobile
* RodzajDRUK - moze przyjac nazwy: ELZAB, POSNET, ELEMIS;
* nrCOM - oznacza COM1, COM2 itp
* nrKASY - oznacza numer mfisk wybrany w konfiguracji

Więcej informacji: [Informacje o mfisk'u: ](http://emadar.com/fpc/mxweb.htm)