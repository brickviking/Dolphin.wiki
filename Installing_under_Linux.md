# Getting Dolphin running under Linux

This section of the wiki is devoted to getting Dolphin7 installed and running under most common releases of Linux by using the WINE suite of programs to 'emulate' a minimal Windows environment. My personal experiences have been mixed, so I'm attempting to set things down so I don't have to do this all again by trial and error. Througout the rest of this document, I'll be using _/home/user_ to symbolise your home directory and _user$_ to show your prompt and current directory.

### Prerequisites
***
* A recent Linux distribution such as Fedora or Ubuntu that can install wine as a package. Mac OS X might do, but only if you can install _wine_ onto it (I hear _wineskins_ is great). FreeBSD may do, as long as you can get a recent _wine_ for FreeBSD.
* Know how to use the package manager (yum/dnf/apt-get/pacman/yay) on your Linux box.
* If you wish to download and compile wine instead, that's also an option that can be explored, but I don't provide instructions for that; the wine team does that already.
* Graphical interface. _Xorg_ or _Wayland_, running some form of window manager or session manager like Gnome-Shell.
* _wine_, and all its prerequisites. You can usually get your distro's package manager to handle these, but they commonly include some fonts and things to talk to sound devices.
* _winetricks_. You'll need this to install some other prerequisites that Dolphin will need. Dolphin won't currently run on wine without these.
* _wget_. You could use curl or something like those, so check their man pages. I've used wget in the commands down below.
* A working Terminal of some sort. This can be from _KDE_, _Gnome-Terminal_, _xfce's_ terminal or even the venerable _xterm_. All of these will work equally well.

### Setup
***
First off, we'll need a new wine directory (or folder, if you come from a Mac OS background) for Dolphin Smalltalk. We're keeping it separate from all your other wonderful programs under .wine that may have requirements that conflict with what we add for Dolphin.
Start a new Terminal and type the following command to create a new .wine directory (or folder, if you come from a Mac background):
```
user$ export WINEPREFIX=/home/user/Dolphin.wine; WINEARCH=win32 winecfg
```
This sets WINEPREFIX as the place to install stuff into, and creates a new 32-bit wine install to put Dolphin Smalltalk into. It then starts the winecfg program. Check that the Windows version says "Windows 7", then close winecfg. If you need to tweak other things in there, go ahead but don't do too much at the moment.

 After this, you should add things to _Dolphin.wine_ with winetricks as follows:
```
user$ winetricks gdiplus dotnet35 vcrun2017
```
I've found this to give a reasonable subset of functionality, the only real bugs I've found have been in rendering Workspace windows. Hopefully wine can sort this out in the future, but as of 4.8, I've had to shrink the Workspace down so it squeezes the right hand toolbar back into visibility, otherwise I get [bugs like this](https://github.com/dolphinsmalltalk/Dolphin/issues/799) appearing. Another example where I changed things a bit was [shown here](https://github.com/dolphinsmalltalk/Dolphin/issues/693), but that ended up with other issues.

### Installing Dolphin
***
The instructions over on dolphinsmalltalk/Dolphin mostly hold true, except for the fact you're working within a Linux environment.

### Installing a release version of Dolphin

If you just want a Dolphin Smalltalk environment that's all ready to go (7.1.10 of this writing), then [head off to here](https://github.com/dolphinsmalltalk/Dolphin/releases/), choose the latest version and download the Dolphin7Setup.exe file to your normal download directory (usually /home/user/Downloads). 

You can then install it like this:

