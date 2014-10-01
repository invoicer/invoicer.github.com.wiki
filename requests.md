Zapytanie do bazy danych [[Webapi]]

_request.html_

parametry:


* **name** - nazwa użytkownika
* **pass** - pole autopassword w użytkowniku
* **docum** - przedmiot zapytania
* **id** - IDMADAR - identyfikator dla zapytania


*Zapytanie o dane kontrahenta

`http://127.0.0.1:8001/request.htm?name=EWA;pass=3Jy4ny1Z2Cmm6dRIrklcMA==;docum=CUSTOMER;id=15`



###Przykład użycia
zapytanie można testowo wysłać przy pomocy komendy [[CURL]]

`curl  http://127.0.0.1:8002/request.htm?name=JAKUB;pass=gZNe40n5cJSCzieB3BPMIg==;docum=CUSTOMER;id=15;`  
