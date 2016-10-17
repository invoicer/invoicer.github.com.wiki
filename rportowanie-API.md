## raportowanie

[tutorial](http://madar.com.pl/programy/programy.htm?http&&&madar.com.pl/mobile/madmobsklep.htm)
* Przygotować raport - export magazyn stan
* Przygotować użytkownika  ze zdalnym dostępem

komenda pobierania via HTTP [[Webapi]]

`http://127.0.0.1:8001/export.htm?name=SKLEP;pass=IpyH3Cb+BgKWh22YDSU4Uw==;kod=STAN; `


W //raportowanie/operacje/generuj URL do raportu// dostępna jest podpowiedź nt. adresu do wskazanego raportu dla aktualnie zalogowanego użytkownika


parametry:

* **name** - nazwa użytkownika
* **pass** - pole autopassword w użytkowniku
* **kod** - nazwa raportu w podsystemie _raportowanie_

w odpowiedzi otrzymujemy plik  wskazanego raportu
w zależności od ustawień 

