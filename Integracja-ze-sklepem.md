1) Zamówienia - czytaj dysk
2) Struktura pliku xml

`<?xml version="1.0" ?>`
   `<Document-Order>`
	  `<Order-Header>`
	    `<OrderNumber>sklep_int_10676</OrderNumber>`
	    `<OrderDate>2016-01-19</OrderDate>`
		`<DocumentyFunctionCode>O</DocumentyFunctionCode>`
		`<NeedInvoice>true</NeedInvoice>`
		`<DeliveryCost>17.07</DeliveryCost>`
 	  `</Order-Header>`
	  `<Order-Parties>`
	    `<Buyer>`
	      `<Name> H.A.J. MADA</Name>`
	      `<Adress> ul.Wojska Polskiego 12/2</Adress>`
	      `<postalCode>44-100</postalCode>`
	      `<City>Gliwice</City>`
	      `<email>madar@gmail.com</email>`
	      `<NIP>6481007070</NIP>`
	    `</Buyer>`
	    `<Seller>`
              `<SelerID>Online  shop</SelerID>`
	    `</Seller>`
	  `</Order-Parties>`
	  `<Order-Lines>`
		`<Line>`
	           `<Line-Item>`
		      `<LineNumber>1</LineNumber>`
		      `<Index>INT20282</Index>`
		      `<ItemDescription>STALGAST Pojemnik GN 1/2 ECO   65 mm / 112061</ItemDescription>`
		      `<OrderedQuantity>2.00</OrderedQuantity>`
                      `<OrderedUnitNetPrice>14.88</OrderedUnitNetPrice>`
		    `</Line-Item>`
	         `</Line>`
`(...)`
					  
	  `</Order-Lines>`
	  `<Order-Summary>`
	    `<TotalLines>5</TotalLines>`
	    `<TotalOrderedAmount>537.56</TotalOrderedAmount>`
	  `</Order-Summary>`
    `</Document-Order>`