``` 
Downloads$ wine Dolphin7Setup.exe
```
This will put the Dolphin program and its other bits into _~/Dolphin.wine/drive_c/Program Files/Dolphin Smalltalk 7/_  and will put a Dolphin image and Welcome.st file into _~/Documents/Dolphin Smalltalk 7/_. You then go to the Documents directory to run Dolphin on the image there as explained below in 
[Running Dolphin](#running_dolphin).


Otherwise, if you want to build a fresh Dolphin image from the ongoing development files, continue on.

### Installing the development system
* If you haven't already done so, install git and git-lfs using your distro's package manager (apt/dnf/yum/whatever). You need git to download most of the files involved in the Dolphin image creation except for the VM files.
* If you've never installed git on this machine, you'll also need to run:
```
user$ git init
```
This sets up git for your user. You'll probably need to have an account on github too if you wish to report problems.
* Create a directory to hold Dolphin. In my case, I used _~/src/smalltalk/Dolphin_ and that's what I'll be using as an example through these next steps.
```
user$ mkdir -p ~/src/smalltalk; cd ~/src/smalltalk
```

* Run the following command to grab the repository files, then make sure you're in there for the next steps.
```
smalltalk$ git clone https://github.com/dolphinsmalltalk/Dolphin
smalltalk$ cd Dolphin
```
* Some of the files are stored using git's LargeFileStorage, so we'll need to make sure git grabs those:
```
Dolphin$ git lfs initialize
Dolphin$ git lfs pull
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
### Create the current DPRO image.
***
* Now that you have the boot files and the VM, we need to generate the proper image file, so run wine as follows:
```
Dolphin$ wine ./Dolphin7.exe DBOOT.img7 DolphinProfessional
```
This should eventually leave a DPRO.img7 file and two other files in the current directory, along with a lot of other information. You'll need this next set of commands, as this will "install" Dolphin7.exe and other files into the right place in your _Dolphin.wine_.

```
Dolphin$ mkdir -p ${WINEPREFIX}/drive_c/"Program Files"/"Dolphin Smalltalk 7"/
Dolphin$ cp *.dll *.exe ${WINEPREFIX}/drive_c/"Program Files"/"Dolphin Smalltalk 7"/
Dolphin$ cp -a Help Resources README.md ${WINEPREFIX}/drive_c/Program Files/"Dolphin Smalltalk 7"/
Dolphin$ cp Education* ${WINEPREFIX}/drive_c/Program Files/"Dolphin Smalltalk 7"/
Dolphin$ regsvr32 "C:\\Program Files\\Dolphin Smalltalk 7\\DolphinVM.dll"
```
That takes care of registering the DLL so that wine can run Dolphin. Now it's time to put the image and its files into your Documents directory:
```
Dolphin$ mkdir -p ~/Documents/"Dolphin Smalltalk 7"/
Dolphin$ cp DPRO.* Welcome.st ~/Documents/"Dolphin Smalltalk 7"/
Dolphin$ cd ~/Documents/"Dolphin Smalltalk 7"/
```
### Running Dolphin
***
Afterwards, depending on where you put the image, you can run Dolphin7 with this command:
```
/home/user/src/smalltalk/Dolphin$ wine ./Dolphin7.exe DPRO.img7
```
If you want to run the release version, or the version you installed from the above instructions, then you'll need this:
```
/home/user$ cd ~/Documents/"Dolphin Smalltalk 7"
Dolphin Smalltalk 7$ wine "C:\\Program Files\\Dolphin Smalltalk 7\\Dolphin7.exe" DPRO.img7
```


Welcome to Dolphin!

### Something's wrong, Dave.
***
What to do when things go wrong? That's hard to say, as both wine and Dolphin are moving targets. Often, it's a simple case of waiting, but when some bugs have been around for ten or more years, that's not always an appealing option. At least Dolphin is getting attention, but as it's Windows-focused, adjustments for wine are deliberately minimal. Checking the issues both here or on dolphinsmalltalk for [wine] tags will yield information on how I (or anyone else) handled those.

### I got this weird Unhandled Exception in MessageBoxW
> I get an error dialog:

> 0009:Call user32.MessageBoxW(00000000,00185dc0 L"Image file 'Z:\\home\\burn\\Desktop\\Dolphin\\DBOOT.img7' is of unrecognised type '\6570\2f63\3176\6f0a'",00c0f830 L"Dolphin Smalltalk",00013010) ret=004015f1

> That looks like ascii text misinterpreted as utf-16:
> >>> '\x70\x65\x63\x2f\x76\x31\x0a\x6f'
> 'pec/v1\no'

> That's text from DBOOT.img7.

> Is it possible this is pointing it to the wrong file?

Yup, that's the sort of thing you'll get if you forgot to install git-lfs. It means that your DBOOT.img7 and 22 other files are only 132 bytes each, they should be a lot bigger than this. Thanks to the people on the wine-bugs@winehq mailing list for pointing this out, I really should have given them slightly better instructions.

Anyhow, to fix this, install git-lfs from your package manager. I use Fedora, but it'd work fine over on Ubuntu and other Debian derivatives too, or Arch for that matter. You want ONE of the following instructions, not all of them.
```
(Ubuntu/Debian/other Debian derivatives)
Dolphin$ sudo apt-get install git-lfs
(Fedora)
Dolphin$ sudo dnf install git-lfs
(CentOS/Redhat)
Dolphin$ sudo yum install git-lfs
(OpenSUSE) Dolphin$ sudo zypper install git-lfs
(Arch) Dolphin$ sudo pacman -S git-lfs
```

Then it's a matter of rerunning the steps above for git-lfs.
```
Dolphin$ git lfs initialize
Dolphin$ git lfs pull
```

### Can't find Dolphin7.exe when I come back the next day
Ah. You might want to make the change semi-permanent by putting an export into your .bashrc, but that doesn't solve the problem of what to do with all your other lovely programs running under wine in ~/.wine. I don't really have a good fix for this, aside from remembering to run:
```
user$ export WINEPREFIX=/home/user/Dolphin.wine/
```
each time you need to run Dolphin. If anyone can think of something better, such as a shell that invokes Dolphin for you with the correct WINEPREFIX set, then I'm all ears. Present it as an issue here.

### Missing image file
Sometimes, running Dolphin7.exe on its own won't work, as it might claim it can't find the image file. In this case, it's easy enough to fix, simply by changing into the directory where the image file lives, calling Dolphin7.exe with the image file like this:
```
/home/user$ cd Documents/"Dolphin Smalltalk 7"
Dolphin Smalltalk 7$ wine "C:\\Program Files\Dolphin Smalltalk 7\Dolphin7.exe" DPRO.img7
```
### Missing native gdiplus
Sometimes it won't even get that far, you might end up with perhaps the splash screen and a window saying "Dolphin7 has encountered a serious problem and needs to close. Sorry about the inconvenience" with two buttons. Usually this means that you haven't run winetricks to install gdiplus. Dolphin doesn't work without a native version of this yet, and until wine can duplicate everything that a native gdiplus can do, we have to install the native version. If you have run winetricks to install gdiplus and you're still seeing this, run winecfg and see if gdiplus is set to (native) in the Libraries tab.
```
Dolphin Smalltalk 7$ winecfg
```

### Icons in toolbar are all grey squares and take up too much room
There's a couple of reasons for this, both associated with too early a version of comctl32. If you had installed comctl32 with winetricks, you would see this problem, because the version installed would be 5.81, dating from the release of Internet Explorer 5. It's too old to support more modern commands like "Display a greyed-out icon", or "Set aside x amount of space per icon and add a few pixels to the size of the toolbar". In this scenario, the only fix I have found currently is simply to start again with a new .wine directory, remembering _not_ to install comctl32 with winetricks. Besides which, we got a later version of comctl32 from installing dotnet35, although it has the issues  mentioned below.

### Some icons in vertical toolbar on workspace are missing, or aren't vertically aligned
This is a weird one, because apparently the buttons are there, but they're not arranged the right way. If you've gone to the System Folder and clicked "Workspace" or fired one up from the menu, you'll end up seeing a window, but it'll lock everything up, and the icons on the right hand side will look wonky. In this scenario, the only fix I've found involves grabbing the bottom of the window and dragging it up gently until the cut/copy/paste/delete icons stay visible. You can then use the remainder of Dolphin. This is issue dolphinsmalltalk/Dolphin#799 at the moment. An alternative (before you open a Workspace) is to set the default size of a Workspace in User Preferences to 640@206. You'll end up with a really short Workspace, but it'll work. Don't forget to save the image.

### I can't stop the splash screen from appearing every time Dolphin starts
This one's easy. Double-click the User Preferences icon, select "Development System", and scroll down until you see a setting called splashShowAtStartup. Double-click this (to toggle it to False), and then click the "Save Image" camera icon on the top left of your window. 

### Half the icons look weird and have squares instead of pictures
Those icons are text characters. Believe it or not, the "pictures" come from Unicode letters in the Segoe UI font family. If you can get a copy of that, install it either into the wine directory in Dolphin.wine/drive_c/windows/Fonts/ or install your distro's copy instead, if you can find it there. There are multiple revisions of Segoe UI, so look for the ones that come with later copies of Windows—preferably Windows 10 if you have it. If you can't find this font family, search for Cambria or alternatives within your distro, though you'll end up with different looking characters than Segoe UI provides.

### I can't find the search bar
Yup. That's right. I couldn't find it either, and the only fix I found for this problem (so far) is to increase the size of the icons to at least 32x32, but preferably 40x40. Then you'll see the search bar and be able to use it. This may have something to do with the comctl32 error mentioned above. No doubt, if we found a version of comctl32 capable of rendering everything Dolphin produces, this would no longer be an issue. But until then, we get to deal with the workarounds. Amazingly, the search bar is still able to be typed in, if you can get it to focus. Usually switching to that window will focus the text input to the searchbar, and you can then type in class or method name fragments. You just won't see the cursor or what you're typing.

### This page is too long
That's right, I'll get to that in the next edit. This has too many lines in it now and needs to be broken up into a number of pages.

### You never answered my question.
That's because you never asked it here, you may have opened an issue over on [dolphinsmalltalk/Dolphin](https://github.com/dolphinsmalltalk/Dolphin/issues) instead. If I see a question asked here, I will endeavour to find some answer that works. I may do the same over on the main Dolphin repository as well, but most of the answers from me will be placed here.

