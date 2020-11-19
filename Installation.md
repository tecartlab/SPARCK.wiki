There are three flavors of SPARCK:

1. The standalone app.
  This allows you to run SPARCK without any need to install any other libraries. 
2. Running the app inside Max. There is no need for a Max license. This is interesting if you want to work with the latest development.
3. The SPARCK package for creating Max patches based on SPARCK nodes. This allows to use the full power of Max in combination with SPARCK. This requires a Max8 license.

## Instructions for flavor 1.

[Releases](https://github.com/tecartlab/SPARCK/releases) exists for Windows 10 and OSX. Download the relevant zip for your operating system and follow the instructions. The Windows installer has no code certificate, you can find here a [tutorial](https://tecartlab.com/tutorials/#/lightbox&slide=2) on how to install it.

## Instructions for flavor 2. and 3.

1. Download and install [[Max|https://cycling74.com/downloads/]]
2. Install required packages: 
   
   Go to Menu > File > 'Show Package Manger' and inside the search bar (upper right corner)
   1. search for hap -> select and install it.
   2. search for spout (on windows) -> select and install it.
   3. search for  syphon (on OSX) -> select and install it.
   4. search for  Max_Worldmaking_Package  (Windows only) -> select and install it.
   5. search for  gl3  -> select and install it. (Not yet officially supported, but we get there.)
4. install the updated [max-mxj](https://github.com/tecartlab/max-mxj/releases) package. 
   
   For this you need to go to your ~/Documents/Max 8/Packages folder and unzip the current release for your operating system into it.  
5. Download and install [Java 13](https://github.com/tecartlab/max-mxj/wiki/Install-Open-JDK13). 
   * IMPORTANT: Some of Sparck's java externals/dependencies are compiled with Java13. A consequence is you need to have Java13 installed on your machine, which is the reason you need the updated max-mxj package installed, which overrides Max8 internal mxj package which can only deal with Java8. 
   * On Windows the installation of openJDK13+ also requires editing the registry. Check out the ReadMe of [max-mxj](https://github.com/tecartlab/max-mxj) for detailed instructions.
6. Installing the [SPARCK package](https://github.com/tecartlab/SPARCK/releases). For this you need to go to your ~/Documents/Max 8/Packages and unzip the current release for your operating system.

   Alternatively you can clone this repository and symlink it to the Max8 package folder. This way you can stay up to date with the development. 

   * For OSX this is simple, just create an alias of the 'sparck' folder inside your git SPARCK repo and drop it in  your ~/Documents/Max 8/Packages folder.

   * For Windows you need open a 'cmd' window and enter

   ```
   mklink /J "C:\Users\<your username>\Documents\Max 8\Packages\sparck" "C:\<your path to this repository>\sparck"
   ```

7. Retart Max and then go to Menu > File > Show Package Manger and search for the SPARCK package and launch it.