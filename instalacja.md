# Część serwerowa
## Polecenie wywołania
Program uruchamia się poleceniami:
* Linux
```
./madar64 (wersja 64-bit) 
./madarmobile (wersja 32-bit)
```
* Windows
```
* madarmobile.exe
```
### Możliwe parametry:
```
-ssl - praca na protokole https
-d - uruchomienie w tle, jako demon
PORT xxx - uruchamiany na porcie innym niz 8001
```
Przykład:
```
./madar64 -d -ssl PORT 8100
```
## Transmisja szyfrowana SSL
### Linux
Należy skopiować pliki CAcert.csr,
WSSkey.key, WSScert.crt do katalogu, w którym znajduje sie madarmobile i zmienic ich rozszerzenia
na *.pem. Uruchomic Madar Mobile z parametrem:
```
./madar64 -ssl
```
UWAGA. 
* Na serwerze musi być zainstalowany pakiet OpenSSL.
* Można ustanowić domenę dla wywołanego programu.

### Windows
W katalogu, w którym znajduje sie madarmobile, tworzone są libeay32.dll i ssleay32.dll.

## Uruchamianie
Więcej: 
[Uruchamianie programów Madar Mobile](http://madar.com.pl/kurs/index.htm?http&&&madar.com.pl/kurs/lekcja701.htm)