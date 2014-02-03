#Importowanie faktur do rejestrów VAT

## Format natywny [Madar](import-faktur-madar)
Zapis z pozycji **Handel - sprzedaż** w opcji **zapisz dysk**

Odczyt z pozycji **Handel - sprzedaż** w opcji **czytaj z dysku**

@TYPP	     1   

@NUMER	219

@TYP	34

@AKW	0

@NUMERDOK	FA  219/14

@ODBODDZIAL	0

@NADODDZIAL	0

@CELMAGAZYN		3

@KINDEX	4702

@K1	Gabe Iwona Rin

@K2	

@K7	

@K3	ul. M.C Sklodowskiej 12

@K4	39-100 Miedzyrzecz

@K5	

@KSKROT	

@KREGION	     0

@KZNAK	     0

@KLIMIT	0,00

@KNIP	 817-180-88-13 

@KFK	

@ODBNIP	 817-180-88-13 

@SPRZNIP	648-10-07-070

@DATAFA	03/02/2014

@DATAS	03/02/2014

@DATAPL	03/02/2014

@OPIS	got˘wka   

@RAZEMN	      172.50

@RAZEMV	       39.68

98036102  	         1.0000 	  97.5000 	         0.0000 	  23 	    519   

@DOST	            	           0	           0

@CENAE	65.0000

1121302          	         1.0000 	  75.0000 	         0.0000 	  23 	   1119   

@DOST	            	           0	           0

@CENAE	50.0000	            	           0	           0

@CENAE	65.0000

@KONIEC	

## Format DBF (Kamsoft)
* importowane pola

_nrf_ - numer

_NDKR_ - dotyczy

_NIPK_ - kontrahent NIP

* ustawienie kont: z **dane dla FK** pobierane jest konto rozrachunków oraz konta magazynu 1 

## format XML
### format RAKS_R3 
### format Subiekt tag:`FormattedAreaPair`





## format FPP (Comarch F++)

> 48333,"FA","11/01/03","11/01/03","","FA/1/2011","",2,0,1,1,0,
>"PROFEREM","Madar Sp. z o.o.","","ul. Wspólna 8","32-300","Zabrze",
>"PL637-010-30-72","",0,0,0,"SK","S ",0.00,0.00,0.00,0.00,0.00,0.00,0.00,0.00,"",0.00,0.00,0,3,
>"11/02/02",3389.88,0.00,0,0,2194.250000,0.00,0.00,0.00,"JC",0.00,0.00,0.00,0.00,0.00,0.00,0.00,0.00,0.00,0.00,0.00,0.00,0,23.00,2756.00,633.88

* konfiguracja kont w pliku csvkonta.txt (opis pól: 

* id: druga kolumna
* typ: sprzedaż towarów ('T') lub usług ('U')
* id,typ,konto,stanowisko

```txt
FA;U,702-100,1 
EM;T;730-100,2
TK;T;730-400;4
TK;U;702-400;4
FU;T;730-600;6
```


#  sklep internetowy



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