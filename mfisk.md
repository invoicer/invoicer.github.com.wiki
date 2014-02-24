Program `mfisk.exe` pozwala na współpracę programu "w chmurze" z urządzeniami podłączonymi lokalnie do komputerów. Głównym zastosowaniem mfisk.exe jest umożliwienie wydruku paragonów fiskalnych z programu przeglądarkowego. Drukarki fiskalane posiadające homologację do pracy w Polsce stosują port RS-232 jako główne medium komunikacyjne. Porty USB są skonfigurowane w ten sposób, że w systemie są widoczne jako RS-232 (wirtualne porty szeregowe). Przeglądarki internetowe do komunikacji korzystają z protokołu HTTP, który nie obsługuje portów RS oraz USB. Z tego powodu obsługa urządzeń podłączonych do komputera za pomocą portów RS zdalnie za pomocą przeglądarki obecnie nie jest możliwa. 

### Instalacja i konfiguracja programu mfisk.exe
Aby możliwy był wydruk paragonu fiskalnego z programu "w chmurze" należy:

1. Pobrać program [mfisk.exe](http://emadar.eu/demo/mfisk.exe) na komputer, do którego podłączone jest urządzenie. Pobrany program należy umieścić np. w folderze`C:\mfisk\`.

1. Należy utworzyć skrót do programu `mfisk.exe`. Następnie utworzony skrót należy wyedytować (_PPM - Właściwości_) i w polu _Element docelowy_ zmienić wpis `C:\mfisk\mfisk.exe` na `C:\mfisk\mfisk.exe HTTP https://madar7.pl:8001` gdzie `https://madar7.pl:8001` jest adresem pod którym użytkownik loguje się do systemu.

1. Następnie należy uruchomić program `mfisk.exe` **z utworzonego wcześniej skrótu**. 

**Uwaga!** Sugeruje się dodanie utworzonego skrótu, do autostartu systemu operacyjnego, gdyż aby możliwe było drukowanie paragonów fiskalnych program musi być uruchomiony z utworzonego skrótu.

### Podłączenie bez konfiguracji drukarki
```
mfisk HTTP adresIP
```
Rodzaj drukarki fiskalnej i nr portu wybrac w opcji **konfiguracja**.

### Podłączenie drukarki fiskalnej 
```
mfisk HTTP https://madar7.pl:8001/ RodzajDRUK nrCOM
```

Przykłady:
```
mfisk HTTP https://madar7.pl:8001/ ELZAB COM1
mfisk HTTP https://madar7.pl:8001/ POSNET COM2
mfisk HTTP https://madar7.pl:8001/ ELEMIS COM3
```

### Zdalne uruchomienie odczytu z kas fiskalnych
```
mfisk HTTP adresIP @nrKASY
```
Przykład:
```
mfisk.exe HTTP https://madar7.pl:8001 @2
```
### Zdalne uruchomienie drukarki metek
```
mfisk HTTP adresIP drukarka 
```
Przykład:
```
mfisk.exe HTTP https://madar7.pl:8001 drukarka
```

## UWAGI: 
1. Program [mfisk.exe](http://emadar.eu/demo/mfisk.exe) należy na komputerze, do którego podłączone jest urządzenie.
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