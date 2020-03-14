# Build prerequisites

[[Instructions|BuildOpenCV4SPARCK]] on how to build openCV for SPARCK.

# Building SPARCK application 

clone this repo and follow the [[installation-instructions|Installation]] for flavor 2.

## Building for OSX

Follow the scripts numbers inside the **build/OSX** folder

0. Apply the new version and build number inside eclipse.
1. first open Max
   - open Sparck.maxpat
   - Menu > File > Max Menu
   - Menu > File > Build Collective/Application..
      - press 'Open Script..' and choose 'step_1_buildMaxScript.txt'
      - press 'Build'
         - choose 'Application' for File Format
         - save inside the **build/OSX/build** folder and call it **SPARCK.app**
2. edit the Info file and apply the new version and build numbers.
3. execute the apple script buildFinalize
4. codesign the new app
5. open DropDMG
  - make sure under Preferences > Configurations > signing: the current codesigning certificate is selected
  - drag and drop the app into the app window
  - simplify the dmg file name
6. notarize the dmg this will take some time (uploading to and notarizing by the apple server)
7. check the progress. an email arrives once the process has been completed
8. staple the dmg
9. zip the dmg.
10. upload the zip to the server.

