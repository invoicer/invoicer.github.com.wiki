[[Home]] / **przeczytaj na blogu:** → [[http://poznajmadar.blogspot.com/search/label/JPK]]

***
## Generowanie JPK
Przygotowanie - przykładowe pliki JPK generowane przez program Madar 7:
* [JPK_VAT.xml](JPK_VAT)
* [JPK_MAG.xml](JPK_MAG)
* [JPK_WB.xml](JPK_WB)
* [JPK_PKPIR.xml](JPK_PKPIR)
* [JPK_KR.xml](JPK_KR)


## Walidacja JPK
### Błędy (opcja VALIDATE)
* Treść komunikatu line:xx pos:xx filepos:xxxxx [JPK Exception](http://poznajmadar.blogspot.com/2016/08/jpk-walidacja-komunikaty-zgaszane.html)

## Wysyłka JPK
Wysyłka - komunikaty zapisywane w tymczasowych plikach .log
* [logInitUploadBody.log](logInitUploadBody) - wysyłka inicjalizująca
* [[loginitUpload]] - odpowiedź (zawiera adresy do Azure)
* [[log6b]] - odpowiedź z Azure (treść błędów)
* [[log6H]] - nagłówek odpowiedzi
* [[logFinishUploadBody]] - wysyłka kończąca
* [[logFinishUpload]] - odpowiedź z ministerstwa (treść błędów)

Zapisy w plikach log:
* [[deklar.log]] 

Zapisy w plikach - historia wysyłki w podkatalogu '/pisma/deklaracje/'
* [[JPKxxx_0000_0000.xml]] - plik xml
* [[JPKxxx_0000_0000init.xml]] - treść komunikatu
* [[JPKxxx_0000_0000xml.zip]] - spakowany plik zawierający treść komunikatu
* [[JPKxxx_0000_0000cipher.xml]] - zaszyfrowany plik z komunikatem (wysyłany do Azure)
* [[JPKxxx_0000_0000sign.xml]] - wysłany komunikat
* [[JPKxxx_0000_0000upload.xml]] - odpowiedź z Ministerstwa Finansów
* [[JPKxxx_0000_0000status.0000000]] - status pliku
 
### Import plików
* format [[CSV|format import CSV]]

### Błędy (opcja: wysyłka elektroniczna)
* error:80090008 [ustawienia dla Windows XP](http://poznajmadar.blogspot.com/2016/08/jpk-bedy-zgaszane-przy-podpisywaniu.html)
* 599 no internal connection [ustawienia proxy, ssl](http://poznajmadar.blogspot.com/2016/08/jpk-bedy-zgaszane-przy-podpisywaniu.html)
* określono niewłaściwy algorytm: w danych systemu dopisać: `JPKRSASHA1=1`
