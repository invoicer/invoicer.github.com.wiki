Niniejsza instrukcja jest opisem API do pobierania rachunku wyników z książki przychodów i rozchodów.

W programie Madar7 w chmurze należy utworzyć użytkownika - widmo nadając mu **login** i **hasło** oraz uprawnienie **remote request** na zakładce **uprawnienia**.
 
Treść komunikatu API:

`http://127.0.0.1:8001/report.htm?name=remote;pass=6eaiLmzne6LMWNPY7YL66Q==;base=KATALOG;report=kprprofit;date=04022025;`

gdzie:

**`http://127.0.0.1:8001`** - adres pod, którym pracuje program Madar7

**`name=`** - login użytkownika - widmo

**`pass=`** - zaszyfrowane hasło użytkownika, które należy skopiować z programu Madar7 w chmurze w opcji **Administracja - operatorzy - profil** z pola **tokken-password**

**`base=`** - nazwa katalogu z podfirmą w Madar7 w chmurze

**`date=`** - data końcowa okresu za który generowany jest rachunek wyników, datą początkową jest zawsze pierwszy dzień miesiąca, w którym generowany jest raport np. rachunek wyników generowany w lutym 2025 będzie miał datę początkową okresu automatycznie 01.02.2025 natomiast jeśli ma być wykonany za okres do ostatniego dnia lutego w parametrze _date_ należy podać _28022025_