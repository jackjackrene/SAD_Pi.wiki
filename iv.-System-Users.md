#GameServer

The GameServer runs on on the RasberryPi and will provide target coordinates and friend or foe identification in a file. It will register when a hit occurs, and will then provide this information to the GameClients. In order to communicate with the GameClients, the GameServer will ne to set up a TCP/IP connection.

#GameClient

The GameClient uses an algorithm to orientate the missile launcher in order to hit a target. To do this, it will communicate with the game server in order to pull (x,y) coordinates from the RasberryPi. It will utilize a camera system to identify friend or foe targets, for when the target files read from the GameClient are incorrectly formatted. The GameClient will keep track of how many missiles are left to fire, as well as calculate the score.

#Operator

The Operator will load the missiles into the missile launcher system, position the missile launcher system so that it is at the origin position, and manually control the system for manual aiming and firing. In addition, the Operator will have to select a game type from a list of available games, initiate a connection with the GameClient, and toggle various windows.