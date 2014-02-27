Za pomocą `cURL` (http://curl.haxx.se) możliwe jest wysyłanie zapytań HTTP, w tym pobieranie z serwerów stron i plików, a także wysyłanie treści formularzy. 
cURL obsługuje m.in. HTTP, HTTPS, FTP, SFTP, FTPS, TFTP, SCP, Telnet, certyfikaty HTTPS, ciasteczka, upload FTP.

`curl --data-binary @vat001.txt http://127.0.0.1:8002/import.htm?name=JAKUB;pass=gZNe40n5cJSCzieB3BPMIg==;docum=VAT;file=vat001.fpp`  

### Parametry
* `--data-binary`   wysyłany plik jako binarny
* `@vat0021.txt`    nazwa pliku na dysku
* `http:...`         URL docelowy (zawiera paramatry webapi)
* `-k`              pozwala na testy _https_ dla niezaufanego łącza

## Przykład umieszczenia FA w bazie faktur elektronicznych
`curl --data-binary @FPROF18.pdf http://127.0.0.1:8001/import.htm?name=EWA;pass=3Jy4ny1Z2Cmm6dRIrklcMA==;docum=INVOICE;file=FPROF18.pdf`

Struktura adresu i znaczenie parametrów webAPI: 
* `http://127.0.0.1:8001/` numer IP
* `import.htm?` polecenie
* `name=EWA;` login użytkownika (istniejące w systemie w opcji **użytkownik**)
* `pass=3Jy4ny1Z2Cmm6dRIrklcMA==;` hasło użytkownika, widoczne w opcji **użytkownik** [dashboard] pole: "autopassword"
* `docum=INVOICE;` rodzaj operacji - w tym przypadku zapisanie w module **faktury elektroniczne**
* `file=FPROF18.pdf` nazwa pliku

## przykład zapytania curl w PHP

```perl
$url = 'https://127.0.0.1:8001/import.htm?name=USER;pass=kKN5ME1yY0xdtOOiWGg==;docum=ORDER;file=ORDER1.xml'; 
$file = realpath('ORDER14.xml'); // plik ORDER4.xml znajduje się w tym samym katalogu co skrypt
$data = array('file'=>'@'.$file); // Tworzenie tablicy zmiennych POST do wysłania $ch = curl_init();
curl_setopt($ch, CURLOPT_SSL_VERIFYPEER, false); // nie sprawdzaj kluczy SSL 
curl_setopt($ch, CURLOPT_URL,$url); // Podanie adresu url ze zmiennej $url 
curl_setopt($ch, CURLOPT_POST,1); // ustawienie curla na wysyłanie zmiennych metodą POST
curl_setopt($ch, CURLOPT_POSTFIELDS, $data); // Podanie zmiennych POST z tablicy zmiennych $data
$result = curl_exec ($ch); curl_close ($ch); echo $result; // Wypisanie odpowiedzi serwera MadarMobile 
```