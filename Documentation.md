**1. What is KSmoothDock**

KSmoothDock is a cool desktop panel with parabolic zooming effect for KDE desktop, written in C++.

Past versions (1.x, 2.x, 3.x, 4.x) were written for KDE 3 and supports launchers, pager, tasks and clock.

The current version (5.x) is a major rewrite for KDE Plasma 5. It depends on Qt 5 and KDE Frameworks 5. Currently the panel supports launchers and pager, but more features will be considered. Please see [Issues](https://github.com/dangvd/ksmoothdock/issues) for more details.

**2. How to build/install from source code**

First, make sure you have Qt 5 and KDE Frameworks 5 development packages installed.

To build, extract the ksmoothdock-5.1.tar.gz file, then, from within the extracted ksmoothdock-5.1 directory, run:  
`$ cmake src`  
`$ make`  

You can now start the program by running the ksmoothdock binary created in that directory, i.e.:  
`$ ./ksmoothdock`  

You can also install the program by running:  
`$ sudo make install`  

After this installation (which basically copies the binary from ksmoothdock-5.1 directory to the BIN directory e.g. /usr/local/bin), you can run this command from any directory to start the program:  
`$ ksmoothdock`  

**3. Initial set-up**

When KSmoothDock runs for the first time, a welcome dialog will be displayed. Select the initial panel position to start.

**4. Edit the launchers**

KSmoothDock initially creates a set of default launchers. To edit them, right click on the KSmoothDock panel and select "Edit Launchers". The set of launchers will then be opened in the Dolphin file manager. They are just standard Link-to-Application files (.desktop files) and you can add, drag-drop in new ones or edit them in Dolphin to change the icon, name and command. There's a special internal command for the Show Desktop item: SHOW_DESKTOP.

To reflect the changes, right click on the KSmoothDock panel and select "Reload".

**5. Set the panel position on the screen**

To set the panel position, right click on the panel and select "Position".

**6. Settings**

To edit the settings, right click on the panel and select "Settings". A config dialog will be displayed and you can change various settings such as minimum/maximum icon size, background color etc.

**7. Pager**

To enable the pager, right click on the panel and select "Extra Components" then "Pager".

Pager features:
* Can be turned on/off pager from KSmoothDock's context menu
* Clicking on a desktop icon switches to that virtual desktop, or, if it's already the current desktop, shows/hides the desktop
* Can set different wallpapers for each desktop (this requires Plasma desktop widgets to stay unlocked)
* If individual wallpapers are set, the icons will be the mini version of the wallpapers

**8. Set different wallpapers for each desktop**

Right click on a desktop icon on the pager, and select "Set Wallpaper For Desktop X" and choose the image for the wallpaper. Note that this requires Plasma desktop widgets to stay unlocked.