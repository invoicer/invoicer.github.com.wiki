#Integracja madarmobile.exe ze sklepem internetowym Prestashop
Aby możliwa była integrancja systemu Madar ze sklepem Prestashop należy w opcji **Administracja - Konfiguracja - ścieżki** uzupełnić pola:
`PrestaShop URL` - adres pod którym zainstalowany jest prestashop

`Prestashop key `- klucz, który został wygenerowany w prestashop w opcji **Parametry zaawansowane - Usługi internetowe**

Aby produkty z prestashop były prawidłowo rozpoznawane przez system Madar muszą mieć identyczne indeksy (w prestashop zależnie od wersji pole to może nosić nazwę: indeks, Reference code, Kod referencyjny natomiast w Madarze pole indekx w na karcie towaru)