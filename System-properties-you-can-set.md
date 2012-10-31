By setting system properties you can tweak the operation some aspects of PureJavaComm.

You can set the system property in the code via `System.setProperty(name,value);` or
on the command line when launching an application via the -D switch.

Following is a list of supported properties with brief explanation of their usage.

**purejavacomm.loglevel**

This sets the logging level (0-6) that controls the amount of trouble shooting information printed out to the console.

**purejavacomm.use_poll**

If set then internally PJC will use poll() system call instead of select(). Poll system
calls allows a larger number of file descriptors than select(). If you don't know what
this means, you don't need this.

**purejavacomm.portnamepattern**

**purejavacomm.portnamepattern.macosx.JTermiosImpl**

**purejavacomm.portnamepattern.windows.JTermiosImpl**

**purejavacomm.portnamepattern.freebsd.JTermiosImpl**

**purejavacomm.portnamepattern.linux.JTermiosImpl**

**purejavacomm.portnamepattern.solaris.JTermiosImpl**

These properties can be used to override the regular expression that is used to match operating system device names to filter out serial ports. You can set **purejavacomm.portnamepattern** to globally override the match pattern or you can individually override it for each operating system with the one or more of the  other listed properties.

Here is a list of the default regular expressions and what they match.

  
    OS          Regular expression        Port name...
    -------------------------------------------------------------------
    Linux       ^tty*                     Starts with 'tty'
    Mac OS      ^(tty\.|cu\.).*           Starts with 'cu.' or 'tty.'
    FreeBSD     ^(tty\.|cu\.).*           Starts with 'cu.' or 'tty.'
    Solaris     .*                        Anything goes
    Windows     ^COM.*                    Starts with 'COM'
  
  
 