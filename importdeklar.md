#Import Export Deklaracji


## format CSV
```CSV
RODZAJ,miesiac,Urzad,PPESEL,pNazwisko,pImie,pKraj,PWojewodztwo,pPowiat,pGmina,pUlica,pdom,plokal,pMiejscowosc,pKodpocztowy,pPoczta,O25,K25,PNIP,Pdataurodzenia
PIT8C,31.12.2016,212,84022120201,KOWALSKA,Ewa ,22,Śląskie,zabrze,zabrze,kolorowa,2,56,zabrze,41-800,zabrze,1,2500,6102025580,15.05.1985
```

## format TXM
```TXT
DEKLARACJE	 
RODZAJ	VAT 7_14
MIESIAC	30/04/2015
MIEJSCESKL	URZ¤D SKARBOWY W ZABRZU
NAZWISKO	Mazur
IMIE	Dariusz 
NAZWA	MADAR Sp. z o.o.
ULICA	Skˆodowskiej
LOKAL	3
DOM	12d
KRAJ	POLSKA
WOJEWODZTWO	—L¤SKIE
TELEFON	278-66-65
POWIAT	ZABRZE
GMINA	ZABRZE
KODPOCZTOWY	41-819
POCZTA	ZABRZE
REGON	272572754
URODZONY	  /  /    
ZAPLACONO	  /  /    
WYPELNIONO	21/05/2015
JZAPLACONO	0
JWYSLANO	1
P19	     26476.00
P20	      6089.00
P35	     26476.00
P36	      6089.00
P41	      2423.00
P42	       554.00
P45	       554.00
P48	      5535.00
P64	         1.00
P100	        50.00
KOLEJNA	 
RODZAJ	VAT UE KOREKTA_3
MIESIAC	01/05/2016
URODZONY	  /  /    
ZAPLACONO	  /  /    
WYPELNIONO	  /  /    
JZAPLACONO	0
JWYSLANO	0
P17	        55.00
P18	        55.00
P19	        55.00
P20	        55.00
KOLEJNA	 
```

##format XML
```XML
<Deklaracja xsi:schemaLocation="http://crd.gov.pl/wzor/2016/08/05/3412/ http://crd.gov.pl/wzor/2016/08/05/3412/schemat.xsd" xmlns="http://crd.gov.pl/wzor/2016/08/05/3412/" xmlns:etd="http://crd.gov.pl/xml/schematy/dziedzinowe/mf/2016/01/25/eD/DefinicjeTypy/" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:vzd="http://crd.gov.pl/xml/schematy/dziedzinowe/mf/2016/07/29/eD/VATZD/" xmlns:vzt="http://crd.gov.pl/xml/schematy/dziedzinowe/mf/2016/07/29/eD/VATZT/" xmlns:vzz="http://crd.gov.pl/xml/schematy/dziedzinowe/mf/2016/08/03/eD/VATZZ/" xmlns:zzu="http://crd.gov.pl/xml/schematy/dziedzinowe/mf/2016/02/05/eD/ORDZU/">
<Naglowek>
<KodFormularza  kodPodatku="VAT" kodSystemowy="VAT-7 (17)" rodzajZobowiazania="Z" wersjaSchemy="1-0E" >VAT-7</KodFormularza>
<WariantFormularza>17</WariantFormularza>
<CelZlozenia poz="P_7">1</CelZlozenia>
<Rok>2016</Rok>
<Miesiac>09</Miesiac>
<KodUrzedu>0204</KodUrzedu></Naglowek>
<Podmiot1 rola="Podatnik"><etd:OsobaNiefizyczna><etd:NIP>6481007070</etd:NIP><etd:PelnaNazwa></etd:PelnaNazwa>
<etd:REGON>12345678</etd:REGON>
</etd:OsobaNiefizyczna></Podmiot1>
<PozycjeSzczegolowe>
<P_10>0</P_10><P_11>0</P_11><P_12>0</P_12><P_13>0</P_13><P_14>0</P_14><P_15>0</P_15><P_16>0</P_16><P_17>0</P_17><P_18>0</P_18><P_19>0</P_19><P_20>0</P_20><P_21>0</P_21><P_22>0</P_22><P_23>0</P_23><P_24>0</P_24><P_25>0</P_25><P_26>0</P_26><P_27>0</P_27><P_28>0</P_28><P_29>0</P_29><P_30>0</P_30><P_31>0</P_31><P_32>0</P_32><P_33>0</P_33><P_34>0</P_34><P_35>0</P_35><P_36>0</P_36><P_37>0</P_37><P_38>0</P_38><P_39>0</P_39><P_40>0</P_40><P_41>0</P_41><P_42>0</P_42><P_43>0</P_43><P_44>0</P_44><P_45>0</P_45><P_46>0</P_46><P_47>0</P_47><P_48>0</P_48><P_49>0</P_49><P_50>0</P_50><P_51>0</P_51><P_52>0</P_52><P_53>0</P_53><P_54>0</P_54><P_55>0</P_55><P_56>0</P_56><P_57>0</P_57><P_58>0</P_58><P_59>0</P_59><P_60>0</P_60><P_61>0</P_61><P_66>2</P_66><P_67>2</P_67><P_68>1</P_68><P_69>1</P_69><P_74>2016-10-10</P_74>
</PozycjeSzczegolowe>
<Pouczenia>1</Pouczenia>
<Zalaczniki>
<vzd:Wniosek_VAT-ZD>
<vzd:Naglowek>
<vzd:KodFormularza   kodSystemowy="VAT-ZD (1)" wersjaSchemy="2-0E" >VAT-ZD</vzd:KodFormularza>
<vzd:WariantFormularza>1</vzd:WariantFormularza>
</vzd:Naglowek>
<vzd:PozycjeSzczegolowe>
<vzd:P_B  typ="G" >
<vzd:P_BB>dostawca</vzd:P_BB>
<vzd:P_BC>6481007070</vzd:P_BC>
<vzd:P_BD1>lll</vzd:P_BD1>
<vzd:P_BD2>2016-10-10</vzd:P_BD2>
<vzd:P_BE>2016-10-10</vzd:P_BE>
<vzd:P_BF>6</vzd:P_BF>
<vzd:P_BG>6</vzd:P_BG>
</vzd:P_B>
<vzd:P_10>6</vzd:P_10>
<vzd:P_11>6</vzd:P_11>
</vzd:PozycjeSzczegolowe>
</vzd:Wniosek_VAT-ZD>
<zzu:Zalacznik_ORD-ZU>
<zzu:Naglowek>
<zzu:KodFormularza   kodSystemowy="ORD-ZU (3)" wersjaSchemy="1-0E" >ORD-ZU</zzu:KodFormularza>
<zzu:WariantFormularza>3</zzu:WariantFormularza>
</zzu:Naglowek>
<zzu:PozycjeSzczegolowe>
<zzu:P_13>4444&#xD;&#xA;</zzu:P_13>
</zzu:PozycjeSzczegolowe>
</zzu:Zalacznik_ORD-ZU>
</Zalaczniki>
</Deklaracja>
```