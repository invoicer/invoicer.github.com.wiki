Powrót: [[Import dokumentów do rejestru VAT|import faktur]]

# Szablony księgowe 
Używane są przy importach:

1. Czytaj dysk 
1. Czytaj Rachmistrz
1. Czytaj Comarch 

### Czytaj dysk
Szablon jest wybierany, jeśli nazwa z kolumny "szablon" jest zgodna z nazwą szablonu z pola "kod".
W przeciwym wypadku szablon jest pomijany.

### Czytaj Rachmistrz
Dane są wczytywane jedynie wtedy gdy istnieje szablon z wprowadzoną nazwą w pole "kod" taką samą jak prefix importowanego pliku z dodanym typem dokumentu.

    Przykład:
    szablony księgowe, pole kod: Koma2PZ
    plik: Koma2_112015.epp

To wówczas  po wczytaniu dokumentów z pliku zostaną one "oznaczone" odpowiednim szablonem i wypełnione pola zgodnie z nim.
Więcej informacji: [BLOG: Import do rejestrów VAT ](http://poznajmadar.blogspot.com/2017/11/import-do-rejestrow-vat.html)

### Czytaj Comarch
Jeśli plik zbudowany nazwa_opispliku.txt wówczas poszukiwany jest szablon j.w.
W przeciwnym wypadku pomijane.

#Konfiguracja kont w pliku csvkonta.txt 

Struktura pliku:

    id, typ, konto, stanowisko, id_madar

* id: rodzaj dokumentu wczytywanego (pierwotnie w pliku)
* typ: sprzedaż towarów ('T') lub usług ('U')
* id_madar: rodzaj dokumentu w Madar (rejestr)


    PRZYKŁAD csvkonta.txt 
```
 FA;U,702-100,1 
 EM;T;730-100,2
 TK;T;730-400;4
 TK;U;702-400;4
 FU;T;730-600;6
 ZR;;310;2;PZ
 ZRK;;310;4;KPZ
 OF;;310;5;PZ
 OFK;;310;5;KPZ
```
