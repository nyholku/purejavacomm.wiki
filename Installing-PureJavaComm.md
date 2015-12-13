# Installing PureJavaComm (PJC)

Basically, there is no installation, to use PureJavaComm in your program it is only necessary to include it and JNA in your class path. 


## Using PJC in your source code

In your Java source code you just need to import the purejavacomm package like this:

    import purejavacomm.*;

If your are converting code that uses Sun's JavaComm or RXTX all you need to do is to change
the `import gnu.io.*;` or `import javax.comm.*;` to above.

PureJavaComm aims to be drop in replacement for the JavaComm `SerialPort` as documented in the the 
[JavaComm javadoc](http://docs.oracle.com/cd/E17802_01/products/products/javacomm/reference/api/javax/comm/package-summary.html)


## Using PJC in Eclipse

Most people use some integrated development environment like **Eclipse**. To include PJC in your class path in  Eclipse you just need to go to the project **Properties** (right click on the project name in the **Package Expoler**) , select **Java Build Path** from the list in left and click **Add External JARs...** on the right and then browse to find the necessary .jar files, **purejavacomm.jar** and **jna.jar**.

## Using PJC with Maven

To use the maven repository just add this to you '.pom' file:


    <dependency>
        <groupId>com.sparetimelabs</groupId>
        <artifactId>purejavacomm</artifactId>
        <version>xxx</version>
    </dependency>


where 'xxx' is the PureJavaComm version number you want to use.




## Using PJC with command line tools

### Compiling your code

Assuming following example source structure four your project:

    currentdir/
       bin/
       src/
           yourpackage/
               YourMainClass.java
       lib/
           jna.jar
           purejavacomm.jar`

then this command line should compile your code:

`javac -d bin -sourcepath ./src -cp lib/purejavacomm.jar:lib/jna.jar src/yourpackage/YourMainClass.java`

### Running your code

This should run your code from the command line assuming above:

`java -cp bin:lib/purejavacomm.jar:lib/jna.jar yourpackage.YourMainClass`

## Not using purejavacomm.jar 

Hopefully PJC Just Works(tm) for you and there is no need to modify it.

If however you need to modify it, one way to do that is to include it in the source
code base of your program. For an example of how compile and run the code in that kind of situation look at the `run` script in the top level of the PureJavaComm project, which script compiles and runs the built in test suite in PJC.
