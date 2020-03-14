There are three flavors of SPARCK:

1. The standalone app.
  This allows you to run SPARCK without any need to install any other libraries. 
2. Running the app inside Max. You need [[Max|https://cycling74.com/downloads/]] and the SPARCK [[package|https://github.com/tecartlab/SPARCK/releases]], but there is no need for a Max license. 
3. The SPARCK [[package|https://github.com/tecartlab/SPARCK/releases]] for creating Max patches based on SPARCK nodes. This allows to use the full power of Max in combination with SPARCK. This requires a Max8 license.

## Instructions for 1.

[Releases](https://github.com/tecartlab/SPARCK/releases) exists for Windows 10 and OSX. Download the relevant zip for your operating system and follow the instructions. The Windows installer has no code certificate, you can find here a [tutorial](https://tecartlab.com/tutorials/#/lightbox&slide=2) on how to install it.

## Instructions for 2. and 3.

1. Download and install [[Max|https://cycling74.com/downloads/]]
2. Install required packages
   1. Go to Menu > File > Show Package Manger
     Inside the search bar (upper right corner)
   2. search for hap -> select and install it.
   3. search for spout (on windows) -> select and install it.
   4. search for  syphon (on OSX) -> select and install it.
   5. search for  Max_Worldmaking_Package  (Windows only) -> select and install it.
4. Download and install [Java 13](https://jdk.java.net/). 
   * IMPORTANT: Some of Sparck's java externals/dependencies are compiled with Java13. A consequence is you need to hava Java13 installed on your machine, which also means you need MXJ max package installed, which overrides Max8 internal mxj package that can only deal with Java 8. 
   * On windows the installation of openJDK13 also requires editing the registry:
Make sure the following registry entries are set:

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

you can copy-paste this lines into a notepad and save the file with a .reg extension and execute it. just make sure all the references are accurate, otherwise mxj will not find the jvm.

5. install the updated [max-mxj](https://github.com/tecartlab/max-mxj/releases) package. For this you need to go to your ~/Documents/Max 8/Packages and unzip the current release for your operating system.


For flavor 2. and 3. you can also clone this repository and symlink it to the Max8 package folder. This way you can stay up to date with the development. 