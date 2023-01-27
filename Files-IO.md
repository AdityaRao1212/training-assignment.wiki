# Understanding of various File related classes:
The file class, as the name suggests, has methods for performing various operations on files and directories. Why is this needed? There are tons of different ways to represent filenames and paths across all operating systems. This class extends the Object class and implements the serializable and comparable interfaces.

The file class is essential when you need to work on files and directories. For example, if you need to check whether a file has the appropriate directory name you need the file class.

The file class package is present in the java.io package. The abstract pathname of the file or a directory is a java.io.File object whether the pathname string is actually a String object.

One thing to know before we dive into the concepts is that the instances of the file classes that you create are immutable. This means that the instances do not change their values. They return errors if you try to change their individual values explicitly. The abstract pathname of the file will remain intact throughout the duration of the program.

## Creating File Object in Java:

Syntax:
```
File <objectname>=new File(<Directory>)
```
This will create a file with the name objectname. However, do note that the name of the object is abstract and absolute in nature.

However, there are a few constructors in the File class which help in creating filenames and directories. They are:

* File(File parent, String child): This constructor creates a file instance from a parent pathname and a child string pathname.
* File(String pathname): This converts the given pathname to an abstract pathname and converts it to a new file instance.
* File(String parent, String child): It takes the parent pathname and child pathname and creates a file instance from it.
* File(URI uri): This constructor converts the URI abstract pathname to a file instance.

![image](https://user-images.githubusercontent.com/72941052/215049902-ce410fee-e567-45ba-a7e5-4a190c4459fc.png)


# Write Files:
We use the FileWriter class together with its write() method to write some text to the file. Note that when you are done writing to the file, you should close it with the close() method:
```
import java.io.FileWriter;   // Import the FileWriter class
import java.io.IOException;  // Import the IOException class to handle errors

public class WriteToFile {
  public static void main(String[] args) {
    try {
      FileWriter myWriter = new FileWriter("filename.txt");
      myWriter.write("Files in Java might be tricky, but it is fun enough!");
      myWriter.close();
      System.out.println("Successfully wrote to the file.");
    } catch (IOException e) {
      System.out.println("An error occurred.");
      e.printStackTrace();
    }
  }
}
```

# Read Files:
We use Scanner class to read the content from the files.

```
import java.io.File;  // Import the File class
import java.io.FileNotFoundException;  // Import this class to handle errors
import java.util.Scanner; // Import the Scanner class to read text files

public class ReadFile {
  public static void main(String[] args) {
    try {
      File myObj = new File("filename.txt");
      Scanner myReader = new Scanner(myObj);
      while (myReader.hasNextLine()) {
        String data = myReader.nextLine();
        System.out.println(data);
      }
      myReader.close();
    } catch (FileNotFoundException e) {
      System.out.println("An error occurred.");
      e.printStackTrace();
    }
  }
}
```

# Various IO Stream Classes and their usages:
A stream is a sequence of data. In Java, a stream is composed of bytes. It's called a stream because it is like a stream of water that continues to flow.


In Java, 3 streams are created for us automatically. All these streams are attached with the console.

1) System.out: standard output stream
Java application uses an output stream to write data to a destination; it may be a file, an array, peripheral device or socket.

2) System.in: standard input stream
Java application uses an input stream to read data from a source; it may be a file, an array, peripheral device or socket

3) System.err: standard error stream

Code for output:
```
System.out.println("simple message");  
```

Code for error:
```
System.err.println("error message");  
```

Code for input:
```
int i=System.in.read();//returns ASCII code of 1st character  
System.out.println((char)i);//will print the character  
```

![image](https://user-images.githubusercontent.com/72941052/215054371-a9fe20d6-a3c4-449b-84e4-d8dcf6449c4c.png)


![image](https://user-images.githubusercontent.com/72941052/215054419-84eed5b7-b8f9-4167-a644-057158c35b79.png)


# Class Hierarchy of various File IO classes:

![image](https://user-images.githubusercontent.com/72941052/215051807-bcffabf8-f044-4cef-a7ae-6615a9130f14.png)

![image](https://user-images.githubusercontent.com/72941052/215051854-0f3ad7b8-80f7-4146-8f75-267242ea4276.png)

