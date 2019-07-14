**1. What are the differences between KSmoothDock and other docks such as Latte Dock or Docky, Cairo Dock, Plank?**

The main differences are:
- KSmoothDock aims to follow the traditional Linux model of desktop panel with application menu, launchers, pager, taskbar, system tray rather than Mac OS X's Dock's way of task management (that Latte Dock, Docky, Cairo Dock and Plank follow).
- KSmoothDock focuses on having a smooth parabolic zooming effect.
- KSmoothDock focuses on being simple and easy to use. For example, to change the background transparency on KSmoothDock, you can just right click and set the transparency level in the Settings dialog.

Some further notes:
- Personally, I prefer separating the launchers and the taskbar, and being able to quickly identify the tasks (e.g. with the taskbar, I can more easily distinguish between 2 Chrome windows). With Mac OS X's Dock, the difference between a launcher and a task is just a dot, and you can't see all the running tasks of the same application immediately. With KSmoothDock, even though the tasks are represented as icons, you can set up icon override rules so that the icon change depending on the window name (title). Thus if you have 3 browser windows open, 1 showing Gmail, 1 showing YouTube, 1 showing Facebook, they can have different icons on the taskbar and you can tell them apart right away without having to hover over the icons to see the description.
- KSmoothDock also tries to improve lackluster virtual desktop support in KDE Plasma 5 such as adding the ability to set different wallpapers for different desktops.

The differences are more of a personal taste though, so one might like one or the other.

**2. Does KSmoothDock run on other Linux desktop environments?**

KSmoothDock depends on Qt 5 and KDE Frameworks 5 only so it does run on other desktop environments such as Xfce or Cinnamon.

However, some features are currently only implemented for KDE Plasma 5, such as:
- Setting different wallpapers for different desktops
- Some of the application menu's special items (search, log out, reboot etc.) are tied to KDE Plasma 5's services.

Also, KSmoothDock is only tested on KDE Plasma 5.