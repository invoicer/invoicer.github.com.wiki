[[export stanu i cen towarów|export-danych]]
`http://127.0.0.1:8001/export.htm?name=SKLEP;pass=IpyH3Cb+BgKWh22YDSU4Uw==;kod=stan; `

[[import faktur]]
`http://127.0.0.1:8001/import.htm?name=SKLEP;pass=IpyH3Cb+BgKWh22YDSU4Uw==;docum=VAT;file=31012012.fpp`

[[import zamówień]]
`http://127.0.0.1:8001/import.htm?name=SKLEP;pass=IpyH3Cb+BgKWh22YDSU4Uw==;docum=ORDER;file=0001.xml`

[[eksport do faktur elektronicznych]]
`http://127.0.0.1:8001/import.htm?name=EWA;pass=3Jy4ny1Z2Cmm6dRIrklcMA==;docum=INVOICE;file=FPROF18.pdf FPROF18.pdf`

[[przenoszenie wiadomości serwisowych]]
`http://127.0.0.1:8001/import.htm?name=EWA;pass=3Jy4ny1Z2Cmm6dRIrklcMA==;docum=message;file=text`


### [[curl]]  testowanie połączeń