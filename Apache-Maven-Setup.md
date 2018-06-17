# Apache Maven Installation

### Installation on Linux (EC2, Ubuntu, CentOs etc)

`sudo yum install maven`

### Installation on Windows

Download Apache Maven 3.1.1 from official Apache Maven website http://maven.apache.org/download.cgi. Select appropriate version like 
Ex  : apache-maven-3.1.1-bin.zip

Apache Maven contains set of files to be extracted to some place let say c:\maven  to be used. Just folders and files, that’s all no installation required.

Environment Variables

* JAVA_HOME
* Path
* MAVEN_HOME or M2_HOME
* M2(%M2_HOME%/bin)

Set JAVA_HOME and Path variables to appropriate Java installation .
Set Maven related variables. Add new  MAVEN_HOME  to point Maven 3.1.1 installation folder.

`MAVEN_HOME : C:\maven`

Update Path  variable to point Maven bin folder, so that you can use Maven commands from command-line.

Path : `MAVEN_HOME\bin;%Path%;`
Path : `%M2%;%Path%;`

### Verification of Maven 3.1.1 installation

Open command prompt and issue the command  `mvn -version`

```
Microsoft Windows [Version 6.1.7600]
Copyright (c) 2009 Microsoft Corporation.  All rights reserved.
C:\Users\Sudarshan>mvn -version
Apache Maven 3.1.1 (0728685237757ffbf44136acec0402957f723d9a; 2017-02-06 14:52:22+0530)
Maven home: C:\maven\bin..
Java version: 1.7.0_45, vendor: Oracle Corporation
Java home: C:\Program Files\Java\jdk1.7.0_45\jre
Default locale: en_US, platform encoding: Cp1252
OS name: "windows 7", version: "6.1", arch: "x86", family: "windows"
```


