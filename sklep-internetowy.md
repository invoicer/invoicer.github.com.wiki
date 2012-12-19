# Sklep internetowy
## Tworzenie sklepu internetowego
1. Założenie konta na [madar.mobi](https://madar.mobi)
2. Dopisanie do bazy danych towarów, które będą dostępne w sklepie (zaznaczyć sklep internetowy w zakładce opis)
3. W opcji konfiguracja zakładka sklep internetowy można wprowadzić: nazwę sklepu, regulamin, informacje odnośnie bezpieczeństwa oraz logo sklepu internetowego
4. W konfiguracji znajduje się też adres do naszego sklepu - w polu link. 

Link do sklepu można skopiować do iframe i umieścić na własnej stronie internetowej

`<iframe src="https://madar.mobi/shop.htm?base=f6" width="600px" height="600px"> </iframe>`


Możliwa jest modyfikacja wyglądu sklepu poprzez zmianę pliku [shop.css](https://github.com/invoicer/invoicer.github.com/blob/master/shop.css)


### Kody do wyświetlania danych zapisanych w bazie towarów
* ^T1 pierwsza linia nazwy towaru 
* ^T2 druga linia nazwy towaru 
* ^NO opis towaru
* ^NV stawka podatku VAT
* ^NL link
* ^NA atest
* ^NP producent towaru
* ^Np promocja
* ^No objętość
* ^Nn masa netto towaru
* ^Nb masa brutto towaru
* ^C0 cena towaru
* ^B0 cena sprzedaży brutto
* ^M1 stan magazynu 1
* ^z1 ilość zamówień towaru