# Installation
## From Oblivion Nexus
- [See the mod page at the Oblivion Nexus](http://www.nexusmods.com/oblivion/mods/46292/?)

# Setting Up
### Controller Emulation Software
- Use this in conjunction with an Xbox/XInput controller emulation program (this will be compatible with any application so long as you map the arrow keys to some easily accessible controller feature)
- I used to use Pinnacle Gaming Profiler but I've had great success recently with Steam's Controller Configuration 

### Button Mapping
- **Navigation/Arrow Keys**: Map arrow keys to easily accessible controls on your controller. Recommended practice is to map them to the left joystick. This setup is most similar to the 360-style Oblivion controls but due to the nature of analog joysticks can make for unpredictable navigation. Henceforth, any reference to the arrow keys will imply the use of the corresponding mapped controls if using a controller.
- **Grabbing/Shift**: Assign the [Left Shift] keyboard key to a controller button that is easy to access. It will be used a lot! Recommended practice is to set it as the Grab command in-game and map the grab command to the LB button on the Xbox controller - this is how it is on the 360 version as well. Henceforth, any reference to the [Shift] key will mean the [Left Shift] key and imply the use of the corresponding mapped control if using a controller.
- **Selecting/Enter**: Assign the [Enter] keyboard key to your controller's "A" button or equivalent. It will be used to make selections, equip items, drop items, select menu options, etc. Henceforth, any reference to the [Enter] key will imply the use of the corresponding mapped control if using a controller.
- **Menu/Tab**: Map the "Tab" key to the "B" button (or equivalent) on your controller. It will be used often for getting out of menus like the Container, Barter, etc., and will therefore be similar to the console version. Henceforth, any reference to the [Tab] key will imply the use of the corresponding mapped control if using a controller.

# Using
### General
- When using a UI element of the game (your inventory, containers, alchemy menus, options menus, etc.) simply navigate to the option/control you want by directing the active option with the arrow keys on your keyboard or the corresponding control on your controller.
- Do not attempt to use the mouse while navigating with the arrow keys - you will lose your place in whatever menu you're at and may end up selecting something you didn't mean to! Which is to say: keep your hand off the right joystick if you're using a controller (and if you map the mouse to the right joystick) or move your right hand from your mouse to the arrow keys on the keyboard so you don't accidentally scoot your mouse!
- The design philosophy tries to ensure spatial intuition when it comes to navigation of the UI - if the button to activate is to the right of the current active button then press the right-arrow key to get there, etc.

### Inventory
- **Dropping**: In the inventory screen, navigate to an item (by using the arrow keys) and drop it by holding down [Shift] and pressing the [Enter] key.

### Containers/Buying
- **Switching Containers**: Switch between containers using the [Shift] key and then press the direction of the container desired using the respective arrow key.
- **Haggle/Take All**: The 'Haggle' and 'Take All' buttons have been set as default when the menu is opened as well as having been moved to the right and left of the 'Exit' button, respectively. Otherwise they are accessed by navigating to the bottom of the container list to the 'Exit' button, and pressing the [Left] or [Right] arrow key.
- **Small bug**: There is a small bug when it comes to highlighting the buttons when the active navigation element is actually the container list. I'm looking into it but I suspect this is something that can't be fixed. You'll just have to pay close attention to what your active element actually is.
- **Quick Exit**: The default controls in Oblivion allow quickly exiting the Container Menu by pressing the [Tab] key; you don't need to navigate to the 'Exit' button to exit the menu every time.

### Saving/Loading/Deleting
- **Delete Saves**: Delete saves by navigating to their slot and holding [Shift] and pressing the [Enter] key.

### Stats/Character Screen
- **Cycle Through Tabs**: Cycle through the Journal/Inventory/Magic/Stats system by holding down [Shift] and pressing the respective arrow key direction of the menu desired.

### Dialog
- **Navigate Dialog Options**: Navigate the dialog options using the arrow keys ([Up] and [Down] arrows).
- **Navigate Dialog Buttons**: Access the Dialog Buttons by navigating to the end of the dialog options and pressing the [Down] arrow key - this will navigate to the 'Persuasion' Dialog Button. From here, use the [Left] and [Right] arrow key to scroll through the buttons available.
- **Quick Dialog Exit**: Quickly navigate to the 'Quit' dialog button from any dialog option by pressing the [Right] arrow key

### Persuasion
- **Quick-Select Options**: Quickly select persuasion options like "Rotate", "Done", and "Bribe" by using the corresponding arrow key direction of the respective position of the option you want to use. e.g. the "Bribe" option is situated in the utmost location - to quickly use it just press the [Up] arrow key.
- **Persuading**: Using the persuasion wheel works the same way as it does in vanilla Oblivion; use the mouse to set the cursor in 'Coerce', 'Joke', etc. and then click to register that block.

## Building From Source
- There really isn't anything to "build" but forking the repository as a means to maintain the most up-to-date features allows for easy packaging of the mod for install via a mod manager.
- To pacakage the relevant files in the forked repository, there is a zipfiles.bat file located in the project directory. Running this batch script requires 7-zip and you may have to point it to the correct directory of your 7-zip if its outside Program Files (x86) directory.
- Run the batch file to archive all of the relevant folders and files necessary for a FOMOD install.
- Once the archive file is prepared the install procedure can proceed as outlined in the Install directions above.