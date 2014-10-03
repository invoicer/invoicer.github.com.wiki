System Madar7 w wersji obsługiwanej przez przeglądarkę internetową daje możliwość druku na drukarce etykiet. Aby to było możliwe należy wykonać poniższe kroki.

### Instalacje
* Zainstalować sterowniki drukarki na komputerze, do którego podłączona jest drukarka etykiet
* Zainstalować program [mfisk.exe](mfisk)

### Konfiguracje
* W systemie Madar7 należy w opcji **administracja - konfiguracja - inne** należy wybrać
+ drukarka kodów: **wscript**, 
+ typ: **brother**
* Lokalnie w folderze z programem mfisk.exe musi się znajdować szablon metki w formacie `*brother.lbx` - przykład szablonu do pobrania
* Na serwerze, gdzie uruchomiony jest program madarmobile.exe musi się znajdować szablon metki w formacie `brother.txm`