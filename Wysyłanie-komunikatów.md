Dzięki curl'owi możemy w łatwy sposób wysyłać komunikaty w programie Madar mobiele. W tym celu musimy uruchomić program madarmobile.exe i uruchomić wersję mobilną
#konfiguracja proramie
Na samym początku tworzymy nowego użytkownika. Wchodzimy w administracja -> użytkownicy(obok konfiguracji i VNC)
Następnie dopisujemy dopisujemy nowego użytkownika. Wystarczy, że uzupełnimy login i pełną nazwę. Możemy nazwać go jedną literką np. "A". Prócz tego zaznaczamy w uprawnieniach `remote request`.
Zatwierdzamy i wchodzimy ponownie w naszego użytkownika. Musimy skopować `autopassword` z zakładki `firmy`.

#konifguracji curl'a.
*1.Instalujemy `curl'a`. W tym celu wchodzimy na http://curl.haxx.se/ i pobieramy.
*2. Uruchamiamy konsole i przechodzimy do naszego pliku.
3*. Następnie wpisujemy w konsolę podany tekst lub umieszczamy go w pliku `.bat` i uruchamiamy.

Przed użyciem linku trzeba go zmodyfikować. Wprowadzamy następujące zmiany. Wartością parameru `name` jest login użytkownika, którego wcześniej stworzyliśmy. Wartością parametru `pass` jest skopiowany wcześniej `autopassword`. Wartością `text` jest tekst komunikatu.
```
curl -k http://127.0.0.1:8001/message.htm?name=login;pass=autopassword;text=komunikat
```
Jeżeli jesteśmy podpięci do sieci, możemy z innego komutera wysłać komunikat znając użytkownika i ip komutera, na którym jest uruchomiony madarmobile, możemy wysłać komunikat z inego komutera.
W tym celu zamieniamy id. 
``` 
curl -k http://173.194.44.56:8001/message.htm?name=login;pass=autopassword;text=komunikat
```s