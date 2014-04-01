## Instalacja MadarMobile
* [Instalacja programu na Linuksie](instalacja-linux)
* [Instalacja programu na Windows](instalacja-windows)
* [[RCP]]
* [[UBUNTU]]
* [[mobile_uruchamianie]]
* [[madar_mobile_start]]
* [[madar_mobile_stop]]
* [[watchdog]]
* [integracja z serwerem HTTP (Apache)](fastcgi)
* [podłączenie drukarki fiskalnej](drukarka-fiskalna)
* [transmisje z kasy fiskalnej](kasa-fiskalna)
* [CPAU - bezpieczna instalacja](cpau)

## Importy i eksporty
Opis zasady importów i eksportów:
[[http://invoicer.blogspot.com/2013/09/madar-importy-i-eksporty-danych.html]]

### Import danych [[import danych]]
#### Importy jednorazowe
Importy jednorazowe to takie, które wykonuje się jeden raz - najczęściej przy rozpoczynaniu pracy z programami Madar (np. import katalogu kontrahentów z innego systemu).
* [import planu kont](importPlankont)
* [import katalogu towarów](katalog-towarów)
* [import bazy pracowników] (ImportPracow)
* [import bazy kontrahentów](import kontrahentów)

#### Importy cykliczne
Importy cykliczne to takie, które wykonywane są w określonych odstępach czasu - najczęściej wykonywane przy współpracy dwóch różnych systemów.
* [import dokumentów PK](importpk)
* [import raportów kasowych](importkasa)
* [import faktur](import faktur)  (rejestry VAT)
* [[import faktur towarowych]] (w magazynie, z pozycjami towarowymi)
* [import stanów magazynowych do remanentu](import stanow)
* [import zamówień](import zamówień)
* [import środków trwałych](importsrtrw)

### Eksport danych [[export danych]]
#### Eksporty jednorazowe
Eksporty jednorazowe to takie, które wykonuje się jeden raz (np. eksport danych celem archiwizacji).
#### Eksporty cykliczne
Eksporty cykliczne to takie, które wykonywane są w określonych odstępach czasu - najczęściej wykonywane przy współpracy dwóch różnych systemów.

## Inne
* [[webAPI]]
* [[sklep-internetowy]]

Projekt ze skryptami:
[[https://github.com/invoicer/watchdog]]

### Mfisk
* [[mfisk]] -  współpraca programu "w chmurze" z urządzeniami podłączonymi lokalnie do komputerów