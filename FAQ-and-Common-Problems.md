##The game immediately exits to the launcher
There are a few things that can cause this:

1. The device does not have proper support for OpenGL ES 1.1. There's not much you can do about this apart from trying on a different device.
2. The application cannot locate files that it needs to load. Make sure that you have followed the instructions to install and configure the application entirely and then try again.
3. There is an error in the configuration file. You should check that the resolution set does not exceed the resolution of your device.

## How do I scroll around the map?
Drag with two fingers.

## How do I rotate an object?
Tap the screen with two fingers. It's usually easier to keep one finger pressed to move the object and then tap with your second finger to rotate

## How do I pick up an object?
Press the object with two fingers. You might find it easier to touch the object with your first finger whilst tapping the screen with your second.

## It's too slow. What can I do to speed it up?
You can try increasing the game speed, or play with a smaller resolution.

## Everything's too small! Can I make the UI bigger?
If you have a device with a large screen resolution, you can try specifying a smaller resolution in the configuration file. It will stretch to fill the whole screen resulting in a bigger UI.

## Not everything fits on the screen
You have probably specified a resolution that is less than 640x480 in your configuration file, or your device does not have a resolution of at least 640x480.

## I get an error whilst trying to save or load
You do not have read/write access to the location you have specified for your saved games. Try another.