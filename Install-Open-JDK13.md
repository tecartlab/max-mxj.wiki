# 1. Download openJDK for your machine

go to [http://jdk.java.net/](http://jdk.java.net/) and select the current Ready to use Version. Download the build for your OS and untar the content.

Alternative Download for Java: [https://www.azul.com/downloads](https://www.azul.com/downloads)

# 2. install openJDK

## 2.1 OSX

follow these [instructions](https://dzone.com/articles/installing-openjdk-11-on-macos)

## 2.2 Win

store the extracted folder under

`C:\Program Files\Java\`

in case of JDK15 it looks like

`C:\Program Files\Java\jdk-15.0.1`

### 2.2.1 edit the registry

1. open Notepad

2. paste the following code into the editor

```
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\JavaSoft]

[HKEY_LOCAL_MACHINE\SOFTWARE\JavaSoft\JDK]
"CurrentVersion"="1.15"

[HKEY_LOCAL_MACHINE\SOFTWARE\JavaSoft\JDK\1.15]
"JavaHome"="C:\\Program Files\\Java\\jdk-15.0.1"

[HKEY_LOCAL_MACHINE\SOFTWARE\JavaSoft\Java Development Kit]
"CurrentVersion"="1.15"

[HKEY_LOCAL_MACHINE\SOFTWARE\JavaSoft\Java Development Kit\1.15]
"JavaHome"="C:\\Program Files\\Java\\jdk-15.0.1"

[HKEY_LOCAL_MACHINE\SOFTWARE\JavaSoft\JRE]
"CurrentVersion"="1.15"

[HKEY_LOCAL_MACHINE\SOFTWARE\JavaSoft\JRE\1.15]
"RuntimeLib"="C:\\Program Files\\Java\\jdk-15.0.1\\bin\\server\\jvm.dll"
"JavaHome"="C:\\Program Files\\Java\\jdk-15.0.1"

[HKEY_LOCAL_MACHINE\SOFTWARE\JavaSoft\Java Runtime Environment]
"CurrentVersion"="1.15"

[HKEY_LOCAL_MACHINE\SOFTWARE\JavaSoft\Java Runtime Environment\1.15]
"RuntimeLib"="C:\\Program Files\\Java\\jdk-15.0.1\\bin\\server\\jvm.dll"
"JavaHome"="C:\\Program Files\\Java\\jdk-15.0.1"
```

4. adjust all the paths and versions according to the downloaded JDK in the previous step.

5. save the file with a .reg extension and execute it with admin rights. 

now your JDK is ready for action with this max-mxj package.

### 2.2.2 add the paths

If you need the JDK for other tools (like Atom) you need to add the search paths manually:

here [the detailed instructions](https://www.poftut.com/how-to-set-java-jre-and-jdk-home-path-and-environment-variables-on-windows/) (for Java 12)

in case of the above version the 

the `JAVA_HOME` variable would be `C:\Program Files\Java\jdk-15.0.1`

the newly added executable path inside the `Path` variable would be `C:\Program Files\Java\jdk-15.0.1\bin`
