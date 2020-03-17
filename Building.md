# Build prerequisites

   - [[Instructions|BuildOpenCV4SPARCK]] on how to build openCV for SPARCK.
   - [[Setting Up Eclipse for SPARCK|Setting Up Eclipse for SPARCK]] to compile the java externals.

# Building SPARCK application 

clone this repo and follow the [[installation-instructions|Installation]] for flavor 2.

Notice: This repo is using git LFS: https://www.atlassian.com/git/tutorials/git-lfs#installing-git-lfs

## Building for OSX

Follow the scripts numbers inside the **build/OSX** folder

0. Apply the new version and build number inside Eclipse.
   - navigate to src > com > tecartlab > sparck > misc > Versioner
   - change:
      - the BUILD_NUMBER
      - the VERSION
      - the BUILD_YEAR, BUILD_MONTH, BUILD_DAY
   - Build new sparck.jar by pressing the 'Build All' - icon in the top toolbar.
1. Execute **step_01_buildMaxExportScript.scpt**. 

   This will create the **step_02_ maxScriptForExport.txt** you will need for the next step
2. Export SPARCK from Max. For this you need a Max License.
   - open Max
   - open Sparck.maxpat
   - Menu > File > Max Menu
   - Menu > File > Build Collective/Application..
      - press 'Open Script..' and choose **step_02_ maxScriptForExport.txt**
      - press 'Build'
         - choose 'Application' for File Format
         - save inside the **build/OSX/build** folder and call it **SPARCK.app**
3. edit the Info file and apply the new version and build numbers.
   
   You can double click **step_03_editInfo.command** which will open the /bundle/Info.plist file in your favorite text editor. 
   - go find **<key>CFBundleGetInfoString</key>** and update the version number.
   - same with **<key>CFBundleLongVersionString</key>** and
   - same with **<key>CFBundleShortVersionString</key>** and
   - same with **<key>CFBundleVersion</key>**

   save and close the document.
4. finalize the SPARCK app by executing the apple script **step_04_buildFinalize.scpt**.

   This will create a fully functional SPARCK app. Only the embedded JRE is missing.

5. add the embedded JRE

   This step requires Java 13 installed. 
   - load the script **step_05_addEmbeddedJRE.scpt**
   - check if the path to the JDK is correct.
   - Run the script and a slimmed down JRE is created and embedded inside the application

6. Test the app first before continuing.

7. codesign the new app
   - you need to have node installed for this. Use [Homebrew](https://brew.sh/) -> ```brew install node```
   - run **step_07_codeSign.command** to execute the **step_07_codeSign.js** script.

8. open DropDMG
   - make sure under Preferences > Configurations > signing: the current codesigning certificate is selected
   - drag and drop the app into the app window
   - simplify the dmg file name

9. Notarize the dmg.

   use **step_09_notarization.command** 
   - you need to have a apple developer for this and [adjust the settings](NotarizingMaxAppliactions) accordingly
   - you might have to update to the latest XCode (10 upwards supports this)
   - you might have to enter 'sudo xcode-select -s /Applications/Xcode.app' inside the terminal if you encounter a 'xcrun: error: unable to find utility "altool"' error.
   - This will take some time (uploading to and notarizing by the apple server)  

10. check the progress.

   - use **step_10_checkNotarizationStatus.command**. an email arrives once the process has been completed
   - use 'xcrun altool --notarization-info notorization_uuid -u 'concept@maybites.ch' -p "@keychain:AD_PASSWORD"' to get more info if the notarization failed. (replace notorization_uuid with the uuid the status command returns.)

11. staple the dmg.

   use **step_11_staple.command**

12. zip the dmg.
13. upload the zip to the [server](https://github.com/tecartlab/SPARCK/releases).

# Building for WINDOWS

Follow the scripts numbers:

0. Apply the new version and build number inside eclipse.
1. Export SPARCK from Max.
   - open Max
   - open Sparck.maxpat
   - Menu > File > Max Menu
   - Menu > File > Build Collective/Application..
      - press 'Open Script..' and choose **step_1_buildMaxScript.txt**
      - press 'Build'
         - choose 'Application' for File Format
         - save inside the **build/WIN/build** folder and call it **SPARCK.exe**
2. build the JRE

   This step requires Java 13 installed. Run the script **step_2_buildJRE.bat** and a slimmed down JRE is created 

3. Finalize the building of the SPARCK app

   execute **step_3_buildFinalize.bat**  
   This will create a fully functional SPARCK app.  

Test the app first before continuing.

4. edit the executables properties
   - start RecourceHacker http://www.angusj.com/resourcehacker/
   - load SPARCK.exe
   - go to Version Info -> 1 : 1033
   - edit the app infos
   - Compile script (green arrow)
   - save
5. create the installer
   - run the inno script