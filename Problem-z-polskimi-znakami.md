Na niektórych komputerach z systemem Windows pojawia się problem z poprawnym wyświetlaniem znaków diakrytycznych (polskich znaków).
Problem leży po stronie systemu Windows. 

W systemie Windows muszą być zainstalowane czcionki:

Arial, Courier New, Microsoft Sans Serif (z polskimi znakami diaktrycznymi).

Jeżeli to nie pomoże to wówczas należy dokonać zmian w rejestrze Windowsa na poniższe:

`[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Fonts]`

`'Courier 10,12,15'='COUREE.FON'`

`'Courier 10,12,15 (120)'='COURFE.FON'`

`'MS Serif 8,10,12,14,18,24'='SERIFEE.FON'`

`'MS Serif 8,10,12,14,18,24 (120)'='SERIFFE.FON'`

`'MS Sans Serif 8,10,12,14,18,24'='SSERIFEE.FON'`

`'MS Sans Serif 8,10,12,14,18,24 (120)'='SSERIFFE.FON'`

`'Small Fonts'='SMALLEE.FON'`

`'Small Fonts (120)'='SMALLFE.FON'`