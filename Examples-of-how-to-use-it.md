## Creating CDOC documents containing encrypted files

### CDOC 1.1
```java
DataFile dataFile = new DataFile("file_name", "file_content".getBytes()); // file to encrypt
InputStream authCertificateInputStream = new FileInputStream("/path/to/recipient/certificate");
byte[] cdocContent = CDOCBuilder.defaultVersion() // or .version("1.1")
        .withDataFile(dataFile) // this can be chained successively for encryption of multiple files
        .withRecipient(authCertificateInputStream) // this can be chained successively for multiple recipients
        .build();
```

### CDOC 1.0
```java
DataFile dataFile = new DataFile("file_name", "file_content".getBytes());
InputStream authCertificateInputStream = new FileInputStream("/path/to/recipient/certificate");
byte[] cdocContent = CDOCBuilder.version("1.0")
        .withDataFile(dataFile) // this can be chained successively for encryption of multiple files
        .withRecipient(authCertificateInputStream) // this can be chained successively for multiple recipients
        .build();
```

>**Note** CDOC 1.0 works only for recipients owning RSA key pair. It is recommended to use CDOC 1.1, because it works out-of-the-box without the knowledge of the recipient's key pair algorithm.

## Decryption of files from CDOC documents

### Using soft certificates
```java
List<DataFile> dataFiles = new CDOCDecrypter()
        .asRecipient(new FileInputStream("/path/to/your/auth/certificate")) // certificate specification is mandatory when CDOC contains multiple recipients
        .withPrivateKey(new FileInputStream("/path/to/your/private/key"))
        .decrypt(new FileInputStream("path/to/cdoc"));
```

### Decrypting with smart card or other hardware module (using PKCS#11)
```java
List<DataFile> dataFiles = new CDOCDecrypter()
        .withPkcs11("/path/to/pkcs11/driver", "your PIN1", 0) 
        .decrypt(new FileInputStream(cdoc));
```

>**Note** Using PKCS#11 requires installing [OpenSC](https://github.com/OpenSC/OpenSC/releases) (or other) smart card/hardware token library on the machine. Once installed the PKCS#11 driver path should be specified as the input (e.g. "/usr/local/lib/onepin-opensc-pkcs11.so" for OpenSC installation on UNIX systems)