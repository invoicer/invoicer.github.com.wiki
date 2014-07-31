#Importowanie faktur do rejestrów VAT
Możliwy do wykonania w opcji: **rejestry VAT - operacje**

1. **czytaj dysk** - m.in.format natywny [Madar]
1. **czytaj Kamsoft** - format dbf
1. **czytaj Comarch**
1. **czytaj Rachmistrz**

## 1. Czytaj dysk
1.CSV
<table border="1"><tr>
<td>index</td><td>  faktura_nr</td>	<td>klient nazwa</td> <td>ulica</td> <td>kod_pocztowy</td> <td>miejscowosc</td> <td>nip </td> <td> netto23 </td> <td> data_faktury </td> <td> termin_zapłaty </td>
</tr><tr><td>4005394251222</td>	<td>Budyń waniliowy</td>	<td>25</td>	
</tr><tr><td>6666736901091</td>	<td>Fasola czarna </td>	<td>68</td>	
</tr><tr><td>4446736910284</td>	<td>Kasza gryczana biała </td>	<td>53</td>	
</tr>
</table>

## 2. Format DBF (Kamsoft)
* importowane pola
```
_nrf_ - numer
_NDKR_ - dotyczy
_NIPK_ - kontrahent NIP
```
* ustawienie kont: z **dane dla FK** pobierane jest konto rozrachunków oraz konta magazynu 1 

## 3. Format FPP (Comarch F++)
PRZYKŁAD
```
48333,"FA","11/01/03","11/01/03","","FA/1/2011","",2,0,1,1,0,
"PROFEREM","Madar Sp. z o.o.","","ul. Wspólna 8","32-300","Zabrze",
"PL637-010-30-72","",0,0,0,"SK","S ",0.00,0.00,0.00,0.00,0.00,0.00,0.00,0.00,"",0.00,0.00,0,3,
"11/02/02",3389.88,0.00,0,0,2194.250000,0.00,0.00,0.00,"JC",0.00,0.00,0.00,0.00,0.00,0.00,0.00,0.00,0.00,0.00,0.00,0.00,0,23.00,2756.00,633.88
```

###Konfiguracja kont w pliku csvkonta.txt 
Struktura pliku
* id: druga kolumna
* typ: sprzedaż towarów ('T') lub usług ('U')
* id,typ,konto,stanowisko

PRZYKŁAD csvkonta.txt 
```txt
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

***

## Format XML
### Format RAKS_R3 
### Format Subiekt tag:`FormattedAreaPair`

***

## Automatyzacje

komenda pobierania via HTTP (POST)
`http://127.0.0.1:8001/import.htm?name=SKLEP;pass=IpyH3Cb+BgKWh22YDSU4Uw==;docum=VAT;file=31012012.fpp `

w ciele wywołania wysyłany jest plik do zaimportowania


###parametry:

* **name** - nazwa użytkownika
* **pass** - pole autopassword w użytkowniku
* **docum** - rodzaj importowanych danych (dla rejestrów VAT = _VAT_ )
* **file** - nazwa pliku, na podstawie rozszerzenia detekcja formatu ( _fpp_ - format Comarch; _spr_ - format Madar; _txt_ format csv)

w odpowiedzi otrzymujemy plik  wskazanego raportu
w zależności od ustawień 

###Przykład użycia
plik można testowo wysłać przy pomocy komendy [[CURL]]

`curl --data-binary @vat001.txt http://127.0.0.1:8002/import.htm?name=JAKUB;pass=gZNe40n5cJSCzieB3BPMIg==;docum=VAT;file=vat001.fpp`  