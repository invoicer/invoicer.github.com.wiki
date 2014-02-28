Powrót do: [[webapi]] 

`http://127.0.0.1:8001/import.htm?name=EWA;pass=3Jy4ny1Z2Cmm6dRIrklcMA==;docum=INVOICE;file=FPROF18.pdf FPROF18.pdf`

Struktura adresu i znaczenie parametrów webAPI: 
* `http://127.0.0.1:8001/` numer IP
* `import.htm?` polecenie
* `name=EWA;` login użytkownika (istniejące w systemie w opcji **użytkownik**)
* `pass=3Jy4ny1Z2Cmm6dRIrklcMA==;` hasło użytkownika, widoczne w opcji **użytkownik** [dashboard] pole: "autopassword"
* `docum=INVOICE;` rodzaj operacji - w tym przypadku zapisanie w module **faktury elektroniczne**
* `file=FPROF18.pdf` nazwa pliku

Parametr - przesyłany plik

### Przykład umieszczenia FA w bazie faktur elektronicznych za pomocą curl
`curl --data-binary @FPROF18.pdf http://127.0.0.1:8001/import.htm?name=EWA;pass=3Jy4ny1Z2Cmm6dRIrklcMA==;docum=INVOICE;file=FPROF18.pdf`