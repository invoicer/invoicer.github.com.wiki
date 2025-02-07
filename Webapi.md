[[Home]] <<

***

# Ustawienia
Konieczny użytkownik z uprawnieniami _zdalny dostęp_ oraz _remote requests_

Sposób tworzenia w sekcji konfiguracja: [Wysyłanie komunikatów przez curl](Wysyłanie-komunikatów-przez-curl)


# Przykłady

[[Eksport rachunku wyników z ewidencji ryczałtowej|API-eksport-rachunku-wyników-z-ewidencji-ryczałtowej]]
`http://127.0.0.1:8001/report.htm?name=remote;pass=6eaiLmzne6LMWNPY7YL66Q==;report=ewdprofit;date=04022025; `

[[Eksport rachunku wyników z KPiR|API-eksport-rachunku-wyników-z-KPiR]]
`http://127.0.0.1:8001/report.htm?name=remote;pass=6eaiLmzne6LMWNPY7YL66Q==;report=kprprofit;date=04022025; `

[[export stanu i cen towarów|export-danych]]
`http://127.0.0.1:8001/export.htm?name=SKLEP;pass=IpyH3Cb+BgKWh22YDSU4Uw==;kod=stan; `

[[import faktur]]
`http://127.0.0.1:8001/import.htm?name=SKLEP;pass=IpyH3Cb+BgKWh22YDSU4Uw==;docum=VAT;file=31012012.fpp`

[[wysyłanie zamówień]]
`http://127.0.0.1:8001/import.htm?name=SKLEP;pass=IpyH3Cb+BgKWh22YDSU4Uw==;docum=ORDER;file=0001.xml`

[[wysyłanie faktur elektronicznych]]
`http://127.0.0.1:8001/import.htm?name=EWA;pass=3Jy4ny1Z2Cmm6dRIrklcMA==;docum=INVOICE;file=FPROF18.pdf`

w ciele zapytania zawartość pliku pdf

[pobieranie danych kontrahenta](requests)
`http://127.0.0.1:8001/request.htm?name=EWA;pass=3Jy4ny1Z2Cmm6dRIrklcMA==;docum=CUSTOMER;id=15`

pobranie danych kontrahenta o IDMADAR=15

[[przenoszenie wiadomości serwisowych]]
`http://127.0.0.1:8001/import.htm?name=EWA;pass=3Jy4ny1Z2Cmm6dRIrklcMA==;docum=message;file=text`


### [[program CURL]]  testowanie połączeń
### [[Wysyłanie komunikatów przez curl]]
### [[Wysyłanie komunikatów przez XMLHttpRequest]]