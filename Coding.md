# Coding Standards # 

Pascal case for classes, methods, functions and namespaces. Capitalize each word E.g.

-OnSing()

Camel case for variable names. Capitalize everything after the first word E.g.

-bool isSinging = false;

# Controls #
As the controls are handled by the new Unity Input System package the player is able to use keyboard and mouse or controller.

Left Right Move: A and D, left or right, on left thumbstick (and DPAD) (Xbox)

Fire: Left Click or Right Trigger (Xbox)

Hum / Hum Selection: Hold H and cycle with mouse or X and cycle with right thumbstick (Xbox)

Jump: Space or A (Xbox)

Menu: ESC or Start (Xbox)

# Mechanics #
### Character Mechanics ###
Player Controller
The player controller uses a 2D capsule collider and a 2D rigidbody with frozen rotation for 2D physics interactions. The player controller script manages the movement, jumping, gliding and proper moving platform behaviours.
Further notes on
-Gliding : is done by the player holding jump while in the air.

-Jumping : The player should be able to adjust their jump height based on how long they hold jump.

Attached to the character controller is the humming game object.

-To hum the player can hold down their ‘Hum’ key (H) and which triggers a humming noise from the player character. While this is happening, the player can move their mouse or controller joystick to alter the pitch based on the direction they’re holding. 

-Other objects react would then react to the humming if it’s at a certain pitch.

-There are currently two interactions. The first is activating moving platforms, the second is temporarily opening doors. A third interaction is still being planned.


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

### Menus ###
- The game will feature a simple menu system that lets the player start the game, pause, restart and quit the game. This is controlled by a game manager that is also responsible for controlling the UI.

# Issue Tracking # 
**Bug Description**

Provide a clear and concise description of the issue.

**Affected Version**
- Which version/build of the game exhibited this issue? (Ensure your builds are labeled clearly, possibly by the executable name.)

**Steps to Reproduce**
Follow these steps to reproduce the issue:
1. Navigate to '...'
2. Click on '...'
3. Scroll to '...'
4. Observe the error

**Expected Outcome**
Describe what you anticipated happening.

**Screenshots**
If relevant, include screenshots to further illustrate the issue.

**System Information**
- Operating System: [e.g., Windows 10, macOS Big Sur]

**Additional Details**
Include any other details or context regarding the problem here.
# Unity Checklist #

- Tutorial text object in menu
- Tweak footstep loudness
- Fix groundcheck, switch to raycast
- Fix door and platform logic - player has to shimmy around it for it to work
- Implement BG asset.
- try some different input methods for humming and pitch change
- To to fix character stickiness
- Bring safteyBranch to mainBranch


