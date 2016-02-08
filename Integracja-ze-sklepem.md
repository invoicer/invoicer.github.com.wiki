1. Wczytywanie do zamówień 
**zamówienia od odbiorcy - transmisje - czytaj dysk**

* Wczytywane są pozycje z sekcji `<Order-Lines>` `<Line>` `<Line-Item>`
* Identyfikacja towarów z pozycjami w katalogu wg pola `<Index>`
* Wczytywanie kosztów transportu `<DeliveryCost>17.07</DeliveryCost>` - towar identyfikowany poprzez pole index; wpisany w opcji **konfiguracja [shop]** pole: _kod dla transportu_
* oznaczenie dla kontrahenta **faktura VAT** dla `<NeedInvoice>true</NeedInvoice>`

[Przykładowa struktura pliku xml](sklep-plik-xml)
