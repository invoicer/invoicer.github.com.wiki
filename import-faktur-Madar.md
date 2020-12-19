#[[Import danych]] faktur w formacie Madar 
format tekstowy, każdy wiersz składa się z dwu elementów: `etykiety` i wartosci, rodzielonych tabulatorem

W tym formacie eksportowane są rejestry zakupu i sprzedaży z magazynu (zaznaczyć ``Zapisz TXT do pliku``)  oraz rejestry z księgowości również poprzez zaznaczenie ``Zapisz TXT do pliku dysk``
[[exportRejestryVat]]

Plik kopiowany jest do folderu Moje Dokumenty (w przypadku dostępu przeglądarkowego zgłasza się download)

import w ``Rejestry Vat -> operacje -> czytaj dysk``



```txt
#REJESTR
DATA	02/01/2014
DATAFA	31/12/2013
DATAVAT	02/01/2014
DATAZ	07/01/2014
DATAWZ	31/12/2013
DATAWPLYWU 03/01/2014
SZABLON	SZABL-1
NAZWA	KSZ0001                  
TRESC	FV 12/T/06
OPIS	USŁUGA TRANSPORTOWA
BRUTTO  4392.00
NETTOZW	0.00
NETTO22	3600.00
VAT22	792.00
NSTO	0
WALUTA	EUR
DEWIZY	0.00
BRUTTO	4392.00
TYP	    3
KONTOC	204
KONTOA	401-01
KONTOB	
POZKS	    0
KINDEX	1527
K1	P.P.H.U."WA-ZA"
K2	Marzena  Kowalska
K7	
K3	
K4	44-293 Zabrze, Wiejska 88
K5	
KSKROT	WA-ZA
KREGION	     1
KLIMIT	0,00
KNIP	642-000-00-77


@@


```
UWAGI
* `SZABLON`  kod szablonu - automatycznie wypełnia pola,
* `TYP` określa rodzaj rejestru - przykładowo:
+  [3] - zakup materiałów
+  [8] - zakup usług
+  [15] - PZ towary handlowe
+  [99] - IUSL
+  [-34] - faktura VAT
+  [-55] - paragon

* `NETTO?? VAT??` kwoty w poszczególnych stawkach
+ [NETTO23]  : 23%
+ [NETTO8]   : 8%
+ [NETTO92]  : NP
+ [NETTO94]  : vat od paliwa
+ [NETTOPB]  : vat od paliwa (75% odliczenia)
+ [NETTOSM]  : vat od samochodu
+ [NETTONPK]  : nie podlega PDOF
+ [NETTOZW]  : ZW
+ [NETTO93]  : WDT  (sprzedaż do Unii)
* `WALUTA` symbol 3 literowy waluty 

* JPK
+ [MPP] 1 : splitpayment
+ [TP] 1 : kontrahent powiązany
+ [GTU] GTU_12
* `SZABLON` jest identyfikowany po nazwie, definiuje rodzaj i nr stanowiska, jeśli nie ma linii z polem `TYP` - stamtąd pobierany rodzaj dokumentu
* `DATAWZ`  data dostawy towaru przy FA sprzedaży
* `KONTOC` konto rozrachunkowe
