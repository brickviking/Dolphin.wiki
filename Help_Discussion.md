# Help Discussion

## Introduction
Dolphin Smalltalk 7 (as has every version previous to it since 4.x) uses a .chm file
and previously used a .hlp file for Popup Help. There are reasons this works the way
it does, and there are reasons why it could be better.

## Current state of play
When a user looks up Help, Dolphin kicks off a Help Browser window with the relevant
topic preselected in it, or the Contents if the user has made no other choice. This
relies on support from the Windows operating system, and as Microsoft has moved away
from HTML Help, it will become increasingly difficult to use HTML Help, even on Windows.

Dolphin Smalltalk running under Linux is unable to render the body text for HTML Help,
though it can render the navigation items perfectly well. This has something to do with
the underlying support for HTML Help within wine, which put bluntly, isn't there.

### No support for IE control under Wine
As the HTML Help makes extensive use of IE functionality, we don't see any text. The text
is there to be rendered, but isn't rendered by the missing IE functionality. This can be
proved as follows:
* start Dolphin up under Linux and apply my Workspace fix (this gives us a Workspace we can actually USE!)
* start a Help browser window with F1
* choose the first entry "Welcome to Dolphin Smalltalk"
* right-click in the blank portion of the window below the navigation
* select "Select All" then "Copy" from the context menu
* Paste that into the Workspace.

Text turns up fine, though images don't. I suspect if I used a formal editor I may get images.

## Option 1: Do nothing

As it currently stands, HTML Help works well enough under Windows, though Popup functionality
has been removed due to the support lacking in Windows 10. Popup support (the .hlp file topics)
is easy-ish to put back, but not super easy. There is debate as to whether Popup help is even
very relevant any more, I maintain it's relevant if you need it, not relevant otherwise.

However, if Windows 10 eventually removes support for rendering .chm files, we will have to
reconsider this and look at other options.

## Option 2: To bring Help in-shop

This would require one of two things:
1. Create classes and methods that do the job of opening up the existing .chm, and extracting
topic text. Other classes already exist for putting that text onto a window.
2. Bring all Help text into the image, so that it can be referred to directly. The disadvantage
of this would be the obvious making the image larger.

## Option 3: keep Help external to the image but convert it to HTML
This might be easier than the previous two options in that tools exist now to render the original
.xml files into HTML. A filetree can readily be built to hold the relevant files, which can then
be used in some external browser, or even be accessed as-is from within the image.

## Option 4: drop all Help altogether
Not much use for anyone but experienced Dolphinistas, but would deal with the thorny problem of
how to render the text by simply not rendering any text whatsoever. I don't view this as a serious
option. A slight alteration to this could be expanding the comments in each method, but that would
change the focus from a book format to a method format.

