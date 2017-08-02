Installing UI in Oblivion is a huge PITA. I know. I've done it so many times I can now do it with my eyes closed but its never been easy. So this guide is going to walk you through, step by step, with some advice on troubleshooting, how to install UI mods in Oblivion (including this one!)

# Getting Started
## The Tools
Manual installation does need a few tools.
- [Wrye Bash](http://www.nexusmods.com/oblivion/mods/22368/?)
- [7 Zip](http://www.7-zip.org/)

There's nothing fancy about installing these guys. For Wrye Bash, if you're unfamiliar with it, just make sure it gets installed in the Oblivion root directory (where Oblivion.exe is - Wrye is contained in a folder called 'Mopy'). This should be the default setting so really - nothing complicated needed on your end! The version you want to download on the site will be the version marked with 'Installer' - i.e. not 'Python Source' or 'Standalone'

For 7-zip, you can install this to whatever directory you would like. If you want to use the bat script contained in this mod (if you're going to clone this repo to make sure you have the bleeding-edge, possibly bugged version of this mod) then make sure 7-zip gets installed in Program Files or at least know how to edit batch files.

## The UI's
I've made the installation of the two main UI configurations *absolutely trivial*. Now, you can download just one file from one location and be able to quickly and easily install and use both DarN and Dark DarN. This is as easy as your UI installation gets folks. No more fuddling with Oblivion.ini [Fonts] section, no more weird and unexpected UI behaviors - just download the 'UI All In One Installer' from the Optional Files section on my UICO mod page [here](http://www.nexusmods.com/oblivion/mods/46292/?).

### Installing DarN or Dark DarN
1. Once you've obtained the UI_AIO.zip archive from my mod page, launch Wrye Bash. With Wrye Bash open, open a File Explorer to the directory where you've downloaded UI_AIO.zip to (be default this would be %USERPROFILE%/Downloads/). Now in Wrye Bash, activate the Installers tab and wait for the refresh to finish. Once the Installers tab is active, drag the UI_AIO.zip file from its source directory into the white listing region of Wrye Bash.
2. You may be prompted from Wrye Bash if you want to Move, Copy, or Cancel the operation. We'll proceed as if you clicked Move or Copy.
3. Now that UI_AIO.zip is listed in your BAIN packages in Wrye Bash, right click the file in the list. A context menu will appear with all kinds of options. You can read about these options yourself if you're not already familiar - Wrye Bash is a powerful tool! For now though, we're only concerned with one option - 'Wizard'. Select 'Wizard' from the context menu and a GUI should appear before you with information on the installation procedure. *READ THROUGH THIS INFORMATION!* Of particular note is that if you uninstall this mod later and have INI Tweaks active from this mod (which you will), you'll need to delete those tweaks from the INI Edits tab in Wrye Bash. You'll find the tweak in the list with the name of the archive (nominally UI_AIO.zip). Once you've deleted the tweak, you'll need to reapply any tweaks that were overwritten by the tweak you just deleted (normally this would be the 'Fonts ~Default' tweak and 'Intro Movies ~Normal').
4. Press 'Next' after you've read through the Installer notes. The next page will prompt which UI scheme you want to use. Select your preference: either DarN or Dark DarN. Then click 'Next'.
5. The next page lists various menu options for both of these UI schemes. 
- New Inventory: I highly recommend against checking this option if you want to have an inventory that functions normally. Using the New Inventory will let scrolling proceed past the shown list in the inventory menu - its awkward. Instead, the new inventory is meant to be used exclusively with the Grid option turned on. Its a cool feature but it doesn't work well for controllers.
- No Quest Added Popup: If you prefer your quest added events to be a little less obtrusive you can select this option. It effectively gets rid of the dialog menu that pops up informing you of next quest stages or new quests. Instead, you'll have to resort to your journal for getting the status of quests.
- KCAS Levelup Menu: I don't use KCAS myself but this level up menu would be used to supplement the KCAS mod with a levelup menu that looks good for a DarN UI scheme. I haven't used this myself so feel to provide feedback!
- Customize Loading Screens:
Checking this will prompt additional GUI pages that will walk you through choosing DarN UI compatible loading screens like Trollf or Atmospheric loading screen replacers.
- Customize Main Menu:
Checking this will prompt additional GUI pages that will walk you through choosing Main Menu replacement options like lighter colored main menu font for dark background map loop.bik movies, or Oblivion loading logos, etc. Selecting to Disable Intro Movies in the panel for this option will set up an INI tweak that works the same as opening your Oblivion.ini and setting [General]SIntroMovie= - only now, you don't have to mess with your ini!
6. Large or Regular Font Size: This page prompts for which size font the DarN schemes use. I like larger fonts on my high res display, but obviously you should pick your preference!
7. Select a custom font: This panel is effectively the INI setting that goes under [Fonts]SFontFile_1=xxx.fnt. It will automatically pull in the appropriate font file of your preference and make the ini setting for you; again, you don't need to even touch your ini file with this method!
8. The Finish page gives an overview for you to make sure the correct sub-packages are selected and that the correct INI Tweaks are added (Select Oblivion.ini in the Ini Tweaks: panel)
9. That's it! Check the 'Apply these selections' checkbox towards the bottom right of the window and click 'Finish'! Wrye Bash will handle moving all the files for you along with making the correct INI edits so you don't even have to touch your ini file anymore!

And with that, DarN UI or Dark DarN have been completely installed. You could go on your way right now without installing UICO and just have those entire UI mods installed and ready to use. Sweet, huh!?

### UICO
- [UICO](http://www.nexusmods.com/oblivion/mods/46292/?)
Download this mod from the Nexus page (unless you want to git clone it somewhere - this guide is not meant to be a guide to how to use git). There is only 1 version of this mod.
