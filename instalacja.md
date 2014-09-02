# Część serwerowa
## Polecenie wywołania
Program uruchamia się poleceniami:
1.Linux
* ./madar64 (wersja 64-bit) 
* ./madarmobile 
1.Windows
* madarmobile.exe

### Możliwe parametry:
* -ssl praca na protokole https
* -d uruchomienie w tle, jako demon
* PORT xxx uruchamiany na porcie innym niz 8001
## Uruchomienie jako demon
Demon (ang.) daemon – program lub proces, wykonywany wewnatrz srodowiska systemu operacyjnego,
bez koniecznosci interakcji z uzytkownikiem.
./madar64 -d
2.1.3 Transmisja szyfrowana SSL
SSL odpowiada za dwie rzeczy: szyfrowanie danych, miedzy warstwa transportu a warstwa aplikacji
TCP oraz autoryzacje tozsamosci serwera wzgledem klienta. Protokół ten szyfruje wszystkie dane
wychodzace z aplikacji i deszyfruje dane, wchodzace do aplikacji. Przegladarka zgłasza takie zapytanie
poprzez protokół HTTPS.
Wymagajac pracy przez SSL w systemie operacyjnym Linux nalezy skopiowac pliki CAcert.csr,
WSSkey.key, WSScert.crt do katalogu, w którym znajduje sie madarmobile i zmienic ich rozszerzenia
na *.pem. Uruchomic Madar Mobile z parametrem:
./madar64 -ssl
UWAGA. Mozna ustanowic domene dla wyołanego programu.
2.1.4 Port
./madar64 -d -ssl PORT 8100
2.1.5 Katalogi
Dla potrzeb uruchomienia program Madar7 została przyjeta nastepujaca struktura katalogów:
/mnt/ program
/mnt/bat/ skrypty
/mnt/madar/ baza danych do programu
/home/administrator/ pomocnicze do komunikacji z zewnetrzem
2.2 Skrypty
Skrypty, które zainstalowane sa na serwerze maja na celu pełnienie róznych funkcji jak uruchamianie
i zatrzymywanie programu, wykrywanie błednych działan systemu i próbe ich naprawy bez udziału
człowieka w celu zapobiezenia ewentualnej awarii (watchdog) oraz wymiane programu, która podnosi
go do kolejnych, wyzszych wersji oprogramowania.