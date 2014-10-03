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
nazwatowaru=^FT^^^^^^^^^^^^^^^^^^^^^^^^
nazwatowaru2=^FD^^^^^^^^^^^^^^^^^^^^^^^^^^^^
przyjetodata=^D1^^^^^^^^
nrpz=^N1^^^^^^^^^^^^^
zamowienienr=^MZ^^^^^^^^^^^^^^
przyjalnazwisko=^UW^^^^^^^^^^^^^^
grupatowarowa=^G1^^^^^^^^^^^^^^^^^^^^^
objBarcode=^Je^^^^^^^^^^^^^
@
`


