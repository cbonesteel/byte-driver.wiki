This page will discuss all of the objects present in the game and what they do.

# Game Object
This object is a generic game object that defines some basic transform functions such as update, rotate, set position, move, and others as well as collision detection with other objects.

# Bit Map
The bitmap class uses a csv input to map our tracks. Each index of the csv contains a value that corresponds to a list of tiles. These tiles are then rotated and placed in place to generate the track. The table of tiles can be found [here](https://github.com/cbonesteel/byte-driver/wiki/BitMap-Table).

# Camera
The camera class is a special sprite grouping. The sprites are added to the group and drawn to the screen based on the camera's position in reference to a target. This target is set on initialization.

# Car
The car class is the most essential class to the game, as it manages the car's animation, movement, rotation, and speed in order to make controlling and moving the car smooth and enjoyable for the player.