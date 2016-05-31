⇐ [Home](Home) ⇐ [mfisk](mfisk)

***

### Obsługa drukarek
1. DataMax
2. Eltron 
3. Zebra
4. Toshiba [szablon](https://github.com/invoicer/invoicer.github.com/blob/master/templates/zebra.txm)
5. [Brother] (Brother---drukowanie-metek-z-programu-mobilnego) 
6. Godex [szablon](https://github.com/invoicer/invoicer.github.com/blob/master/templates/godex.txm)
9. Drukarka [standardowa](MetkaWindowsRaw) [szablon](https://github.com/invoicer/invoicer.github.com/blob/master/templates/metka.txm)


### Należy wgrać program:

[mfisk.exe](mfisk)

oraz ustawić konfigurację (uruchamiając program bez parametrów można wejść do opcji SETUP)

### Zdalne uruchomienie drukarki metek
```
mfisk HTTP adresIP  [drukarka] [port drukarki]
```
Przykład:
```
mfisk.exe HTTP https://madar7.pl:8001 BROTHER
```



