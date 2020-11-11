# 1. Download openJDK for your machine

go to [http://jdk.java.net/](http://jdk.java.net/) and select the current Ready to use Version. Download the build for your OS and untar the content.

# 2. install openJDK

## 2.1 OSX

follow these [instructions](https://dzone.com/articles/installing-openjdk-11-on-macos)

## 2.2 Win

store the extracted folder under

`C:\Program Files\Java\`

in case of JDK15 it looks like

`C:\Program Files\Java\jdk-15.0.1`

### 2.2.1 setting the environment variables

1. Click on the search button. Then type "env" (without quotes). 

2. Click on the "Edit system environment variables" shortcut. 

3. Wait for the environment variables window to open.

4. Click on "New…". 

5. Enter "JAVA_HOME" as variable name. Enter the [JAVA_INSTALL_DIR] as variable value. 

In this tutorial, the Java installation directory is C:\Program Files\Java\jdk-xx.y.zz 

6. Click OK.

and now edit the PATH variable 

7. Select the "Path" variable. Click on "Edit…". 

8. Click on New and type "%JAVA_HOME%\bin"

9. Click OK. 

10. Click OK once more to close the environment variables window.

If a Path variable does not exist you need to create it. Use "Path" as variable name and "%JAVA_HOME%\bin" as variable value.

Add the "%JAVA_HOME%\bin" and use the "Move Up" button. 

### 2.2.2 edit the registry

1. open nodepad

2. paste the following code into the editor

```
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\JavaSoft]

[HKEY_LOCAL_MACHINE\SOFTWARE\JavaSoft\JDK]
"CurrentVersion"="1.13"

[HKEY_LOCAL_MACHINE\SOFTWARE\JavaSoft\JDK\1.13]
"JavaHome"="C:\\Program Files\\Java\\jdk-13.0.2"

[HKEY_LOCAL_MACHINE\SOFTWARE\JavaSoft\JRE]
"CurrentVersion"="1.13"

[HKEY_LOCAL_MACHINE\SOFTWARE\JavaSoft\JRE\1.13]
"RuntimeLib"="C:\\Program Files\\Java\\jdk-13.0.2\\bin\\server\\jvm.dll"
"JavaHome"="C:\\Program Files\\Java\\jdk-13.0.2"
```

4. adjust all the paths and versions according to the downloaded JDK in the previous step.

5. save the file with a .reg extension and execute it with admin rights. 

now your JDK is ready for action