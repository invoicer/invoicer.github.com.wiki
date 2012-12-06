testowe wysyłanie

plik można testowo wysłać przy pomocy komendy [CURL](http://curl.haxx.se)

`curl --data-binary @vat001.txt http://127.0.0.1:8002/import.htm?name=JAKUB;pass=gZNe40n5cJSCzieB3BPMIg==;docum=VAT;file=vat001.fpp`  


### parametry
* `--data-binary`   wysyłany plik jako binarny
* `@vat0021.txt`    nazwa pliku na dysku
* `http:...`         URL docelowy (zawiera paramatry webapi)
* `-k`              pozwala na testy _https_ dla niezaufanego łącza

