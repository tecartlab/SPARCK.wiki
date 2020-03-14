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
3. install the updated (max-mxj)[https://github.com/tecartlab/max-mxj] package. For this you need to go to your ~/Documents/Max 8/Packages and unzip the release for your operating system.

For flavor 2. and 3. you can also clone this repository and symlink it to the Max8 package folder. This way you can stay up to date with the development. 