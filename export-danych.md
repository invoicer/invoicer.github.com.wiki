[[Home]] <<

Powiązane >> [[Webapi]] 

Opis zasady importów i eksportów:
[[http://invoicer.blogspot.com/2013/09/madar-importy-i-eksporty-danych.html]]

## dokumenty 
* eksport kasy:  raporty -> dekretacja -> operacje -> zapisz dysk [[format|importkasa]]

* rejestry vat: drukując rejestr zaznaczamy opcję _zapisz TXT do pliku_
[format](exportRejestryVat)
* rejestry magazyn: drukując rejestr zaznaczamy opcję _zapisz TXT do pliku_

1. format natywny `*.zbr` [[exportRejestryVat]]
1. format FPP
1. format CSV
1. format EDI

## słowniki
* towary: z menu lokalnego _zestawienia_ i wybrać żądany format
* kontrahenci: z menu lokalnego _zestawienia_ i wybrać _export do xls_

można również wykonać zwykłe raport i przekonwertować do formatu excel

[Eksport plików do przejęcia danych](https://poznajmadar.blogspot.com/2019/10/eksport-plikow-do-przejecia-danych.html)

## [[raportowanie-API]]




## dashboard -
automatyczny podgląd wskaźników programu bez logowania

`http://127.0.0.1:8001/dashboard.htm?name=AUTO;pass=Ip2HACb+B2KWh22Y4SU4Uw==;procedura=Q;`

parametry:

* **name** - nazwa użytkownika
* **pass** - pole autopassword w użytkowniku

w odpowiedzi otrzymujemy stronę  html
w zależności od ustawień 

## [[bonusAPI]] - integracja z systemem promocyjnym
