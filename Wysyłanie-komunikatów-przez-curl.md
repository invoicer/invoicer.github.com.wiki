Dzięki curl'owi możemy w łatwy sposób wysyłać komunikaty w programie Madar mobiele. W tym celu musimy uruchomić program madarmobile.exe i uruchomić wersję mobilną
#Konfiguracja programu
*1. Wchodzimy w administracja -> użytkownicy(obok konfiguracji i VNC)
*2. Tworzymy nowego użytkownika. Uzupełnimy pola login i pełną nazwę. Wystarczy wypełnić jedną literką np. "A". 
*3. Zaznaczamy w uprawnieniach `remote request`.

#Konifguracji curl'a.
*1. Instalujemy `curl'a`. W tym celu wchodzimy na http://curl.haxx.se/ i pobieramy.
*2. Uruchamiamy konsole i przechodzimy do naszego pliku.
*3. Następnie wpisujemy w konsolę podany link lub umieszczamy go w pliku `.bat` i uruchamiamy.

Przed użyciem linku modyfikujemy go. Wprowadzamy następujące zmiany: Wartością parameru `name` jest login użytkownika, którego wcześniej stworzyliśmy. Wartością parametru `pass` jest `autopassword`. Szukamy go w nowym użytkowniku w zakładce `firma`.  `Text` uzupełniamy tekstem który chcemy wysłać.
```
curl -k http://127.0.0.1:8001/message.htm?name=login;pass=autopassword;text=komunikat
```
Aby odczytać komunikat wysłany z innego komputera, musimy być podpięci do sieci. Gdy chcemy to zrobić, modyfikujemy w linku id(z lokalnego zmieniamy na ip komputera, na którym jest uruchomiony madar mobile.

``` 
curl -k http://173.194.44.56:8001/message.htm?name=login;pass=autopassword;text=komunikat
```
