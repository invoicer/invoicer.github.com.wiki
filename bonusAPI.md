# System promocyjny

## obsługa kart stałego klienta

1. `testbonus=1`
1. `query.php?karta=89000000` : request GET
1. `trans_add.php?klient=99999999&towar=222222&data=20180201&kwota=12,34&rabatk=100&sklep=2;`



## obsługa punktów : zapisywane są w bazie kontaktów lokalnie
1. `testbonus=2`


## obsługa portfela


1. `testbonus=3` : adres serwera w konfiguracji
1. `query.php?karta=89000000` : sprawdzenie karty (metoda GET) , pobranie kwoty zgromadzonej
1. `store.php?klient=99999999` : wysłanie metodą POST pełnej treści dokumentu sprzedaży w formacie SPR


