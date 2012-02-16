# instalacja Madar na zabezpieczonym folderze

Opis instalacji  [madar](www.madar.com.pl/Open/cpau.htm)

Strona domowa projektu [CPAU](http://www.joeware.net/freetools/tools/cpau/)

## Ustawienie SAMBY

Do prawidłowego działania programu CPAU potrzebna jest wiedza o nazwie naszego serwera w sieci oraz który udział będzie udostępniany. I tak, jeżeli chodzi o LINUX i SAMBE. Nazwę serwera widzianą w sieci należy szukać pod takim wpisem:
```txt
[global]
netbios name = nazwa_serwera_widoczna_w_sieci #netbios name = testserv
nazwa udziału z kolei to [nazwa_udziału], np.:

[dysk]
comment = dysk jest nazwą udziału
path = /opt/zdjecia #path = /ścieżka/do/udziału, oznacza nie więcej nie mniej niż: wszystko to co znajduje siÄĆ na serwerze w katalogu /opt/zdjecia będzie widoczne na innych komputerach po pod mapowaniu dysku (np.: 
\\testserv\dysk).
```
dodawanie użytkownika do samby
Użytkownik ten musi wcześniej już istnieć na serwerze, aby móc go dodać do samby. Jeżeli użytkownik jest już stworzony, to następnym krokiem jest wejście do katalogu /etc/samba
`biuro:# cd /etc/samba`
Sprawdzić dostępne komendy jakie oferuje samba
`biuro:# smbpasswd -h`
Wybierać komendę mówiącą o dodaniu użytkownika (-a add user). Na koncie root-a.
`biuro:# smbpasswd -a`


