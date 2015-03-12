Opis zasady importów i eksportów:
[[http://invoicer.blogspot.com/2013/09/madar-importy-i-eksporty-danych.html]]

## dokumenty pojedyńcze
*  [dokumenty magazynowe](export faktur)

## dokumenty zbiorczo
* eksport kasy:  raporty -> dekretacja -> operacje -> zapisz dysk [[format|importkasa]]

* rejestry vat: drukując rejestr zaznaczamy opcję _zapisz TXT do pliku_
[format](exportRejestryVat)
* rejestry magazyn: drukując rejestr zaznaczamy opcję _zapisz TXT do pliku_

1. format natywny `*.zbr` [[export-faktur]]
1. format FPP
1. format CSV

## słowniki
* towary: z menu lokalnego _zestawienia_ i wybrać żądany format
* kontrahenci: z menu lokalnego _zestawienia_ i wybrać _export do xls_

można również wykonać zwykłe raport i przekonwertować do formatu excel



## sklep internetowy

[tutorial](http://madar.com.pl/programy/programy.htm?http&&&madar.com.pl/mobile/madmobsklep.htm)
* Przygotować raport - export magazyn stan
* Przygotować użytkownika  ze zdalnym dostępem

komenda pobierania via HTTP [[Webapi]]

`http://127.0.0.1:8001/export.htm?name=SKLEP;pass=IpyH3Cb+BgKWh22YDSU4Uw==;kod=stan; `


W //raportowanie/operacje/generuj URL do raportu// dostępna jest podpowiedź nt. adresu do wskazanego raportu dla aktualnie zalogowanego użytkownika


parametry:

* **name** - nazwa użytkownika
* **pass** - pole autopassword w użytkowniku
* **kod** - nazwa raportu w podsystemie _raportowanie_

w odpowiedzi otrzymujemy plik  wskazanego raportu
w zależności od ustawień 


## dashboard -
automatyczny podgląd wskażników programu bez logowania

`http://127.0.0.1:8001/dashboard.htm?name=AUTO;pass=Ip2HACb+B2KWh22Y4SU4Uw==;procedura=Q;`

parametry:

* **name** - nazwa użytkownika
* **pass** - pole autopassword w użytkowniku

w odpowiedzi otrzymujemy stronę  html
w zależności od ustawień 

## [[Import danych]]
## [[Home]]
