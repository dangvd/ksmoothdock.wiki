**1. What is KSmoothDock**

KSmoothDock is a cool desktop panel with parabolic zooming effect for KDE Plasma 5. While visually it is inspired by Mac OS X's Dock, it aims to follow the traditional Linux model of desktop panel with application menu, launchers, pager, taskbar and system tray. Currently KSmoothDock only supports launchers and pager, and is meant to use in conjunction with a Plasma 5 panel that provides application menu, taskbar and system tray.

KSmoothDock is written in C++ and depends on Qt 5 and KDE Frameworks 5.

Historical note: Past versions (1.x, 2.x, 3.x, 4.x) were written for KDE 3 desktop.

**2. How to build/install from source code**

First, make sure you have Qt 5 and KDE Frameworks 5 development packages installed.

To build, extract the ksmoothdock-5.2.tar.gz file, then, from within the extracted ksmoothdock-5.2 directory, run:  
`$ cmake src`  
`$ make`  

You can now start the program by running the ksmoothdock binary created in that directory, i.e.:  
`$ ./ksmoothdock`  

You can also install the program by running:  
`$ sudo make install`  

After this installation (which basically copies the binary from ksmoothdock-5.2 directory to the BIN directory e.g. /usr/local/bin), you can run this command from any directory to start the program:  
`$ ksmoothdock`  

**3. Initial set-up**

When KSmoothDock runs for the first time, a welcome dialog will be displayed. Select the initial panel position to start.

**4. Edit the launchers**

KSmoothDock initially creates a set of default launchers. To edit them, right click on the KSmoothDock panel and select "Edit Launchers". The set of launchers will then be opened in the Dolphin file manager. They are just standard Link-to-Application files (.desktop files) and you can add, drag-drop in new ones or edit them in Dolphin to change the icon, name and command. There's a special internal command for the Show Desktop item: SHOW_DESKTOP.

To reflect the changes, right click on the KSmoothDock panel and select "Reload".

**5. Set the panel position on the screen**

To set the panel position, right click on the panel and select "Position".

**6. Auto Hide**

This feature can be turned on/off from the context menu. If turned on, the dock hides itself when the user leaves it and shows itself when the user moves the mouse on the edge of the screen that the dock resides.

**7. Settings**

To edit the settings, right click on the panel and select "Settings". A config dialog will be displayed and you can change various settings such as minimum/maximum icon size, background color etc.

**8. Pager**

To enable the pager, right click on the panel and select "Extra Components" then "Pager".

Pager features:
* Can be turned on/off from KSmoothDock's context menu
* Clicking on a desktop icon switches to that virtual desktop, or, if it's already the current desktop, shows/hides the desktop
* Can set different wallpapers for each desktop (this requires Plasma desktop widgets to stay unlocked)
* If individual wallpapers are set, the icons will be the mini version of the wallpapers

**9. Set different wallpapers for each desktop**

Right click on a desktop icon on the pager, and select "Set Wallpaper For Desktop X" and choose the image for the wallpaper. Note that this requires Plasma desktop widgets to stay unlocked.

**10. Config location**

KSmoothDock's config directory is $HOME/.ksmoothdock