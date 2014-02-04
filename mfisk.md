Program `mfisk.exe` pozwala na współpracę programu "w chmurze" z urządzeniami podłączonymi lokalnie do komputerów. 

### Podłączenie bez konfiguracji drukarki
```
mfisk HTTP adresIP
```
Rodzaj drukarki fiskalnej i nr portu wybrac w opcji **konfiguracja**.

### Podłączenie drukarki fiskalnej 
```
mfisk HTTP http://94.23.59.221:8001/ RodzajDRUK nrCOM
```

Przykłady:
```
mfisk HTTP http://94.23.59.221:8001/ ELZAB COM1
mfisk HTTP http://94.23.59.221:8001/ POSNET COM2
mfisk HTTP http://94.23.59.221:8001/ ELEMIS COM3
```

### Zdalne uruchomienie odczytu z kas fiskalnych
```
mfisk HTTP adresIP @nrKASY
```
Przykład:
```
mfisk.exe HTTP http://94.23.59.221:8001 @2
```
### Zdalne uruchomienie drukarki metek
```
mfisk HTTP adresIP drukarka 
```
Przykład:
```
mfisk.exe HTTP http://94.23.59.221:8001 drukarka
```

## UWAGI: 
1. Program [mfisk.exe](http://emadar.com/demo/mfisk.exe) należy na komputerze, do którego podłączone jest urządzenie.
1. Skrót z wywołaniem należy wgrać do autostartu.
1. Użyte symbole:
```
Symbol     | Opis
---------- | -------------
adresIP    | oznacza adres, na którym uruchomiony jest madarmobile
RodzajDRUK | moze przyjac nazwy: ELZAB, POSNET, ELEMIS;
nrCOM      | oznacza COM1, COM2 itp
nrKASY     | oznacza numer mfisk wybrany w konfiguracji
-----------| -------------
```
***
Więcej informacji: [Informacje o mfisk'u: ](http://emadar.com/fpc/mxweb.htm)