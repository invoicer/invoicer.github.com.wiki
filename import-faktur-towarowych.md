# Położenie opcji
1. Zapis z pozycji **Handel - sprzedaż**  -> zapisz dysk
1. Odczyt z pozycji **Handel - sprzedaż** -> czytaj z dysku
1. Odczyt z pozycji **Handel - przyjęcie PZ** -> czytaj z dysku


# Obsługiwane formaty
* XML-EDI
* SPR
* SELGROS 
* KCFirma
* Papirus
* Fresh-Logistic
* GLS
* MEC


## Format XML
```XML
<Document-Invoice>
<Invoice-Header><InvoiceNumber>FA    0/S/02</InvoiceNumber>
<InvoiceDate>2002- 3-11</InvoiceDate>
<SalesDate>2002- 3-11</SalesDate>
<InvoiceCurrency>PLN</InvoiceCurrency>
<InvoicePaymentDueDate>2002- 3-11</InvoicePaymentDueDate>
</Invoice-Header>
<Invoice-Parties><Buyer><ILN>111111</ILN>
<TaxId>1234</TaxId>
</Buyer>
<Seller><ILN>12345</ILN>
<TaxId>1255</TaxId>
</Seller>
<Payee><ILN>111122</ILN>
<AccountNumber>konto 2342</AccountNumber>
</Payee>
</Invoice-Parties>
<Line><LineItem><LineNumber>1<EAN>4444</EAN>
<ItemDescription>sAntywirus</ItemDescription>
<InvoiceQuantity>1.00</InvoiceQuantity>
<InvoiceUnitNetPrice>189.95</InvoiceUnitNetPrice>
<TaxRate>22</TaxRate>
<TaxCategoryCode>S</TaxCategoryCode>
<TaxAmount>41.79</TaxAmount>
<NewAmount>189.95</NewAmount>
</LineNumber>
</LineItem>
<Line-Delivery><DeliveryLocationNumber>33333</DeliveryLocationNumber>
<DeliveryDate>2002-03-11</DeliveryDate>
<DespatchNumber>   0</DespatchNumber>
</Line-Delivery>
</Line>
<Invoice-Summary><TotalLines>   1</TotalLines>
<TotalNetAmount>189.95</TotalNetAmount>
<totaltaxAmount>41.79</totaltaxAmount>
<TotalGrosAmount>231.74</TotalGrosAmount>
<Tax-Summary><Tax-Summary-Line><TaxRate>7</TaxRate>
<TaxCategoryCode>S</TaxCategoryCode>
<TaxAmount>0.00</TaxAmount>
<TaxableAmount>0.00</TaxableAmount>
</Tax-Summary-Line>
<Tax-Summary-Line><TaxRate>22</TaxRate>
<TaxCategoryCode>S</TaxCategoryCode>
<TaxAmount>292.53</TaxAmount>
<TaxableAmount>1329.65</TaxableAmount>
</Tax-Summary-Line>
</Tax-Summary>
</Invoice-Summary>
</Document-Invoice>
```
## Format Selgros
```CSV
Data;Rachunek;EAN;ArtSELGROS;Nazwa;ZawOpakow;CenaJdNetto;CenaOpNetto;Warto¶æNetto;StVAT;KG;Ilo¶æ;PKWiU
13.06.2016;246665007991;5900242000866;39820618;SK.PRZYSMAK ¦WIÊTOKRZYSKI 400G;1;2,763;2,76;8,28;08,00;N;3;10.89.19.0
13.06.2016;246665007991;5900597003079;60014461;BAR*MIÓD AKACJOWY 370G;1;7,875;7,87;47,25;05,00;N;6;01.49.21.0
```
## Format SPR
```
@TYPP 1
@NUMER 219
@TYP 34
@AKW 0
@NUMERDOK FA 219/14
@ODBODDZIAL 0
@NADODDZIAL 0
@CELMAGAZYN 3
@KINDEX 4702
@K1 Gabe Iwona Rin
@K2
@K7
@K3 ul. M.C Sklodowskiej 12
@K4 39-100 Miedzyrzecz
@K5
@KSKROT
@KREGION 0
@KZNAK 0
@KLIMIT 0,00
@KNIP 817-180-88-13
@KFK
@ODBNIP 817-180-88-13
@SPRZNIP 648-10-07-070
@DATAFA 03/02/2014
@DATAS 03/02/2014
@DATAPL 03/02/2014
@OPIS got˘wka
@RAZEMN 172.50
@RAZEMV 39.68
98036102 1.0000 97.5000 0.0000 23 519
@DOST 0 0
@CENAE 65.0000
1121302 1.0000 75.0000 0.0000 23 1119
@DOST 0 0
@CENAE 50.0000 0 0
@CENAE 65.0000
@KONIEC
```