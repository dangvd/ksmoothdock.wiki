**Table of Contents**  
[1. What is KSmoothDock](#whatIsKSmoothDock)  
[2. How to build/install from source code](#howToBuildInstall)  
[3. Initial set-up](#initialSetUp)  
[4. Edit the launchers](#editTheLaunchers)  
[5. Set the panel position on the screen](#panelPosition)  
[6. Auto Hide](#autoHide)  
[7. Settings](#settings)  
[8. Pager](#pager)  
[9. Set different wallpapers for each desktop](#wallpaper)  
[10. Config location](#configLocation)  

<a name=whatIsKSmoothDock>**1. What is KSmoothDock**</a>

KSmoothDock is a cool desktop panel with parabolic zooming effect for KDE Plasma 5. While visually it is inspired by Mac OS X's Dock, it aims to follow the traditional Linux model of desktop panel with application menu, launchers, pager, taskbar and system tray. Currently KSmoothDock only supports launchers and pager, and is meant to use in conjunction with a Plasma 5 panel that provides application menu, taskbar and system tray.

KSmoothDock is written in C++ and depends on Qt 5 and KDE Frameworks 5.

Historical note: Past versions (1.x, 2.x, 3.x, 4.x) were written for KDE 3 desktop.

<a name=howToBuildInstall>**2. How to build/install from source code**</a>

First, make sure you have Qt 5 and KDE Frameworks 5 development packages installed.

To build, extract the ksmoothdock-5.4.tar.gz file, then, from within the extracted ksmoothdock-5.4 directory, run:  
`$ cmake src`  
`$ make`  

You can now start the program by running the ksmoothdock binary created in that directory, i.e.:  
`$ ./ksmoothdock`  

You can also install the program by running:  
`$ sudo make install`  

After the installation, KSmoothDock can be launched from the Application Menu (Utilities category), or from the command line:  
`$ ksmoothdock`

To uninstall, run:  
`$ sudo make uninstall`

<a name=initialSetUp>**3. Initial set-up**</a>

When KSmoothDock runs for the first time, a welcome dialog will be displayed. Select the initial panel position to start.

<a name=editTheLaunchers>**4. Edit the launchers**</a>

KSmoothDock initially creates a set of default launchers. To edit them, right click on the KSmoothDock panel and select "Edit Launchers". The Edit Launchers dialog will be displayed and you can add/remove/edit the launchers.

<a name=editTheLaunchers_dragAndDrop>**Note:**</a> You can use drag and drop within the launcher list to reorder the launchers, or drag and drop from an external source such as K Menu to create new launchers.

<a name=panelPosition>**5. Set the panel position on the screen**</a>

To set the panel position, right click on the panel and select "Position".

<a name=autoHide>**6. Auto Hide**</a>

This feature can be turned on/off from the context menu. If turned on, the dock hides itself when the user leaves it and shows itself when the user moves the mouse on the edge of the screen that the dock resides.

<a name=settings>**7. Settings**</a>

To edit the settings, right click on the panel and select "Settings". A config dialog will be displayed and you can change various settings such as minimum/maximum icon size, background color etc.

<a name=pager>**8. Pager**</a>

To enable the pager, right click on the panel and select "Extra Components" then "Pager".

Pager features:
* Can be turned on/off from KSmoothDock's context menu
* Clicking on a desktop icon switches to that virtual desktop, or, if it's already the current desktop, shows/hides the desktop
* Can set different wallpapers for each desktop (this requires Plasma desktop widgets to stay unlocked)
* If individual wallpapers are set, the icons will be the mini version of the wallpapers

<a name=wallpaper>**9. Set different wallpapers for each desktop**</a>

Right click on a desktop icon on the pager, and select "Set Wallpaper For Desktop X" and choose the image for the wallpaper. Note that this requires Plasma desktop widgets to stay unlocked.

<a name=configLocation>**10. Config location**</a>

KSmoothDock's config directory is $HOME/.ksmoothdock