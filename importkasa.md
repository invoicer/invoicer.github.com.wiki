#[[import danych]] raportów kasowych
Raporty kasowe i bankowe można zapisać w prostaci pliku TXT do ich automatycznego wczytania  do innej bazy.
Funkcje **zapisz dysk** i *czytaj dysk** są dostępne w opcji _Dekretacja raportów kasowych -> operacje_
Format tekstowy, poszczególne pola zapisane w postaci linii składających się z nazwy pola i jego wartości rozdzielonych tabulatorem. Poszczególne pozycje raportu rodzielone linią `@@`.


```txt
#RAPORTY
@NAZWA	Kasa 2012- 02
@NAZWAK	100
@NAZWA2	Raport kasowy
@DATAOD	01/02/2012
@DATADO	29/02/2012
@SALDO	      1651.20
@DZIENNIK	0
DATA	03/02/2012
DATADOW	10/02/2012
NAZWA	KW 0086
TRESC	Z.zob.43/2012-KSZ 0022/12
TRESC2	KSZ 0022/12
KONTOA	202-2
KONTOC	
TYP	   23
POZ	     1
STOISKO	    0
KWOTA	       923.00
DEWIZY	         0.00
WALUTA	   0
KINDEX	5830
K1	Madar s.c. Andrzej
K2	kowalski
K7	
K3	ul. Wczasowa 10
K4	43-370 Zabrze
K5	
KSKROT	
KREGION	     0
KZNAK	     0
KLIMIT	0,00
KNIP	640-23-77-007
KFK	

@@

DATA	20/02/2012
DATADOW	  /  /    
NAZWA	KP 004
TRESC	wpata do kasy
TRESC2	
KONTOA	139
KONTOC	
TYP	  -27
POZ	     2
STOISKO	    0
KWOTA	      2000.00
DEWIZY	         0.00
WALUTA	   0
KINDEX	1166
K1	Beata Mazur
K2	 
K7	
K3	ul.Kowalczyka18b/3,  
K4	41-800 Zabrze
K5	
KSKROT	
KREGION	     0
KZNAK	     0
KLIMIT	0,00
KNIP	333-333-33-33
KFK	

@@

@KONIEC	  
```