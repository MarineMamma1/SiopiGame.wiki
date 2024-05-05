# Mechanics #
### Character Mechanics ###
Player Controller
The player controller uses a 2D capsule collider and a 2D rigidbody with frozen rotation for 2D physics interactions. The player controller script manages the movement, jumping, gliding and proper moving platform behaviours.
Further notes on

-Jumping : The player should be able to adjust their jump height based on how long they hold jump.

-Platforms : Added work is needed to be done on platforms as the player wont naturally “stick” to them

### Interactables ###

-Door:  One of the main mechanic objects interacted with by singing a low pitch. Upon doing so fades the door out and disables its physical collider for a short time.

-Platform: The second main mechanic object that’s interacted with by singing a high pitch. This activates the platform making it follow a customizable route and then back to where it started.

-Red Squares and Final Door: While playing through the map players will eventually find four red squares which disappear when touched and are collected by the player. Once the player has all four the door to the finishing room / boss room will open up.

-Gramophone : This interactable is activated when the player moves past or stands in front of the object. It will then reveal some text for the player to read. This will be used for teaching the player the game.


### Enemy Mechanics ###
The player will have to face off against two enemies and a boss.

-The first enemy is a rat that will move side to side, bouncing off ledges and walls and if it touches a player they will take a small amount of damage.

-The second is a chimney sweeper who will be in an idle state and run to the player when they spot them and use a swing attack after a short delay and do high damage.

-The mime a boss fight that will showcase the boss character itself, but also will have more simple versions of specific mechanics that will be used in the final version of the game to defeat the boss. Such as moving platforms to avoid projectiles or get in position to hit a weak point.

# Menus #
- The game will feature a simple menu system that lets the player start the game, pause, restart and quit the game. This is controlled by a game manager that is also responsible for controlling the UI.


# Unity Checklist #
Blah Blah Blah


# Asset List #
Blah Blah Blah
