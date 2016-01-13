By setting system properties you can tweak the operation of some aspects of PureJavaComm.

You can set the system property in the code via `System.setProperty(name,value);` or
on the command line when launching an application via the -D switch.

Following is a list of supported properties with brief explanation of their usage.

**purejavacomm.loglevel**

This sets the logging level (0-6) that controls the amount of trouble shooting information printed out to the console.

**purejavacomm.usepoll**

Note this parameter must be set before the port is instantiated.
 
If set then internally PJC will use poll() system call instead of select(). Poll system
calls allows a larger number of file descriptors than select(). If you don't know what
this means, you don't need this.

(Prior to version 0.11 this was name purejavacomm.use_poll, the old name is 
supported but deprecated).

**purejavacomm.portnamepattern**

**purejavacomm.portnamepattern.jtermios.macosx.JTermiosImpl**

**purejavacomm.portnamepattern.jtermios.windows.JTermiosImpl**

**purejavacomm.portnamepattern.jtermios.freebsd.JTermiosImpl**

**purejavacomm.portnamepattern.jtermios.linux.JTermiosImpl**

**purejavacomm.portnamepattern.jtermios.solaris.JTermiosImpl**

These properties can be used to override the regular expression that is used to match operating system device names to filter out serial ports. You can set **purejavacomm.portnamepattern** to globally override the match pattern or you can individually override it for each operating system with the one or more of the  other listed properties.

These properties can be set at anytime, but will not have effect on the Enumeration returned by CommPortIdentifier.getPortIdentifiers() that have been obtained before setting the property.

Here is a list of the default regular expressions and what they match.

  
    OS          Regular expression        Port name...
    -------------------------------------------------------------------
    Linux       ^tty*                     Starts with 'tty'
    Mac OS      ^(tty\.|cu\.).*           Starts with 'cu.' or 'tty.'
    FreeBSD     ^(tty\.|cu\.).*           Starts with 'cu.' or 'tty.'
    Solaris     .*                        Anything goes
    Windows     ^COM.*                    Starts with 'COM'
  
  
 