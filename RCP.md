# RCP
## RCP skrypty
* stop: `/mnt/storage/madar/rcpstop`
* start: `/mnt/storage/madar/rcpstart`
* Update: `/mnt/storage/madar/update`

## Slave

Urządzenie działające jak slave: **Konfiguracja - RCP Host** wpisać adres drugiego urządzenia np. `http://127.0.0.1/`

## Master
Urządzenie działające jako master musi mieć puste pole RCP host

## Integracja z madarmobile

`madarmobile.exe -rcp` działa jako master


zapytania:

> http://127.0.0.1/rcp.htm?device=NNN;card=12345;lp=1

* **device** - identyfikator urządzenia
* **card** - numer karty
* **lp** - nr zapytania

w odpowiedzi program przesyła status osoby identyfikującej daną kartą

* OK_1 - dla wejścia
* OK_2 - dla wyjścia
* err  - niezidentyfikowana karta

