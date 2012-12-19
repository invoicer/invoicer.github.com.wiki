# Sklep internetowy
## Tworzenie sklepu internetowego
1. Założenie konta na [madar.mobi](https://madar.mobi)
2. Dopisanie do bazy danych towarów, które będą dostępne w sklepie (zaznaczyć sklep internetowy w zakładce opis)
3. W opcji konfiguracja zakładka sklep internetowy można wprowadzić: nazwę sklepu, regulamin, informacje odnośnie bezpieczeństwa oraz logo sklepu internetowego
4. W konfiguracji znajduje się też adres do naszego sklepu - w polu link. 

Link do sklepu można skopiować do iframe i umieścić na własnej stronie internetowej

`<iframe src="https://madar.mobi/shop.htm?base=f6" width="600px" height="600px"> </iframe>`

### shop.css
Możliwa jest modyfikacja wyglądu sklepu poprzez zmianę pliku shop.css. Plik shop.css można podzielić na kilka sekcji:
* Wygląd nagłówka sklepu
```
/*topbar=
   <div class=mshmenu>
</div>
   <div class="mshbaner" >
   <table><tr>


    <td >

	   <div class=mshszukaj> Szukaj produktu: <input  ^KS name="szukaj"/></div>
    </td>

    <td >
       ^UA

    </td>
    <td ^oK >
    <img src="mshkoszyk.png" class=mshico>Koszyk
    </td><td ^oK><h2> Do zapłaty: <b>^R1 zł</b></h2></td>
    <td> Ilo¶ć: <i>^R2 szt</i>  </td>
   
   </tr></table></div>


*/
```

* Wygląd prawego panelu 
```
/*rightbar=

*/
```
* Wygląd lewego panelu 
```
/*leftbar=
   <div class=mshgroup>
    <div class="mshlogo"><img ^LA ></div>
   </div><div class=mshgroup><h1>Wybierz</h1><ul>
     <li ^oN data-tag="GN" title="Nowosci" ><p>Nowo¶ci</p></li>
     <li ^oP data-tag="GP" title="Promocje" ><p>Promocje</p></li>
     <li ^oA data-tag="GA" title="All" ><p>Wszystko
     </p></li></ul></div><div class=mshgroup><h1>Wybierz grupę</h1>^GA</div><div class=mshgroup><h1>
    Dane adresowe</h1><p>
    ^A1  </p><p> ^A2 </p><p> ^A3 </p><p> ^A4 </p><p>^AN</p>
     <h1>Kontakt  </h1>
     <p>tel: ^AT </p>
     <p>fax: ^AG </p>
     <p>mail: ^AH</p></div><div class=mshgroup>
       <div ^oI> <img src="mshdopanelu.png"></div>


   </div>

*/
```

* Okienko towaru
```
/*td=
<section class=mshsection>

        <h1> ^T1 </h1>
        <h2> ^T2 &nbsp;</h2>
        <div ><img src="^I0" class=mshsectionimg></div>

        <div><img ^Ev src="mshinfo.png " style="cursor: pointer;"/></div>

        <div>Cena:
        <span style="font-size:18px; font-weight:bold;">
          ^B0 zł </span>
         <p style="color:grey;">
          (^C0 zł bez vat) </p>
         </div>


        <div class="fieldliczba fieldzip"><input  ^KO value="^K1" name="ilosc"/> ^KZ </div>


</section>
		*/
```
* Wygląd okienka z opisem towaru
```
/*viewframe=
<div class="viewframe">
	<img src="^I0" class="mshimgopis">
	<div class="mshopis3">^NO </div>

<div class="mshopisprod">
    <h1>Podstawowe informacje</h1>
		<div>Zobacz opis programu: <span ><a href="^NL" target="_blank">^NL</a></span></div>
		<div>Producent: <span class="mshopisbold">Madar Sp. z o.o.</span></div>
		<div>Cena: <span class="mshopisbold"> ^B0 zł  (^C0 zł bez vat)</span></div>
		<div><span class="mshopisbold"> ^T2</span> </div>
		<div>Stawka VAT:  <span class="mshopisbold">^NV</span></div>
</div>

		<div class="mshimgopis2"><img ^Ed src="mshpowrot.png"/></div>

</div>
*/
```
* Wygląd stopki
```
/*bottombar=
   <div class=mshmenu>
<table>
	<tr>
		<td class="mshtablemenu"><a href="http://madar.com.pl" target="_blank" title="strona firmy">http://madar.com.pl</a></td>
		<td class="mshtablemenu"><div ^oW title="rules">Regulamin sklepu </div> </td>
		<td class="mshtablemenu"><div ^oW title="delivery">Warunki płatno¶ci i dostawy </div></td>
		<td class="mshtablemenu"><div ^oW title="security">Bezpieczeństwo </div></td>
	</tr>
</table>
</div>
*/
```
}

