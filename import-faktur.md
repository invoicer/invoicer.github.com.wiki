#Importowanie faktur do rejestrów VAT
## format natywny [Madar](import-faktur-madar)

## format DBF (Kamsoft)
* importowane pola

_nrf_ - numer

_NDKR_ - dotyczy

_NIPK_ - kontrahent NIP

* ustawienie kont: z **dane dla FK** pobierane jest konto rozrachunków oraz konta magazynu 1 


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