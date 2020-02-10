## Interface
An interface is a contract which is used by the dependent entities to identify the functionalities made available. It is a collection of methods without any implementations. 
In Java 8 onward, interfaces can have default implementations which make them even more powerful and provides a backward compatible way to enhance any interface. 

## Advantages of using Interfaces
- It helps in achieving Inversion of Control (IoC)
- Makes it easier to enhance functionality by adding more features without breaking the existing implementation.
- Makes it easier to test. 

## Why are they recommended for Spring Beans?
Interfaces help in making IoC easier because the beans can depend on their dependencies using their interfaces and the Spring IoC container at runtime can inject relevant implementations of the interfaces.

```
class FileServiceResponse{
  int size;
  InputStream fileDataStream;
}

interface FileService{
  void write(String fileName, byte[] data);
  boolean exists(String fileName, byte[] data);
  FileServiceResponse read(String fileName);
  void delete(String fileName);
}

/*
Implementation to read from File System
*/
public class FileSystemFileService implements FileService{
  //Root path injected via Spring's properties
  @Value("${app.root-path}")
  String rootPath;
  
  //Implement all the methods
}

/*
Implementation to read from AWS S3
*/
public class S3FileService implements FileService{
  //Bucket name for S3
  @Value("${app.bucket-name}")
  String bucketName;

  //implement all the methods
}

```
