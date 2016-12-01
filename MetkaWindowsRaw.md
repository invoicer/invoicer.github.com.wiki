Drukowanie na standardowej drukarce z  [metce](Drukarka-metek):
*  wymaga istnienia szablonu o nazwie `metka.txm`

### Konfiguracja 
* drukarka kodów  `View`
* typ  `Win`


drukuje wg standardowego układu, na domyślnej drukarce  z możliwością eksportu do PDF
* [metka.txm](https://github.com/invoicer/invoicer.github.com/blob/master/templates/metka.txm)
## struktura szablonu
1. pierwsza linia może zawierać określenie rozmiaru formularz (standardowo A4)
`[ESC]@__@ HEIGHT=720;WIDTH=1000;`
1. kodowanie parametrów metki
```
            'H': dlKodWysokosc :; //ODSTEPH
            'O': dlLiniaWysokosc :;//odstep??120
            'W': dlWierszy :;//odstepSS div wariant
            'K': dlKolumn :;//wariant
            'C': dlKodSzerokosc :;//odstepV
            'G': dlMarginesG :; //odstepG
            'L': dlMarginesL :; //odstepL
```
  przykład:^_W140 ^_H4 ^_T360 ^_L30 ^_G10
1.Format kodu paskowego
* `##EAN13:^Jq^:60:2`
* `##CODE39:^Fy^:40:2`




