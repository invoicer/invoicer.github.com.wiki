[Home](Home) <<
***

#Integracja `madarmobile` ze sklepem internetowym Prestashop

##Konfiguracja transmisji
Aby możliwa była integrancja systemu Madar ze sklepem Prestashop należy w opcji **Administracja - Konfiguracja - shop** uzupełnić pola:

`PrestaShop URL` - adres pod którym zainstalowany jest prestashop

`Prestashop key `- klucz, który został wygenerowany w prestashop w opcji **Parametry zaawansowane - Usługi internetowe**

##Ustawienia Prestashop
W sklepie konieczne ustawienie włączenia [v] API

##Identyfikacja towarów
Aby produkty z prestashop były prawidłowo rozpoznawane przez system Madar muszą mieć identyczne indeksy:
* w prestashop zależnie od wersji pole to może nosić nazwę: indeks, Reference code, Kod produktu,
* w Madarze pole **index** na karcie towaru.

##Funkcje w programie Madar
Zamówienia z Prestashop:
* wczytanie ręczne: **magazyn - Allegro - Prestashop**
* pobranie automatyczne: 
