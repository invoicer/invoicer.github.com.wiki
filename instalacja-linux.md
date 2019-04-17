* [UBUNTU - wersja 64x, otwieranie portów](UBUNTU)

# SSL
Wymagany przy pracy w trybie https oraz transmisji deklaracji (oraz innych transmisji szyfrowanych SSL)

Należy zainstalować biblioteki `ssl`: 

    apt-get install openssl

a następnie utworzyć linki symboliczne `libssl.so` oraz `libcrypto.so` w katalogu `/usr/lib` odwołujący się do bieżącej wersji tych bibliotek

# ZIP
do  działania archiwizacji potrzebny jest pakiet `zip`

    apt-get install zip

# Skrypty
* [[mobile_uruchamianie]]
* [madar_mobile_start](https://github.com/invoicer/watchdog)
* [madar_mobile_stop](https://github.com/invoicer/watchdog)
* [[watchdog]]
