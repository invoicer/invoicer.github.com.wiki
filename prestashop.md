#Integracja madarmobile.exe ze sklepem internetowym Prestashop

##Konfiguracja transmisji
Aby możliwa była integrancja systemu Madar ze sklepem Prestashop należy w opcji **Administracja - Konfiguracja - shop** uzupełnić pola:

`PrestaShop URL` - adres pod którym zainstalowany jest prestashop

`Prestashop key `- klucz, który został wygenerowany w prestashop w opcji **Parametry zaawansowane - Usługi internetowe**

##Identyfikacja towarów
Aby produkty z prestashop były prawidłowo rozpoznawane przez system Madar muszą mieć identyczne indeksy (w prestashop zależnie od wersji pole to może nosić nazwę: indeks, Reference code, Kod produktu natomiast w Madarze pole index w na karcie towaru)