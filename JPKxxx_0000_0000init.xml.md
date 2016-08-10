[[jpk]] ←

***

Treść komunikatu

```xml

<InitUpload xmlns="http://e-dokumenty.mf.gov.pl">
  <DocumentType>JPK</DocumentType>
  <Version>01.02.01.20160617</Version>
  <EncryptionKey mode="ECB" padding="PKCS#1" encoding="Base64" algorithm="RSA">m8e+SVr1OzZiLaK0eu24qWa5hol0aptKRmvbar9w5TDlNbLVUOWShAzg0iSyJcAS+G6WCkDeuRROnBPhYndtzDTdLKnc5gp+9+U/bzApA00v570XWFHOBg475ony9tkLy68ZaXcE87hD0kcj79l5t6IoxfK32sr9KcT5PqbYZbH7oe4Ns5OwbidU9GwKnV8szAc7I+XaUNOWDjzPoeIMMFTJV4ZiYG3y4povGB8z8KGqj64uYuWzayzbFIr1gcLrYGoT0t3lDJ2xEhJNiJVhQaCNU/Kp/IM71psgC8tefs+w7i+If5T3ohBZpRx8JSjM8wf7stO8gu8on0h9BdwMVw==</EncryptionKey>
  <DocumentList>
    <Document>
      <FormCode systemCode="JPK_VAT (1)" schemaVersion="1-0">JPK_VAT</FormCode>
      <FileName>FileName1</FileName>
      <ContentLength>2095</ContentLength>
      <HashValue encoding="Base64" algorithm="SHA-256">kQtI8hu2QLAMeYfRm79Pw1gt+gNQxPEDkpPjInOAwg8=</HashValue>
      <FileSignatureList filesNumber="1">
        <Packaging>
          <SplitZip mode="zip" type="split"/>
        </Packaging>
        <Encryption>
          <AES mode="CBC" size="256" block="16" padding="PKCS#7">
            <IV bytes="16" encoding="Base64">Oxev8HHVqixnAgZS6GYRXQ==</IV>
          </AES>
        </Encryption>
        <FileSignature>
          <OrdinalNumber>1</OrdinalNumber>
          <FileName>FileName1.zip.aes</FileName>
          <ContentLength>1056</ContentLength>
          <HashValue encoding="Base64" algorithm="MD5">RCvqT69N+HnfOyHy7e89Iw==</HashValue>
        </FileSignature>
      </FileSignatureList>
    </Document>
  </DocumentList>
</InitUpload>

```