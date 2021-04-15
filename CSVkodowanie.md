# CSV - kodowanie polskich znaków 

[[CSV|format import CSV]]


Dla formatu CSV kodowanie jest niezdefiniowane,
należy wymusić pożądaną konwencję poprzez dopisanie w pierwszym wierszu na końcu spisu kolumn jedną z poniższych komend komend (w przykładzie powyżej dopisano format Ansi 1250)

**1250**
**852**
**CP852**
**UTF8**

* standardowo strona 852
* w piewszej linii  pole `1250` lub `UTF8` to następuje zmiana strony kodowej
* jeżeli nazwa pola z polskimi znakami to następuje detekcja (`MIEJSCOWOŚĆ`)
* pliki z BOM automatycznie ustawiane jest `UTF8`

## przykład:

`nr	tresc	nazwa	ulica	typ	opis   1250`

