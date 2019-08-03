# Getting Dolphin running under Linux
***

This section of the wiki is devoted to getting Dolphin7 installed and running under most common releases of Linux. My personal experiences have been mixed, so I'm attempting to set things down so I've got a repeatable formula so I don't have to do this all again by trial and error.

### Prerequisites
***
* A recent Linux distribution such as Fedora or Ubuntu. Mac OS X might do, but only if you can install wine onto it (I hear wineskins is great).
* Graphical interface. Xorg or Wayland, running some form of window manager or session manager like Gnome-Shell.
* wine, and all its prerequisites. You can usually get your distro's package manager to handle these, but they commonly include some fonts and things to talk to sound devices.
* winetricks. You'll need this to install some other prerequisites that Dolphin will need. Dolphin won't currently run on wine without these.
* git. You need this to download most of the files involved in the Dolphin image creation. The Dolphin VM you can usually fetch using wget/curl or something like those.

### Setup
***
Now you need a brand new .wine directory (or folder, if you come from a Mac background). Create it using the following command in a Terminal:
```
$ WINEARCH=win32 WINEPREFIX=Dolphin.wine winecfg
```
Check that the Windows version says "Windows 7", then close winecfg. If you need to tweak other things in there, go ahead but don't do too much at the moment.

The reason I've put it all in a separate .wine directory, is to keep it separate from all your other wonderful .wine programs that may have requirements that conflict with what we add for Dolphin. After this, you should add things to this .wine with winetricks as follows:
```
$ WINEPREFIX=Dolphin.wine winetricks gdiplus dotnet35 vcrun2017
```

I've found this to give a reasonable subset of functionality, the only real bugs I've found have been in rendering Workspace windows. Hopefully wine can sort this out in the future, but as of 4.8, I've had to shrink the Workspace down so it squeezes the right hand toolbar back into visibility, otherwise I get 
[bugs like this](https://github.com/dolphinsmalltalk/Dolphin/issues/799)
appearing. Another example where I changed things a bit was
[shown here](https://github.com/dolphinsmalltalk/Dolphin/issues/693)

### Installing Dolphin
The instructions over on dolphinsmalltalk/Dolphin mostly hold true, except for the fact you're working within a Linux environment.
* Create a directory to hold Dolphin. In my case, I used src/smalltalk/Dolphin and that's what I'll be using as an example through these next steps.
* run the following command to grab the repository files:
```
$ git clone https://github.com/dolphinsmalltalk/Dolphin
```
* While you're at it, grab the DolphinVM files too:
```
wget https://github.com/dolphinsmalltalk/Dolphin/releases/download/v7.1.8/DolphinVM.zip
```
* Extract these into the Dolphin directory, and make sure you're in there for the next step.
* run wine as follows:
```
$ WINEPREFIX=/home/user/Dolphin.wine wine Dolphin7.exe DBOOT.img7 DolphinProfessional
```
* Afterwards, you can run Dolphin7 with this command:
```
$ WINEPREFIX=/home/user/Dolphin.wine wine Dolphin7.exe DPRO.img7
```

Welcome to Dolphin!