mdshop2={
/*td=
    <div ^K2 ></div><div><center><img src="^I0"></div>
    <div class="mshname" ><center>
     ^T1<br>
    </div>
    <div style="color:grey; font-size:9px;">

    </div>

     <div><center>Cena:</div>
        <div style="font-family:tahoma,verdana,helvetica,sans-serif; font-size:18px; color:green; font-weight:bold;">
        <center>^B0 zł <div>
        <div style="font-family:tahoma,verdana,helvetica,sans-serif; font-size:8px; color:grey; font-weight:bold;">
        <center>(^C0 zł bez vat)<div><br>

       <input class="mshquantity"  type="text" value="1" name="ilosc"/></div>
    </div>
   <br><br>
   <div>

    <div><img src="mshdokoszyka.png"/></div>
*/
}


mdshop3={
/*td=
<div> ^T1</div><div><img src="^I0"></div><div> ^M1</div>
*/
}
mdkwota={

}

.leftbar  {vertical-align:top; padding:0; margin:0; width:235px;}
.viewframe {height:auto; text-align:center;}
.middlebar { vertical-align:top;  width:auto;}
.rightbar{display:none;}

.mshtablemenu{padding: 10px 0 0 20px; color:white; text-decoration: none; font-weight: bold; font: 12px/16px tahoma,verdana,helvetica,sans-serif; 

margin-left:6px; cursor: pointer;}

