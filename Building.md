# Build prerequisites

[[Instructions|BuildOpenCV4SPARCK]] on how to build openCV for SPARCK.

# Building SPARCK application 

clone this repo and follow the [[installation-instructions|Installation]] for flavor 2.

## Building for OSX

Follow the scripts numbers inside the **build/OSX** folder

0. Apply the new version and build number inside eclipse.
1. open Max
   - open Sparck.maxpat
   - Menu > File > Max Menu
   - Menu > File > Build Collective/Application..
      - press 'Open Script..' and choose **step_1_buildMaxScript.txt**
      - press 'Build'
         - choose 'Application' for File Format
         - save inside the **build/OSX/build** folder and call it **SPARCK.app**
2. edit the Info file and apply the new version and build numbers.
   
   You can double click **step_2_editInfo.command** which will open the /bundle/Info.plist file in your favorite text editor. 
   - go find **<key>CFBundleGetInfoString</key>** and update the version number.
   - same with **<key>CFBundleLongVersionString</key>** and
   - same with **<key>CFBundleShortVersionString</key>** and
   - same with **<key>CFBundleVersion</key>**

   save and close the document.
3. execute the apple script **step_3_buildFinalize.scpt**
4. codesign the new app
   
   use **step_4_codeSign.command**
5. open DropDMG
   - make sure under Preferences > Configurations > signing: the current codesigning certificate is selected
   - drag and drop the app into the app window
   - simplify the dmg file name
6. Notarize the dmg. 

   use **step_6_notarization.command** - you need to have a apple developer for this and [adjust the settings](NotarizingMaxAppliactions) accordingly  
   This will take some time (uploading to and notarizing by the apple server)
7. check the progress. 

   use **step_7_checkNotarizationStatus.command**. an email arrives once the process has been completed
8. staple the dmg. 
   
   use **step_8_staple.command**
9. zip the dmg.
10. upload the zip to the [server](https://github.com/tecartlab/SPARCK/releases).

