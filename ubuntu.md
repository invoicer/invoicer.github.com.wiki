#instalacja na Ubuntu

##Wersja x64
Jeżeli przy uruchamianiu programy pojawi się komunikat
 `nie ma takiego pliku`

to należy doinstalować biblioteki `ia32-lib`

```bash
sudo apt-get install ia32-lib
```

##Firewall
należy otworzyć port dla każdego uruchomionego programu
w systemie można to zrobić via:

* iptables
* [uwf](https://wiki.ubuntu.com/UncomplicatedFirewall?action=show&redirect=UbuntuFirewall)
