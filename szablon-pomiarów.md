[[Home]] <<

---

## Plik `produkcja.xml`
## Pole danych
```xml
    <field1 max="1000" min="0000" name="Ws" step="1000" type="numeric" start="1000" optmax="1000" optmin="1000">
      <prompt jm="mm" len="30" name="Widoczność spoiwa OK/NOK "/>
    </field1>
``` 
## Pole instruktażowe
```xml
  <field6 name="Uwagi" height="3" type="flex">
      <prompt len="30" name="uwagi pl"/>
	  <text width="20" height="3" style="staticbold" 
	  name="\|NR ZGRZEWARKI           \|\B6/0301     \|\B6/0302    \|\B6/0307
	     \n \|Czas zgrzewania         \|11±2 [T]   \|11±2 [T]  \|13±2 [T]
		 \n \|Prąd zgrzewania         \|66±2 [%]   \|66±2 [%]  \|11,3±0,3 [kA]
		 \n \|Ciśnienie               \| 5±1 [bar] \|5±1 [bar] \|3±1 [bar] 
      "/>
    </field6>
```

***

 kody pól
*  **\|** nowa rubryka
*  **\n** nowy wiersz
*  **\B** bold
*  **\I** italic
   