.mshopisprod {text-align:left; margin-top:12px; margin-left:20px; width:450px; font-family:tahoma,verdana,helvetica,sans-serif; font-size:12px;}
.mshopisprod h1 {background: url("mshtb2.png") no-repeat; font-weight: bold; font: 12px/18px tahoma,verdana,helvetica,sans-serif; text-align:left; 

padding: 0px 0 0 42px;}
.mshopisprod div {color:grey; padding:6px 0 6px 10px; background:-moz-linear-gradient(center top , #F6FAFF 0%, rgba(255, 255, 255, 0.01), #DAF3FD 98%, 

#479AC6 100%) repeat scroll 0 0 transparent;}
.mshopis3 {font-family:tahoma,verdana,helvetica,sans-serif; font-size:12px; color:grey; text-align:left; margin: 3px;}
.mshopis5 {font-family:tahoma,verdana,helvetica,sans-serif; font-size:8px; color:grey; font-weight:bold;}
.mshimgopis {text-align:center; vertical-align: middle; height: 301px; width: 267px;}
.mshopisbold {font-size:14px; color:black; font-weight:bold;}
.mshimgopis2 {padding-top:12px; text-align:center; vertical-align: middle; cursor: pointer;}
.mshname{margin: 12px 0 12px 0;color:#d4eeff; font-family:tahoma,verdana,helvetica,sans-serif; 

font-size:14px;font-weight:bold;color:blue;text-align:center;}
.mshquantity {border-color:#929090 #DCDEE1 #DCDEE1 #929090;
	   border-style:solid; border-width:1px;
           margin:4px 0 4px 10px; padding:2px 5px;width:57px; color:#3B3935;
	   font-family:tahoma,verdana,helvetica,sans-serif; font-size:11px; background-color: blue ;}

.mshmenu  {margin:0;  background: white url(mshtb1.png) repeat-x top left;}
.mshmenu a {color:white; text-decoration: none; font-weight: bold; font: 12px/16px tahoma,verdana,helvetica,sans-serif;}
.mshmenu div {color:white;}
.mshbaner {height:64px; color:#666666;  font-family: Trebuchet MS,Arial,Helvetica,sans-serif; background:#f1f6fa;}
.mshbaner table{table-layout: auto;}
.mshbaner h1{font-size:42px;color:#666666;}
.mshbaner h2{font-size:20px;color:#666666;}
.mshlogo {width:230px;}
.mshlogo img{padding: 2px 30px  2px 30px; height:96px;}

.mshgroup {margin:0;  background: #f1f6fa; font-family:tahoma,verdana,helvetica,sans-serif; font-size:12px; color:#313D50;}
.mshgroup h1 {background: url("mshtb2.png") no-repeat; color:white; margin-top: 0px; padding: 0px 0 0 42px; font-weight: bold; font: 12px/18px 

tahoma,verdana,helvetica,sans-serif;}
.mshgroup ul {margin: 0px 0 0 12px;   list-style: none;}

.mshsection {vertical-align:top; margin: 0; height:350px; padding:20px;text-align:center; font: 12px/16px tahoma,verdana,helvetica,sans-serif; 

border-color:#929090 #DCDEE1 #DCDEE1 #929090; border-style:solid; border-width:1px;}
.mshsection div {margin: 6px 0px 6px 0px;}
.mshsection h1 {font-size:13px; font-weight:bold; color:#313D50; margin: 6px 0px 6px 0px;}
.mshsection h2 {font-size:12px; font-weight:normal; color:#313D50; margin: 0; padding:0;}
.mshsectionimg {height: 140px;}

.mshico {float:left; margin: 0 6px 0 0;}
.mshgroup li {background: url(mshpkt.png) no-repeat top left; padding-left:16px; font-size:14px;cursor: pointer; }
.mshgroup li[mshset="on"] {font-size:19px;}
.mshgroup li[mshset="off"] {font-size:12px;}
.mshgroup p{margin:0;padding:2px 5px;}

.mshinput {border-color:#929090 #DCDEE1 #DCDEE1 #929090; border-style:solid; border-width:1px;
           padding:2px 5px;
           width:57px;
           margin: 0 0px 0 0px;
           font-family:tahoma,verdana,helvetica,sans-serif; font-size:11px;
           background-color: blue transparent;
           display:block; overflow:hidden; display: inline;}
.mshszukaj {border-color:#929090 #DCDEE1 #DCDEE1 #929090; border-style:solid;
 border-radius: 8px;
  background: -moz-linear-gradient(bottom, rgba(210,210,234,0.85), rgba(235,255,255,0.65));
  background: -webkit-linear-gradient(bottom, rgba(210,210,234,0.85), rgba(235,255,255,0.65));

border-width:1px; margin:10px 0 20px 0px;}
.mshszukaj input{margin:2px 20px;   font-size: 18px;width:80%;}

.mshsection .fieldliczba {
 height:60px;
  border-radius: 8px;

text-align: left;
margin:0;
padding:0;
}
.mshsection .fieldliczba input{
margin: 11px 15%;
width:70%;
height:auto;
font-size:28px;
z-index:10;
position:relative;

    border: 1px solid #CCCCCC;

}

.mshsection .fieldliczba .zipper{display:block;margin:1px 6px;  white-space: normal;}
.mshsection .fieldliczba .zipper div{
 z-index:;
 top:-46px;height:33px;position:absolute;display:inline-block;border:0px;width:100%;
  overflow:hidden;
  margin:0;
  padding:0;
   background:#f9f9f9 ;
   background: -moz-linear-gradient(top, rgba(159,210,204,0.6), rgba(235,255,255,0.4));
   background: -webkit-gradient(linear,left top ,left bottom, from( rgba(159,210,204,0.6)), to(rgba(235,255,255,0.4)));



}

.mshsection .zipper div p{width:15%; }
.mshsection .zipper p:first-child{background-color:red;background:url(numberminus.png) no-repeat left center;}
.mshsection .zipper p:last-child{background-color:blue;background:url(numberplus.png) no-repeat right center;float:right;text-align:right;}

.mshdisplay {position:relative;cursor:pointer;height:60px;}
.mshdisplay h1{background: url("mshtb2.png") no-repeat;
color:blue; margin-top: 0px; padding: 0px 0 0 42px; font-weight: bold; font: 12px/18px tahoma,verdana,helvetica,sans-serif;
}
.mshdisplay em {
color: darkblue;
right: 10px;
top: 3px;
font-size: 1em;
font-weight: bold;
position: absolute;
}
.mshdisplay i {
color: blue;
right: 10px;
bottom: 3px;
font-size: 1.2em;
font-weight: bold;
position: absolute;
}

.mshlogout{
 width:100%;
 float:right;
}

.middlebar .tablematrix{border:0px none;}
.middlebar .tableform{backround:none;}
```


### Kody do wyświetlania danych zapisanych w bazie towarów
* ^T1 pierwsza linia nazwy towaru 
* ^T2 druga linia nazwy towaru 
* ^NO opis towaru
* ^NV stawka podatku VAT
* ^NL link
* ^NA atest
* ^NP producent towaru
* ^Np promocja
* ^No objętość
* ^Nn masa netto towaru
* ^Nb masa brutto towaru
* ^C0 cena towaru
* ^B0 cena sprzedaży brutto
* ^M1 stan magazynu 1
* ^z1 ilość zamówień towaru