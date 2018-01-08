# How to test WorldGen
## EXE File (Recommended)
### Client
1. Download the ZIP file from here: https://drive.google.com/open?id=1mCfxqktUb4nIaanjVHGZlicmUW1s5bzv
2. Extract the ZIP file (remember to also extract the folder and not just the EXE file)
3. Run the EXE file, select graphics options and Play!
4. In the main menu choose Host and set an appropriate seed and size (it's recommended to choose a size between 5 and 10)
### Dedicated Server
1. Download the ZIP file from here: https://drive.google.com/open?id=1c2LaLESUsdocLzGSvP4JhgG2YbDd-mpH
2. Extract the ZIP file (remember to also extract the folder and not just the EXE file)
3. Edit run.bat to your likings
4. Run the server by running run.bat

## Unity Editor
1. Clone this repo
2. Open the project in Unity (version 2017.1 or later)
3. Open game scene (Assets/_Scenes/game.unity)
4. Set defines to testing (file menu -> Set Defines -> TESTING)
5. Press play
6. You can edit generation settings on the _WorldManager scene object before you press play
