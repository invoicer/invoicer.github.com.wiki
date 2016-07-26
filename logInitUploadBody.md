[[jpk]] ←  logInitUploadBody

***

```xml

<?xml version="1.0"?>
<ds:Signature Id="Madar-Signature-1" xmlns:ds="http://www.w3.org/2000/09/xmldsig#">
  <ds:SignedInfo>
    <ds:CanonicalizationMethod Algorithm="http://www.w3.org/TR/2001/REC-xml-c14n-20010315"/>
    <ds:SignatureMethod Algorithm="http://www.w3.org/2001/04/xmldsig-more#rsa-sha256"/>
    <ds:Reference URI="#Dokument-0" Type="http://www.w3.org/2000/09/xmldsig#Object">
      <ds:Transforms>
        <ds:Transform Algorithm="http://www.w3.org/2000/09/xmldsig#base64"/>
      </ds:Transforms>
      <ds:DigestMethod Algorithm="http://www.w3.org/2001/04/xmlenc#sha256"/>
      <ds:DigestValue>ji0EBCMXib9F8j9Q1F5ng1UObdqzQHyhb1sCwbYpUEU=</ds:DigestValue>
    </ds:Reference>
    <ds:Reference URI="#Madar-SignedProperties-1" Type="http://uri.etsi.org/01903#SignedProperties">
      <ds:Transforms>
        <ds:Transform Algorithm="http://www.w3.org/TR/2001/REC-xml-c14n-20010315"/>
      </ds:Transforms>
      <ds:DigestMethod Algorithm="http://www.w3.org/2001/04/xmlenc#sha256"/>
      <ds:DigestValue>m2w8bdDqo76MPIBCxFHw0YszprNpUltrCyugOYOZQSI=</ds:DigestValue>
    </ds:Reference>
  </ds:SignedInfo>
  <ds:SignatureValue>JpR2tjROUPDtdXPhDMaV3/hDWUGkQ0Lsqfal8NeFIKxoSPyursdhWemIGA5ZSxW4h/zWwrs2/VdhJBQ5o7uCurkEvgipihnzir3oc8Oszzejsw4egk4mjeQIH2wB9VfCBCWoTxS5sN4gBXVY9qxLJNMYtUXGfpGU64GtwBInrWk=</ds:SignatureValue>
  <ds:KeyInfo>
    <ds:X509Data>
      <ds:X509Certificate>MIIEmzCCA4OgAwIBAgIQYdOoKEGsebgiY4Qoi8VEtTANBgkqhkiG9w0BAQUFADB
cMRUwEwYDVQQFEwxOciB3cGlzdTogMTQxCzAJBgNVBAYTAlBMMSEwHwYDVQQKDBh
Bc3NlY28gRGF0YSBTeXN0ZW1zIFMuQS4xEzARBgNVBAMMCkNFUlRVTSBRQ0EwHhc
NMTYwNTExMDM0MTEzWhcNMTgwNTExMDM0MTEzWjBkMRcwFQYDVQQDDA5EYXJpdXN
6ICBNYXp1cjEQMA4GA1UEKgwHRGFyaXVzejEOMAwGA1UEBAwFTWF6dXIxGjAYBgN
VBAUTEVBFU0VMOjY5MTEyMDExOTczMQswCQYDVQQGEwJQTDCBnzANBgkqhkiG9w0
BAQEFAAOBjQAwgYkCgYEAlC0x9v0edS3osJ8OyyVulu0QyvYSV5j8RHTbj6+eEE9
Mi2LZBvAFjsjqP6hyp+YVZ8Ox0cX8TtrJVohDcFP0zqDhD0HQlvTmmZlj8BOOTaV
hja+bbqaRMzZWxtN6IvxnHSh2qzumK3Xmujw4Ptel+KqJg91lpQNC0hqH1mz+vtE
CAwEAAaOCAdMwggHPMAwGA1UdEwEB/wQCMAAwLwYDVR0fBCgwJjAkoCKgIIYeaHR
0cDovL2NybC5jZXJ0dW0ucGwvcWNhMTYuY3JsMB8GA1UdIwQYMBaAFL9zsRQ2yl2
yG82pe2JX7+Q6eoI/MB0GA1UdDgQWBBRNPIGjpIa1+klACrABzllR8Tz8nDAOBgN
VHQ8BAf8EBAMCBkAwggESBgNVHSABAf8EggEGMIIBAjCB/wYLKoRoAYb2dwIEAQE
wge8wLQYIKwYBBQUHAgEWIWh0dHA6Ly93d3cuY2VydHVtLnBsL3JlcG96eXRvcml
1bTCBvQYIKwYBBQUHAgIwgbAwHxYYQXNzZWNvIERhdGEgU3lzdGVtcyBTLkEuMAM
CAQEMgYxDZXJ0dW0gUUNBIE9zb2Jpc3R5IC0ga3dhbGlmaWtvd2FueSBjZXJ0eWZ
pa2F0IHd5ZGFueSBwcnpleiBBc3NlY28gRGF0YSBTeXN0ZW1zIFMuQS4gemdvZG5
pZSB6IHd5bWFnYW5pYW1pIFVzdGF3eSBvIHBvZHBpc2llIGVsZWt0cm9uaWN6bnl
tLjAoBggrBgEFBQcBAwQcMBowCAYGBACORgEBMA4GCSqEaAFlAwEBAgoBATANBgk
qhkiG9w0BAQUFAAOCAQEAFJhCxIZ5Q6WO49hrQUe4zmMUVXpqyhEegzdu+BdfS+V
7D2JpS2hCf1hE8ABn4Wv/3P9vDk46sqj8F7opOdfd2Wl9rL9s4JRO7oKLsBAkEUv
m5eIkL6jZ6MAPRtaVF1uHWtcbpocEoq784H5+PX2NusXEZ7BHD0Ee0N9mKUElgzm
po57REjxd6+K0emMx5Kvi+qwOOb5Q/nxpiXIcq5mazLUXytAP5tKzTqz0hiD+ycM
PjgVh01yh4wQLQCI7AMfJXWraujswKqiczlVWwfIPEbS228vwqAzlUwsveDEEaE7
6ZxtrFrDklgFOBtOBR28PXZCul4xGT6svmomm3q6z8Q==</ds:X509Certificate>
    </ds:X509Data>
  </ds:KeyInfo>
  <ds:Object Id="Dokument-0">DQo8SW5pdFVwbG9hZCB4bWxucz0iaHR0cDovL2UtZG9rdW1lbnR5Lm1mLmdvdi5wbCI+DQogIDxEb2N1bWVudFR5cGU+SlBLPC9Eb2N1bWVudFR5cGU+DQogIDxWZXJzaW9uPjAxLjAyLjAxLjIwMTYwNjE3PC9WZXJzaW9uPg0KICA8RW5jcnlwdGlvbktleSBtb2RlPSJFQ0IiIHBhZGRpbmc9IlBLQ1MjMSIgZW5jb2Rpbmc9IkJhc2U2NCIgYWxnb3JpdGhtPSJSU0EiPmhsaThUVHdVRU5EK1k0TGR6OHF1Q1MwekF2VndOdWYxZDNNU2FNS2VmdFZSc083Sy9yVWdpYVpjaVR1RUtiN3lkclJPeGlpMGdBUmtHZVNmM09yVHNaMGZHUlF4RDRaQkp2NDM3Uzk0NjhYM1c1VkdPbVBKVUlLWnF0TVRXellDK1psS3IzcWZIeTBXWUJ4dmVkcVdVd3dVTDVNWjM4TVVSaDg1ZUJZU0E5Y2w1aXdwRlB3YTFJZzdvVk1aREFoRHR1OW5Pbis5bDlzOUVsa2Nsa2ttTXhPQ3JYd1duVExzUmlsV1BMRnZVWm91d2lHSkdBL21sZzdYaEt5c1A2M3JIdnFUbU1LaE9XaHhTUVpacGhXTVgvYmI2QmNtK2ErZDBkZit0VDFqUEhXRUdjOXNUaGtnaCtSMGVNVWlETG00QzlWd2lOakhVZFR5SzF6MS9hSnVaUT09PC9FbmNyeXB0aW9uS2V5Pg0KICA8RG9jdW1lbnRMaXN0Pg0KICAgIDxEb2N1bWVudD4NCiAgICAgIDxGb3JtQ29kZSBzeXN0ZW1Db2RlPSJKUEtfVkFUICgxKSIgc2NoZW1hVmVyc2lvbj0iMS0wIj5KUEtfVkFUPC9Gb3JtQ29kZT4NCiAgICAgIDxGaWxlTmFtZT5GaWxlTmFtZTE8L0ZpbGVOYW1lPg0KICAgICAgPENvbnRlbnRMZW5ndGg+MjUzMTwvQ29udGVudExlbmd0aD4NCiAgICAgIDxIYXNoVmFsdWUgZW5jb2Rpbmc9IkJhc2U2NCIgYWxnb3JpdGhtPSJTSEEtMjU2Ij5TZW9DdElYV1hwVHZGcWp1QjlBQVlKMEVGc2ZDMFdNQm4yMVNjZTlUa3o4PTwvSGFzaFZhbHVlPg0KICAgICAgPEZpbGVTaWduYXR1cmVMaXN0IGZpbGVzTnVtYmVyPSIxIj4NCiAgICAgICAgPFBhY2thZ2luZz4NCiAgICAgICAgICA8U3BsaXRaaXAgbW9kZT0iemlwIiB0eXBlPSJzcGxpdCIvPg0KICAgICAgICA8L1BhY2thZ2luZz4NCiAgICAgICAgPEVuY3J5cHRpb24+DQogICAgICAgICAgPEFFUyBtb2RlPSJDQkMiIHNpemU9IjI1NiIgYmxvY2s9IjE2IiBwYWRkaW5nPSJQS0NTIzciPg0KICAgICAgICAgICAgPElWIGJ5dGVzPSIxNiIgZW5jb2Rpbmc9IkJhc2U2NCI+TVRJek5EVTJOemc1TURFeU16UTFOZz09PC9JVj4NCiAgICAgICAgICA8L0FFUz4NCiAgICAgICAgPC9FbmNyeXB0aW9uPg0KICAgICAgICA8RmlsZVNpZ25hdHVyZT4NCiAgICAgICAgICA8T3JkaW5hbE51bWJlcj4xPC9PcmRpbmFsTnVtYmVyPg0KICAgICAgICAgIDxGaWxlTmFtZT5GaWxlTmFtZTEuemlwPC9GaWxlTmFtZT4NCiAgICAgICAgICA8Q29udGVudExlbmd0aD4xMDcyPC9Db250ZW50TGVuZ3RoPg0KICAgICAgICAgIDxIYXNoVmFsdWUgZW5jb2Rpbmc9IkJhc2U2NCIgYWxnb3JpdGhtPSJNRDUiPllLdXd5MnJJdFZaK1FvZDVxQXZiT3c9PTwvSGFzaFZhbHVlPg0KICAgICAgICA8L0ZpbGVTaWduYXR1cmU+DQogICAgICA8L0ZpbGVTaWduYXR1cmVMaXN0Pg0KICAgIDwvRG9jdW1lbnQ+DQogIDwvRG9jdW1lbnRMaXN0Pg0KPC9Jbml0VXBsb2FkPg==</ds:Object>
  <ds:Object>
    <xades:QualifyingProperties Target="#Madar-Signature-1" xmlns:xades="http://uri.etsi.org/01903/v1.3.2#">
      <xades:SignedProperties Id="Madar-SignedProperties-1" xmlns:ds="http://www.w3.org/2000/09/xmldsig#" xmlns:xades="http://uri.etsi.org/01903/v1.3.2#">
        <xades:SignedSignatureProperties>
          <xades:SigningTime>2012-02-25T15:26:46+01:00</xades:SigningTime>
          <xades:SigningCertificate>
            <xades:Cert>
              <xades:CertDigest>
                <ds:DigestMethod Algorithm="http://www.w3.org/2000/09/xmldsig#sha1"/>
                <ds:DigestValue>W3RHz3wjO2L1xcmITpqhTI6BkhQ=</ds:DigestValue>
              </xades:CertDigest>
              <xades:IssuerSerial>
                <ds:X509IssuerName>CN=CERTUM QCA, O=Asseco Data Systems S.A., C=PL, SERIALNUMBER=Nr wpisu: 14</ds:X509IssuerName>
                <ds:X509SerialNumber>130034100862552638034878398457083937973</ds:X509SerialNumber>
              </xades:IssuerSerial>
            </xades:Cert>
          </xades:SigningCertificate>
        </xades:SignedSignatureProperties>
      </xades:SignedProperties>
    </xades:QualifyingProperties>
  </ds:Object>
</ds:Signature>

```