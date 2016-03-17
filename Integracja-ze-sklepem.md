[[Home]] << 

Powiązane >> [Struktura komunikatów webAPI] (webapi)

***

1. Wczytywanie do zamówień 
**zamówienia od odbiorcy - transmisje - czytaj dysk**

* Wczytywane są pozycje z sekcji `<Order-Lines>` `<Line>` `<Line-Item>`
* Identyfikacja towarów z pozycjami w katalogu wg pola `<Index>`
* Wczytywanie kosztów transportu `<DeliveryCost>17.07</DeliveryCost>` - towar identyfikowany poprzez pole index; wpisany w opcji **konfiguracja [shop]** pole: _kod dla transportu_
* rodzaj dokumentu sprzedaży - `<NeedInvoice>`   

1.  _faktura VAT_ : `<NeedInvoice>true</NeedInvoice>`  
1.  _paragon fiskalny_ : `<NeedInvoice>false</NeedInvoice>`
1.  _faktura + paragon_ : `<NeedInvoice>both</NeedInvoice>`

* metoda i termin płatności `<Payment>` `<PaymentDate>`  

***

[Przykładowa struktura pliku xml](sklep-plik-xml)
