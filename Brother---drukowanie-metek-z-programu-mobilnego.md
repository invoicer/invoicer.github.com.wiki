System Madar7 w wersji obsługiwanej przez przeglądarkę internetową daje możliwość druku na drukarce etykiet. Aby to było możliwe należy wykonać poniższe kroki.

### Instalacje
* Zainstalować sterowniki drukarki na komputerze, do którego podłączona jest drukarka etykiet
* Zainstalować program [mfisk.exe](mfisk)

### Konfiguracje
1. W systemie Madar7 należy w opcji **administracja - konfiguracja - inne** należy wybrać
drukarka kodów: **wscript**, 
typ: **brother**
2. Lokalnie w folderze z programem mfisk.exe musi się znajdować szablon metki w formacie `*brother.lbx` - przykład szablonu do pobrania
3. Na serwerze, gdzie uruchomiony jest program madarmobile.exe musi się znajdować szablon metki w formacie `brother.txm`

###Przykładowe szablony
* [brother.txm](https://github.com/invoicer/invoicer.github.com/blob/master/templates/brother.txm)
* [brother.lbx](https://github.com/invoicer/invoicer.github.com/blob/master/templates/brother.lbx)

Struktura dokumentu brother.txm

`
nazwatowaru=^FT^^^^^^^^^^^^^^^^^^^^^^^^ _Nazwa towaru_
nazwatowaru2=^FD^^^^^^^^^^^^^^^^^^^^^^^^^^^^ _Druga linia towaru_
przyjetodata=^D1^^^^^^^^ _Data przyjęcia dokumentem PZ_
nrpz=^N1^^^^^^^^^^^^^ _Numer dokumentu PZ_
zamowienienr=^MZ^^^^^^^^^^^^^^ _Numer zamówienia_
przyjalnazwisko=^UW^^^^^^^^^^^^^^ _Osoba przyjmująca_
grupatowarowa=^G1^^^^^^^^^^^^^^^^^^^^^ _Grupa towarowa_
objBarcode=^Je^^^^^^^^^^^^^ _Pole odpowiedzialne za kod kreskowy_
@
`


