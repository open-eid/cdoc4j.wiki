# Creating CDOC document

## CDOC 1.0
```java
DataFile dataFile = new DataFile("file_name", "file_content".getBytes()); // file to encrypt
InputStream certificateInputStream = new FileInputStream("/path/to/certificate");
byte[] cdocContent = CDOCBuilder.version("1.0")
        .withDataFile(dataFile) // you can chain this successively for decryption of multiple files
        .withRecipient(certificateInputStream)
        .build();
```

## CDOC 1.1
```java
DataFile dataFile = new DataFile("file_name", "file_content".getBytes());
InputStream certificateInputStream = new FileInputStream("/path/to/certificate");
byte[] cdocContent = CDOCBuilder.defaultVersion() // or .version("1.1")
        .withDataFile(dataFile)
        .withRecipient(certificateInputStream)
        .build();
```


