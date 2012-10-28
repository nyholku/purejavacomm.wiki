# Installing PureJavaComm (PJC)

To use PureJavaComm in your program it is only necessary to include it and JNA in your class path. 

Most people use some integrated development environment like **Eclipse**. To include PJC in your class path in  Eclipse you just need to go to the project **Properties** (right click on the project name in the **Package Expoler**) , select **Java Build Path** from the list in left and click **Add External JARs...** on the right and then browse to find the necessary .jar files, **purejavacomm.jar** and **jna.jar**.

Assuming following example source structure four your project:

    currentdir/
       bin/
       src/
           yourpackage/
               YourMainClass.java
       lib/
           jna.jar
           purejavacomm.jar`

then this commandline should compile your code:

 
`javac -d bin -sourcepath ./src -cp lib/purejavacomm.jar:lib/jna.jar yourpackage/YourMainClass.java`

and this should run the code:

`java -cp bin:lib/purejavacomm.jar:lib/jna.jar yourpackage.YourMainClass`