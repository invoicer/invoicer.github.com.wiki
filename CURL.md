Za pomocą cURL możliwe jest wysyłanie zapytań HTTP, w tym pobieranie z serwerów stron i plików, a także wysyłanie treści formularzy. 
cURL obsługuje m.in. HTTP, HTTPS, FTP, SFTP, FTPS, TFTP, SCP, Telnet, certyfikaty HTTPS, ciasteczka, upload FTP.

Biblioteka cURL udostępniana jest na licencji MIT.testowe wysyłanie

plik można testowo wysłać przy pomocy komendy `CURL` (http://curl.haxx.se)

`curl --data-binary @vat001.txt http://127.0.0.1:8002/import.htm?name=JAKUB;pass=gZNe40n5cJSCzieB3BPMIg==;docum=VAT;file=vat001.fpp`  


### parametry
* `--data-binary`   wysyłany plik jako binarny
* `@vat0021.txt`    nazwa pliku na dysku
* `http:...`         URL docelowy (zawiera paramatry webapi)
* `-k`              pozwala na testy _https_ dla niezaufanego łącza

## Przykład umieszczenia FA Elektronicznej w bazie
`curl --data-binary @FPROF18.pdf http://127.0.0.1:8001/import.htm?name=EWA;pass=3Jy4ny1Z2Cmm6dRIrklcMA==;docum=INVOICE;file=FPROF18.pdf`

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