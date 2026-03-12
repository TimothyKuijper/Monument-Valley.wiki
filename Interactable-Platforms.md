# Basics

Interactable platforms allow the player to move platforms around the level. These can either rotate or be dragged along a path. Every type of moving platform inherits from a baseclass called [MovingPlatform](https://github.com/TimothyKuijper/Monument-Valley/blob/c990a475b0e65102d49a3e7c2c884223c06eed35/Assets/Scripts/Environment/MovingPlatforms/MovingPlatform.cs). A type of MovingPlatform can also be moved by dragging by adding an object derived by [PlatformInteractable](https://github.com/TimothyKuijper/Monument-Valley/blob/c990a475b0e65102d49a3e7c2c884223c06eed35/Assets/Scripts/Environment/MovingPlatforms/PlatformInteractable.cs) as a child. 

It's Important to note that this interactable can only be put as a child of the appropriate moving platform. The reasoning behind using inheritence between types of moving platforms and interactables is to avoid repeated behaviours between these types.

_In the scenetree it will look like this_

<img width="132" height="142" alt="SceneTree for a MovingPlatform" src="https://github.com/user-attachments/assets/0fab09b4-9870-40bf-8535-04f4c65d1053" />
 
# PathPlatforms

## The Platform

<img width="514" height="470" alt="image" src="https://github.com/user-attachments/assets/ce0661cb-82cc-4d2b-8cf7-6e5de64fb6ed" />

When you create a new [PathPlatform](url), you'll be shown these options.


## Grabbers

-