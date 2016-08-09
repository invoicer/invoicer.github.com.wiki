[[jpk]] ←

***
Odpowiedź ze statusem

```xml
{
"Code":120,
"Description":"Sesja została poprawnie zakończona. Dane zostały poprawnie zapisane. Trwa weryfikacja dokumentu",
"Details":"",
"Timestamp":"2016-08-07T20:04:37.0696364+00:00",
"Upo":""
}
```

```
{"Code":303,
"Description":"Dokument w trakcie weryfikacji podpisu, sprawdź wynik następnej weryfikacji dokumentu",
"Details":"PROCESSING_FINISHED",
"Timestamp":"2016-08-09T09:30:14+00:00",
"Upo":""}
```

```xml
{"Code":200,"Description":"Przetwarzanie dokumentu zakończone poprawnie. Wygenerowano UPO",
"Details":"669b61c4028e344a000000b01da7658b",
"Timestamp":"2016-08-09T12:31:27.8576992+00:00",
"Upo":"<?xml version=\"1.0\" encoding=\"UTF-8\" standalone=\"no\"?><ds:Signature xmlns:ds=\"http://www.w3.org/2000/09/xmldsig#\" Id=\"xmldsig-54da7afb-0344-4af5-a2be-5969fea900ae\">\n<ds:SignedInfo>\n<ds:CanonicalizationMethod Algorithm=\"http://www.w3.org/TR/2001/REC-xml-c14n-20010315\"/>\n<ds:SignatureMethod Algorithm=\"http://www.w3.org/2000/09/xmldsig#rsa-sha1\"/>\n<ds:Reference Id=\"xmldsig-54da7afb-0344-4af5-a2be-5969fea900ae-ref0\" Type=\"http://www.w3.org/2000/09/xmldsig#Object\" URI=\"#xmldsig-54da7afb-0344-4af5-a2be-5969fea900ae-object0\">\n<ds:DigestMethod Algorithm=\"http://www.w3.org/2000/09/xmldsig#sha1\"/>\n<ds:DigestValue>ntlunCwfhjmrmub7XptKOK6+h5M=</ds:DigestValue>\n</ds:Reference>\n<ds:Reference Type=\"http://uri.etsi.org/01903#SignedProperties\" URI=\"#xmldsig-54da7afb-0344-4af5-a2be-5969fea900ae-signedprops\">\n<ds:DigestMethod Algorithm=\"http://www.w3.org/2000/09/xmldsig#sha1\"/>\n<ds:DigestValue>2ElAbfPC/nHVJHNLupkwDy0KWHU=</ds:DigestValue>\n</ds:Reference>\n</ds:SignedInfo>\n<ds:SignatureValue Id=\"xmldsig-54da7afb-0344-4af5-a2be-5969fea900ae-sigvalue\">\nnARDemjzH4kv6gvjm7Tx7vR4qPWYDfWHboxwZFIIc99fGfJG0XuFL08QgBqAjF9irNNMP1MmMhpC\nACnebL4H+DBhcG1F2vbZnn5RQ5sR6uJfhhLbdalG+IFHatyg3uSGKfeDO05pq5UWiCF93XzASPYX\nnTuLNbbB3TSNpjPHDhnnlQgqnRIvEGSSeCAreqfMhEcwBfJtUvyDD2E998sbX3nSgcTx1epneoK4\neA22XdrH0rp61cknmuEGk/PrAHptLXYg9czPAtJsHiy5/E6piDQdP8GPMnrMCkVHCCuQI/034iKm\nw9lRrWQRZUWWr7IZ8S/WWCrlkf/gO8cchxan6Q==\n</ds:SignatureValue>\n<ds:KeyInfo>\n<ds:X509Data>\n<ds:X509Certificate>\nMIIGQzCCBSugAwIBAgIQewtoL2Lgs+Uc8WD9LPHkdjANBgkqhkiG9w0BAQUFADB3MQswCQYDVQQG\nEwJQTDEiMCAGA1UEChMZVW5pemV0byBUZWNobm9sb2dpZXMgUy5BLjEnMCUGA1UECxMeQ2VydHVt\nIENlcnRpZmljYXRpb24gQXV0aG9yaXR5MRswGQYDVQQDExJDZXJ0dW0gTGV2ZWwgSVYgQ0EwHhcN\nMTMxMDA0MTEyOTM0WhcNMTYxMDAzMTEyOTM0WjCBtDELMAkGA1UEBhMCUEwxHjAcBgNVBAoMFU1p\nbmlzdGVyc3R3byBGaW5hbnNvdzELMAkGA1UECwwCTUYxETAPBgNVBAcMCFdhcnN6YXdhMRQwEgYD\nVQQIDAttYXpvd2llY2tpZTEfMB0GA1UEAwwWZS1kZWtsYXJhY2plLm1mLmdvdi5wbDEuMCwGCSqG\nSIb3DQEJARYfaW5mby5lLWRla2xhcmFjamVAbW9mbmV0Lmdvdi5wbDCCASIwDQYJKoZIhvcNAQEB\nBQADggEPADCCAQoCggEBAOIh4aHzPWp6RIOsGnFApNnsGdL2f3+/62rghCk7qqNWwJLeaTS6DECA\nRkn8Rd8mDKLfsKnl0txgbOKH6v2t7338XlB7DZnKTnDjG4BnrhsYIDIN1fRDgnwMJktS7fU5h3pd\nP6g9HTcH86Bytz90VQLR/oadOu/aIoac7A4euMWqk+9n6iVujXp8waWwzo3nvrTNCINmNeMpoO/8\nrErLYWfKARZq9OTDxigzBTl09NYeSFsg750nv9xWZJ1j9wv1bGYjnpDMIXZMjFfG9W4hqDXG9ngR\natnFj0OOxgUmOpHj1qEp9Yla/M/da10pVBjbo6MgRNYksRIWrT2DoHTCkikCAwEAAaOCAoswggKH\nMAwGA1UdEwEB/wQCMAAwLAYDVR0fBCUwIzAhoB+gHYYbaHR0cDovL2NybC5jZXJ0dW0ucGwvbDQu\nY3JsMB8GA1UdIwQYMBaAFM1KRsoDZZDmMRAagsalHF7RUM8fMB0GA1UdDgQWBBSImYJBiXvjskWa\n8C/d3NLgLdLGqzAOBgNVHQ8BAf8EBAMCBPAwWgYIKwYBBQUHAQEETjBMMCEGCCsGAQUFBzABhhVo\ndHRwOi8vb2NzcC5jZXJ0dW0ucGwwJwYIKwYBBQUHMAKGG2h0dHA6Ly93d3cuY2VydHVtLnBsL2w0\nLmNlcjCCAT0GA1UdIASCATQwggEwMIIBLAYKKoRoAYb2dwICBDCCARwwJQYIKwYBBQUHAgEWGWh0\ndHBzOi8vd3d3LmNlcnR1bS5wbC9DUFMwgfIGCCsGAQUFBwICMIHlMCAWGVVuaXpldG8gVGVjaG5v\nbG9naWVzIFMuQS4wAwIBARqBwFVzYWdlIG9mIHRoaXMgY2VydGlmaWNhdGUgaXMgc3RyaWN0bHkg\nc3ViamVjdGVkIHRvIHRoZSBDRVJUVU0gQ2VydGlmaWNhdGlvbiBQcmFjdGljZSBTdGF0ZW1lbnQg\nKENQUykgaW5jb3Jwb3JhdGVkIGJ5IHJlZmVyZW5jZSBoZXJlaW4gYW5kIGluIHRoZSByZXBvc2l0\nb3J5IGF0IGh0dHBzOi8vd3d3LmNlcnR1bS5wbC9yZXBvc2l0b3J5LjAdBgNVHSUEFjAUBggrBgEF\nBQcDAgYIKwYBBQUHAwQwEQYJYIZIAYb4QgEBBAQDAgWgMCoGA1UdEQQjMCGBH2luZm8uZS1kZWts\nYXJhY2plQG1vZm5ldC5nb3YucGwwDQYJKoZIhvcNAQEFBQADggEBALj3OZaL1/DzbyRip8mePaIw\n1y8ryjabhxvYPV1JUiQQQa2XuuZUPcWV0s5ntlUaATt7QH2kGNKXenxeRjMX4/WrFtcnpq6+KBSx\nq0CH1V5J+byJcrqFtNpC9w4o6zwnDwqGXkU81HPtoGYo3BL/X7ws/MwhdXe3YpMgHadr1U0x6pJx\ndftf1pY6X0n1kAZ9sdbJvhmAFx2GA2mvkzQRqAZPrcjFvL7/PXUEc+Foj89KhqmEEKqnCcXI4c2u\nKzM62RSaHUNMArIaoxKdrNI1hKlh+z+DIeRmE7bD5Y8bacj9EqvmlWsbt3jCpVFhqjcaotE9/K8Z\nM2F1MMmajUjt8vI=\n</ds:X509Certificate>\n</ds:X509Data>\n</ds:KeyInfo>\n<ds:Object Id=\"xmldsig-54da7afb-0344-4af5-a2be-5969fea900ae-object0\" MimeType=\"text/xml\">
<Potwierdzenie wersjaSchemy=\"6.0\">
<NazwaPodmiotuPrzyjmujacego>Ministerstwo Finansów</NazwaPodmiotuPrzyjmujacego>
<NumerReferencyjny>669b61c4028e344a000000b01da7658b</NumerReferencyjny>
<SkrotDokumentu>VyWczcD8RGvcmYYvkSsBYeVrSpJMFJl8E4MlQ6OT7xs=[PiV7yMcTOKEwp2jSRbmvY/hA3lSTnixW0QxsFTRB/yA=]</SkrotDokumentu>
<SkrotZlozonejStruktury>012282deb7bd728ef5b9da4a56f6fe65</SkrotZlozonejStruktury>
<NazwaStrukturyLogicznej>Schemat_JPK_VAT(1)_v1-0.xsd</NazwaStrukturyLogicznej>
<DataWplyniecia>2016-08-07T22:04:33+02:00</DataWplyniecia>
<StempelCzasu>MjAxNi0wOC0wN1QyMjowNDozMyswMjowMA==</StempelCzasu>
<NIP1>6481007070</NIP1>
<KodUrzedu>2433</KodUrzedu>
<KodFormularza>JPK_VAT (1)</KodFormularza>
<Przyjeto>true</Przyjeto>
</Potwierdzenie>
</ds:Object>\n<ds:Object><xades:QualifyingProperties xmlns:xades=\"http://uri.etsi.org/01903/v1.3.2#\" xmlns:xades141=\"http://uri.etsi.org/01903/v1.4.1#\" Target=\"#xmldsig-54da7afb-0344-4af5-a2be-5969fea900ae\"><xades:SignedProperties Id=\"xmldsig-54da7afb-0344-4af5-a2be-5969fea900ae-signedprops\"><xades:SignedSignatureProperties><xades:SigningTime>2016-08-09T14:31:28.778+02:00</xades:SigningTime><xades:SigningCertificate><xades:Cert><xades:CertDigest><ds:DigestMethod Algorithm=\"http://www.w3.org/2000/09/xmldsig#sha1\"/><ds:DigestValue>pz8kN9wmFyRXQmEkBt/00N62iu0=</ds:DigestValue></xades:CertDigest><xades:IssuerSerial><ds:X509IssuerName>CN=Certum Level IV CA,OU=Certum Certification Authority,O=Unizeto Technologies S.A.,C=PL</ds:X509IssuerName><ds:X509SerialNumber>163554271871912133291305936243892806774</ds:X509SerialNumber></xades:IssuerSerial></xades:Cert></xades:SigningCertificate></xades:SignedSignatureProperties></xades:SignedProperties></xades:QualifyingProperties></ds:Object>\n</ds:Signature>"}
```

