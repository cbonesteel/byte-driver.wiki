The utilities folder defines classes and parameters that we use throughout our program. These are detailed below.

# Enums

## Game State
Defines if the game is running or not running for switching between menu and game operations. Will be NONE if menu is in use, RUNNING otherwise.

### States
* NONE = 0
* RUNNING = 1

## Menu State
Defines which menu the game is currently on. This facilities switching between the menus and interacting with different buttons. This will be set to NONE if the game is running.

### States
* NONE = 0
* MAIN_MENU = 1
* TRACK_SELECT = 2
* MULTIPLAYER = 3
* END_GAME = 4

## Track Select
Used to define which track should be rendered and configured during game initialization. Will be NONE while in the menu.

### States
* NONE = 0
* AUSTRIA = 1
* SUGMONA = 2

# Other

## Events
Events are used for two things, menu management and game management. These are simply values that can be passed into the event queue to be handled during the next frame. Each grouping of events has an offset to allow room for scaling in other groups.

### Event Definitions

#--- MENU EVENTS ---#
* MENU_BASE = USEREVENT + 0
* MAIN_MENU = MENU_BASE + 1
* SINGLEPLAYER_MENU = MENU_BASE + 2
* MULTIPLATER_MENU = MENU_BASE + 3

#--- GAME EVENTS ---#
* GAME_BASE = USEREVENT + 100
* START_SINGLEPLAYER = GAME_BASE + 1
* FINISHED = GAME_BASE + 2

## Sprite Sheet
The sprite sheet allows the import and use of many sprites very quickly. Each function helps parse through an image to extract sprites, then allowing the developer to single out a sprite and use it from the sheet.

### Use
Initialize the sprite sheet with a filename of the sprite sheet you wish to use. Then use load_stripe() to load each row of sprites in the image. image_at() can then be used to grab a single image while images_at() gets an array.
