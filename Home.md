# What is This?
This project is an attempt to make the UI in Oblivion more intuitive and controller-friendly. Using the vanilla UI and the two most popular large-UI overhauls, DarNified UI (base DarN) and DarkUI'd DarN (Dark DarN), this project adjusts the xml files governing the menus and adjusts the <x-button> tag references in them to allow for navigation using the arrow keys. To help support controller navigation, these arrow keys can then be mapped to controls on a controller; e.g. have them mapped to the D-Pad on the Xbox One controller.

Requirement on the use of arrow keys is born out of the nature and necessity inherent in the xml files and the engine's handling of those files. There is an article on the mod page at the Oblivion Nexus written by Thinker that explains **why** control is limited to the arrow keys and how to implement the arrow key tags into UI menus/elements. The UESP.net page also has an article that has been instrumental in making the PC version of Oblivion more controller friendly. There is a reference and link to these articles in the "Technical Information and Background" section below.

The menus adjusted will be listed on this GitHub where there is a page dedicated to each UI system: vanilla, Dark DarN, and Base DarN. The files that have been completed there are listed in bold-typeface. Care has been taken to make sure only menus that are meant for interaction are adjusted. As such, there will be no adjustments to HUD-interfaces so that users can use mods like HUD Status Bars with maximum compatibility. In addition, an agnostic approach is taken as to where specific arrow keys are mapped, as the user should be able to define such mappings themselves in whatever controller profiling scheme they use.

# Status
**New Paradigm!**

Attempting to build this project with every UI file already included and going back and forth testing between each UI...its not efficient at all. Instead, the new paradigm will be having all of the UI's installed on my local Oblivion (vanilla, base DarN, dark DarN) and not fussing with the raw files used for these installations.

Instead, the approach will change to having a full copy of each of the custom UI's (and vanilla from a .bsa extraction) and editing the manually-downloaded files and including them whenever it is deemed that something needs included.
- With a working release out, its now time to delve into each different UI and their branches and continue editing the xml files to be more controller-friendly and spatially intuitive

# Priority List
1. Dialog Menu: tapping the [Up] arrow key selects whatever the current option is; this leads to a lot of accidental selections and needs to be fixed before the next release
2. System Menus: wrap up the system menus just so they can get knocked out early; they're simple and quick to edit and the sooner they're done, the more fleshed out this project will be
3. Container Menu: Needs to follow the same protocol as the Inventory Menu, but care needs to be taken in how to handle navigating to buttons like 'Haggle', 'Take All', and 'Exit'. In all likelihood, 'Exit' will be ignored because exiting a container menu only requires pressing the [Tab] key
4. Barter/Sleep/Wait Menus: these menus are simple to adjust and are used often so their lack of being optimized is felt all the time
5. Persuasion Menu: this menu is relatively simple to understand and apply a spatially intuitive navigation to. It may also warrant implementing a 1-button-press method to quickly use options like "Bribe" and "Exit"
6. Book/Scroll Menus: relatively easy to optimize and very nice to have as these menus are utilized often
7. Character Generation Menus: easy to optimize and test to make sure they are intuitive to navigate
8. Repair Menu: Utilized often and relatively easy to optimize
9. TODO

# Todo
- Finish rebuilding all of the xml files for each UI
- ~~Create a FOMOD installer to simplify install/uninstall process~~
- ~~Have FOMOD installer also handle if the user has installed the classic inventory or alternate level-up menu from the DarN custom UI~~

# Install
- [See the mod page at the Oblivion Nexus](http://www.nexusmods.com/oblivion/mods/46292/?)
- [Or go to the installation page here on GitHub](https://github.com/nathanblair/OblivionControllerCompatibility/wiki/Instructions)

# Contributing
I'm welcoming to anyone who would like to contribute. I'm by no means an expert in XML and there's a lot of files to keep track of and lots of custom UI systems in Oblivion that could be integrated. If you would like to contribute, add or fork this repository, make whatever changes you would like, and send a pull request.
If you would like to be an official contributor, send me an e-mail: engineer.nblair@gmail.com

# Technical Information and Background
I've written up a pretty expansive article on this mod's page at the Oblivion Nexus [here](http://www.nexusmods.com/oblivion/articles/44197/?). Check it out if you'd like to know more about how Oblivion works with controller interaction for UI.

For a good resource on Oblivion controls and shortcuts for the keyboard, see my favorite source for all things Elder Scrolls: [The Unofficial Elder Scrolls Pages](http://en.uesp.net/wiki/Main_Page). The article on the Oblivion controls is [here](http://www.uesp.net/wiki/Oblivion:Controls).
