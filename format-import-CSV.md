<table border="1"><tr>
<td>typ</td><td>  faktura_nr</td><td>klient nazwa</td> <td>ulica</td> <td>kod_pocztowy</td> <td>miejscowosc</td> <td>nip </td> <td> netto23 </td> <td> vat23 </td><td> data_faktury </td> <td> termin_zapłaty </td>
</tr><tr><td>FV</td>	<td>589/14</td>	<td>Kowalczyk Sp. z o.o.</td><td>Jasna 987</td><td>44-100</td><td>Gliwice</td> <td>9874562514</td> <td>100</td><td>23</td><td>14.07.2014</td><td>21.07.2014</td>
	
</tr>
</table>

Nazwy pól zawarte są w pierwszym wierszu. Następuje detekcja znaku rozdzielającego (`TAB` albo średnik). Nazwy pól mogą zawierać spacje, podkreślenia (są usuwane), polskie litery (zamieniane); nie ma znaczenia wielkość liter.

### Pola opisujące kontrahenta:
* NAZWA, NAZWA1, NAZWA2, NAZWAKLIENTA, NAZWANABYWCY 
* ADRESKLIENTA, MIESCOWOŚĆ, MIASTO, KODPOCZTOWY, ULICA, ADRES,
* NIP
* KREGION, KFK, KHANDLOWIEC
* AKRONIM, KSKROT

### Pola opisujące dokument:

* DOKUMENT, FAKTURA, FAKTURANR
 `   wczytywane do pola <dokument>,  nadaje własny jeżeli pole puste `

* DOTYCZY, TREŚĆ
   `wczytywane po pola <treść>`

* DATA, DATAOTRZYMANIA, DATASPRZEDAZY  
  `pole <data księgowania>`
* DATAWYSTAWIENIA, DATAFAKTURY: data dokumentu
* DATAVAT 
 ` pole <data VAT>`
* TERMINZAPLATY, TERMINPLATNOŚCI
* DATAWYPLYWU DATAWPLYWUFAKTURY
* OPIS

### JPK
* MPP - podzielona płatność
* TP  - kontrahent powiązany 
* GTU 

###  Stawki VAT
* NETTO23, VAT23, NETTO8, VAT8, NETTO5, VAT5, NETTO0, NETTOZW, NETTONP, 
* NETTOoo, VAToo  odwrotne obciążenie
* NETTOIUSL, VATIUSL  import usług art 22
* NETTOWNT, VATWNT nabycie wewnątrzunijne
* NETTOMRZ - wartość zakupu marża



* K19, K20, K44, K45 
(zgodne ze specyfikacją JPK) - pozwala również na rozróżnienie dokumentu 

### Rozróżnienie rodzaju dokumentu (zakup / sprzedaż):

* SZABLON

* typ
```
ZAKUP - zakupy towarów
PZ - przyjęcie zewnętrzne
KRPZ - korekty zakupu towarów
KSZ - zakupy materiałów
KSZU - zakupy usług
SRTRW - środki trwałe
FA,FV,FS, - faktury sprzedazy
KFV,FAK,FSK - faktury sprzedaży korekta
WDT - wewnątrzunijna dostawa towarów
WNT - wewnątrzunijne nabycie towarów
IUSL - import usług
EUSL - import usług art 22
FPR - faktura do paragonu
REK - korekta opodatkowania
REK49 - korekta opodatkowania pol 49
```


### Detekcja polskich liter 
* standardowo strona 852
* w piewszej linii  pole `1250` lub `UTF8` to następuje zmiana strony kodowej
* jeżeli nazwa pola z polskimi znakami to następuje detekcja (`MIEJSCOWOŚĆ`)
* pliki z BOM automatycznie ustawiane jest `UTF8`
* [[CSV - kodowanie polskich znaków|CSVkodowanie]]

### Przykłady:
* [plik csv z kolumnami K  - JPK_VAT_2 obowiązuje od 01.01.2017](https://raw.githubusercontent.com/invoicer/invoicer.github.com/master/import/csv/vatstawki.csv)
* [plik csv z kolumnami VAT23 - JPK_VAT_1](https://raw.githubusercontent.com/invoicer/invoicer.github.com/master/import/csv/vatstawki.csv)
* [plik csv z kolumnami K_45 - JPK_VAT_1](https://raw.githubusercontent.com/invoicer/invoicer.github.com/master/import/csv/vatPolaK)

### [[import-faktur]]