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

### Czytaj Comarch
Jeśli plik zbudowany nazwa_opispliku.txt wówczas poszukiwany jest szablon j.w.
W przeciwnym wypadku pomijane.
 