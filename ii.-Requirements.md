The system has two applications - the GUI and the Command Line.

Requirements are as follows (as given in the overview for the class):

# Software Requirements

#Video Control
- Display live video feed
- Identify targets in the video feed

#Targets
- Display list of targets
- Read target files with coordinates
- Display total number of enemies left to destroy
- Display number of missiles remaining to fire

#Missile Control
- Fire missiles via a button
- Move the missile turret up, down, left and right
- Display "Reload" button that resets missile count

#Game Mode Operation
- Operate in two modes (manual and automatic)
- "Start" button initiates game
- "Stop" button kills automatic mode operation
- Live Tweet messages during game
- Load games from a game server or directory
- Track total time of each game

#Game Server Communication
- Communicate via a 3rd party assembly to download game data, etc.
- Communicate to tell when a target has been destroyed
- Report name to game server
- Tell game server to start a new game

#Plug-ins
- Load plug-ins using the SadSdk

#Configuration Management
- Host source code on github

#System Requirements
- Microsoft Windows 7 32bit
- Written in C# via .net framework 4.5.1
- GUI must be written using WPF

#External Hardware Requirements
- Dream Cheeky Thunder Missile Launcher with four foam ballistic missiles
- Web camera
- Recommended: target kit including a raspberry pi