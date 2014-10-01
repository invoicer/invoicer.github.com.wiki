Zapytanie do bazy danych [[Webapi]]

_request.html_

parametry:


* **name** - nazwa użytkownika
* **pass** - pole autopassword w użytkowniku
* **docum** - przedmiot zapytania
* **id** - IDMADAR - identyfikator dla zapytania
* **format** - opcjonalnie dla raportów tekstowych konwersja do PDF

* Raport _csv_ bazy kontrahentów  **CUSTOMERS**

`http://127.0.0.1:8001/request.htm?name=EWA;pass=3Jy4ny1Z2Cmm6dRIrklcMA==;docum=CUSTOMERS`

* Zapytanie o dane kontrahenta  **CUSTOMER** w formacie `XML`

`http://127.0.0.1:8001/request.htm?name=EWA;pass=3Jy4ny1Z2Cmm6dRIrklcMA==;docum=CUSTOMER;id=15;format=XML`

* Raport otwartych pozycji **CUSTOMEROPEN** w formacie `PDF`

`http://127.0.0.1:8001/request.htm?name=EWA;pass=3Jy4ny1Z2Cmm6dRIrklcMA==;docum=CUSTOMEROPEN;id=15;format=PDF`


###Przykład użycia
zapytanie można testowo wysłać przy pomocy komendy [[CURL]]

`curl  http://127.0.0.1:8002/request.htm?name=JAKUB;pass=gZNe40n5cJSCzieB3BPMIg==;docum=CUSTOMER;id=15;`  
