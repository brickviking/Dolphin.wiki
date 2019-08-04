# Getting Dolphin running under Linux

This section of the wiki is devoted to getting Dolphin7 installed and running under most common releases of Linux. My personal experiences have been mixed, so I'm attempting to set things down so I don't have to do this all again by trial and error.

### Prerequisites
***
* A recent Linux distribution such as Fedora or Ubuntu. Mac OS X might do, but only if you can install wine onto it (I hear wineskins is great). FreeBSD may do, as long as you can get a recent wine for FreeBSD.
* Graphical interface. Xorg or Wayland, running some form of window manager or session manager like Gnome-Shell.
* wine, and all its prerequisites. You can usually get your distro's package manager to handle these, but they commonly include some fonts and things to talk to sound devices.
* winetricks. You'll need this to install some other prerequisites that Dolphin will need. Dolphin won't currently run on wine without these.
* git, and git-lfs. You need this to download most of the files involved in the Dolphin image creation except for the VM files.
* wget. You could use curl or something like those, so check their man pages. I've used wget in the commands down below.

### Setup
***
Now you need a brand new .wine directory (or folder, if you come from a Mac background). I'll be using _/home/user_ to symbolise your home directory. Create the new _.wine_ using the following command in a Terminal:
```
[user@localhost]/home/user$ WINEARCH=win32 WINEPREFIX=Dolphin.wine winecfg
```
Check that the Windows version says "Windows 7", then close winecfg. If you need to tweak other things in there, go ahead but don't do too much at the moment.

The reason I've put it all in a separate _Dolphin.wine_ directory, is to keep it separate from all your other wonderful programs under .wine that may have requirements that conflict with what we add for Dolphin. After this, you should add things to _Dolphin.wine_ with winetricks as follows:
```
user$ WINEPREFIX=Dolphin.wine winetricks gdiplus dotnet35 vcrun2017
```

I've found this to give a reasonable subset of functionality, the only real bugs I've found have been in rendering Workspace windows. Hopefully wine can sort this out in the future, but as of 4.8, I've had to shrink the Workspace down so it squeezes the right hand toolbar back into visibility, otherwise I get 
[bugs like this](https://github.com/dolphinsmalltalk/Dolphin/issues/799)
appearing. Another example where I changed things a bit was
[shown here](https://github.com/dolphinsmalltalk/Dolphin/issues/693).

### Installing Dolphin
***
The instructions over on dolphinsmalltalk/Dolphin mostly hold true, except for the fact you're working within a Linux environment.
* Create a directory to hold Dolphin. In my case, I used _~/src/smalltalk/Dolphin_ and that's what I'll be using as an example through these next steps.
```
user$ mkdir -p src/smalltalk; cd src/smalltalk
```
Now you have a choice. If you want to simply grab a complete Dolphin release (7.1.4 of this writing) then simply grab files
[from here.](https://github.com/dolphinsmalltalk/Dolphin/releases/tag/v7.1.4). You can then skip down to "Running Dolphin".

Otherwise, if you want the ongoing development files, continue on:
* run the following command to grab the repository files, then make sure you're in there for the next steps.
```
smalltalk$ git clone https://github.com/dolphinsmalltalk/Dolphin
smalltalk$ cd Dolphin
```
Some of the files are stored using git's LargeFileStorage, so we'll need to make sure git grabs those:
```
Dolphin$ git lfs initialize
Dolphin$ git pull
```
* While you're at it, grab the DolphinVM files too. This will grab a zip file for the version that the git repo has set:
```
Dolphin$ export DolphinVer=$(git describe --tags --abbrev=0)
Dolphin$ wget -O DolphinVM-${DolphinVer}.zip https://github.com/dolphinsmalltalk/Dolphin/releases/download/${DolphinVer}/DolphinVM.zip
```
If you're using curl, then replace the -O with -o.

* Extract these into the Dolphin directory.
```
Dolphin$ unzip DolphinVM-${DolphinVer}.zip
```
* run wine as follows:
```
Dolphin$ WINEPREFIX=/home/user/Dolphin.wine wine Dolphin7.exe DBOOT.img7 DolphinProfessional
```
### Running Dolphin
***
Afterwards, you can run Dolphin7 with this command:
```
Dolphin$ WINEPREFIX=/home/user/Dolphin.wine wine Dolphin7.exe DPRO.img7
```

Welcome to Dolphin!

### Something's wrong, Dave.
***
What to do when things go wrong? That's hard to say, as both wine and Dolphin are moving targets. Often, it's a simple case of waiting, but when some bugs have been around for ten or more years, that's not always an appealing option. At least Dolphin is getting attention, but as it's Windows-focused, adjustments for wine are deliberately minimal. Checking the issues both here or on dolphinsmalltalk for [wine] tags will yield information on how I (or anyone else) handled those.


