# Help Discussion

## Introduction

Dolphin Smalltalk 7 (as has every version previous to it since 4.x) uses a .CHM
file and previously also used a .HLP file for Popup Help. There are reasons this
works the way it does, and there are reasons why it could be better. I address D7
specifically, but the same currently applies to the development version of D8.

## Current state of play

When a user looks up Help, Dolphin kicks off a Help Browser window with the
relevant topic preselected in it, or the Contents if the user has made no other
choice. This relies on support from the Windows operating system, and as
Microsoft has moved away from HTML Help, it will become increasingly difficult
to use HTML Help, even on Windows.

Dolphin Smalltalk running under Linux is unable to render the body text for
HTML Help, though it can render the navigation items perfectly well. This has
something to do with the underlying support for HTML Help within wine, which
put bluntly, isn't there.

### No support for IE control under Wine

As the HTML Help makes extensive use of IE functionality, we don't see any
text. The text is there to be rendered, but isn't rendered by the missing IE
functionality. This can be proved as follows:
* start Dolphin up under Linux and apply my Workspace fix (this gives us a
  Workspace we can actually USE!)
* start a Help browser window with F1
* choose the first entry "Welcome to Dolphin Smalltalk"
* right-click in the blank portion of the window below the navigation
* select "Select All" then "Copy" from the context menu
* Paste that into the Workspace.

Text turns up fine, though images don't. I suspect if I used a formal editor I
may get images.

## Future directions for Help on Dolphin Smalltalk

At the moment, I see three serious propositions for Help under Dolphin, the
fourth is not really a serious contender.

### Option 1: Do nothing

As it currently stands, HTML Help works well enough under Windows, though Popup
functionality has been removed due to the support lacking in Windows 10. Popup
support (the .hlp file topics) is easy-ish to put back, but not super easy.
There is debate as to whether Popup help is even very relevant any more, I
maintain it's relevant if you need it, not relevant otherwise.  The advantage
of a single delivered .CHM file is that all the relevant text and images are
together, and even get compressed a bit to take up less room. None of the other
options will do that the same.

However, if Windows 10 eventually removes support for rendering .CHM files, we
will have to reconsider this and look at other options.

### Option 2: To bring Help rendering in-shop

We'd need to create classes and methods that do the job of opening up the
existing .CHM, and extracting topic text. Other classes already exist for
putting that text onto a window. Add in the ability to render images inline
into that window, and then you'll be able to view Help as it's meant to be
viewed, even if you're over on Linux.

The advantage of this is that you can deliver the .CHM along with everything
that's needed to view that content, even if Windows no longer retains the
ability to render it directly. The disadvantage is that anyone maintaining the
project still has to continue to generate a CHM each time the documentation
updates. To be fair, this could be done within the compilation phase within
Visual Studio, as many other projects have probably done.

### Option 2a. Make Help files internal too

Instead of using a chm file, bring all Help text and pictures into the
Smalltalk image, so that it can be referred to directly.
+ An advantage is that we don't have to have Sandcastle/Help Workshop around
to convert the files into chm.
* The disadvantage is that this would obviously make the image larger,
which should probably be avoided.

### Option 3: Keep Help external to the image but convert it to HTML

This might be easier than the previous two options in that tools exist now to
render the original .xml files into HTML. A filetree can readily be built to
hold the relevant files, which can then be used in some external browser, or
even be accessed as-is from within the image. The only disadvantage to this
compared to the CHM, is that stuff takes up more room. For a filetree the size
of the current Help documentation, this isn't really a problem any more. Text
is 4.6Mb or thereabouts, and images take up another 8.4Mb. This is roughly the
same size as the extracted CHM contents, and isn't a lot larger than the 7Mb
the CHM took up.

We could either render the existing XML source files (not an easy thing) or go
to HTML, while retaining the XML as a source. I don't know the benefits to
either, but there are precious few environments that do a good job of rendering
XML content without some understanding of the internals to the process of
rendering it to viewable text.

A note: in the past, this is exactly how the help was originally delivered back
in the days of Dolphin 1.1/2.1, as a series of *.htm files that were opened up
in the browser from the Help menu.

### Option 4: Drop all Help altogether

Not much use for anyone but experienced Dolphinistas, but would deal with the
thorny problem of how to render the text by simply not rendering any text
whatsoever. I don't view this as a serious option. A slight alteration to this
could be expanding the comments in each method, but that would change the focus
from a book format to a method format. It also leaves out all the good material
from the chapters that aren't simply duplicated inside method comments, such as
the list of patterns.


