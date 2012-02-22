# importowanie dokumentów 
* [import dokumentów PK](importpk)


> tekst, konto wn, konto ma, kwota wn, kwota ma, 

* [importowanie raportów kasowych](import kasa)
* [import faktur](import faktur)


#import planu kont
[import planu kont](importPlankont)

> Numer,   Nazwa


## importowanie katalogu towarów
### format DBF (Teta, DCGS) ([przykład](https://github.com/invoicer/invoicer.github.com/blob/master/import/dcgs/MAG00.DBF)) importowane pola:
 
>nazwa, index, sww, pkwiu, jm (miara), vat (stawka), cena, cena_zak

### format faktura NT ([przykład](https://github.com/invoicer/invoicer.github.com/blob/master/import/fakturaNT.xml))

```XML
    <field name="KOD" type="INTEGER" pk="1"/>
          <field name="SYMBOL_TOWARU" type="STRING"/>
          <field name="NAZWA" type="STRING"/>
          <field name="VAT" type="INTEGER"/>
          <field name="CENA" type="CURRENCY"/>
          <field name="CENA_BRUTTO" type="CURRENCY"/>
          <field name="CENA_ZAKUPU" type="CURRENCY"/>
          <field name="CENA_ZAKUPU_BRUTTO" type="CURRENCY"/>
          <field name="CENA_HURT1" type="CURRENCY"/>
          <field name="CENA_HURT1_BRUTTO" type="CURRENCY"/>
          <field name="CENA_HURT2" type="CURRENCY"/>
          <field name="CENA_HURT2_BRUTTO" type="CURRENCY"/>
          <field name="CENA_HURT3" type="CURRENCY"/>
          <field name="CENA_HURT3_BRUTTO" type="CURRENCY"/>
          <field name="J_M" type="INTEGER"/>
          <field name="SWW" type="STRING"/>
          <field name="KOMENTARZ" type="STRING"/>
 ```
### format txt ([przykład](https://github.com/invoicer/invoicer.github.com/blob/master/import/towary.txt))
> NAZWA(NAME), NAZWA2(NAME2), 
> CENA, CENAZAKUPU, 
> GRUPA, SCANCODE, INDEX(INDX, INDEKS, KOD), CENA1(2,3), CENAN1,
> VAT(PODATEK), JM(MIARA), SWW, PKWIU

#importowanie pracowników
