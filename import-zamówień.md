[[webapi]] ORDERS

# format EDI- XML
```xml
<?xml version="1.0" ?>
<Document-Order>
<Order-Header><OrderNumber>M3800/HI/08</OrderNumber>
<OrderDate>2008-07-21</OrderDate>
<DocumentFunctinCode>O</DocumentFunctinCode>
</Order-Header>
<Order-Parties><Buyer><ILN>5900009930250</ILN>
<BuyerTaxID>7260129071</BuyerTaxID>
</Buyer>
<Seller><SelerID>5900009930221</SelerID>
<SelerTaxID>6272595648</SelerTaxID>
</Seller>
<DeliveryPoint><ILN>5900009930250</ILN>
<SelerTaxID>6272595648</SelerTaxID>
</DeliveryPoint>
</Order-Parties>
<Order-Lines>
<Line>
<Line-Item><LineNumber>1</LineNumber>
<EAN>5900003541515</EAN>
<SupplierItemCode>E01TK-01050101801</SupplierItemCode>
<BuyerItemCode>ZS9043</BuyerItemCode>
<ItemDescription>Taśma kablowa TKUV 40/8 czarna</ItemDescription>
<OrderedQuantity>10.00</OrderedQuantity>
<OrderedUnitNetPrice>0.00</OrderedUnitNetPrice>
<TaxAmount>-0.00</TaxAmount>
<NetAmount>0.00</NetAmount>
</Line-Item>
</Line>
</Order-Lines>
<Order-Summary><TotalLines>   1</TotalLines>
<TotalOrderedAmount>10.00</TotalOrderedAmount>
</Order-Summary>
</Document-Order>
```

