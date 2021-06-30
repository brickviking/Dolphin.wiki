# Instructions for modifying the Workspace view
This is a set of instructions I created to get the Workspace window to render all of its content when running Dolphin Smalltalk under Linux. 

## The problem
There are a couple of issues related to the display—or lack of it—of vertical toolbars under Linux. The current Workspace window previous to Dolphin-7.1.2 appears to display correctly only due to certain assumptions being made about the underlying code in CommCtl32. Versions of Dolphin after 7.1.1 display fine over on the Windows platform, but don't display particularly well on Linux's wine implemenation.

![Bad-looking Workspace window](https://user-images.githubusercontent.com/62885/62284149-35ffb780-b4a7-11e9-9660-dfc16aada9c8.png)

Most of the apparent bugs seem to be created due to the version of comctl32 installed with wine which originated with Windows 98. Later versions of comctl32 or CommCtl32 use different internals to display icons and toolbars, but there can often be conflicts with wine if we install native versions of CommCtl32.

## A partial solution
A previous page listed the instructions I gave for installing Dolphin Smalltalk under Linux. They included installation of net35, which is supposed to have a commctl32 that is more suitable. I don't know if that is being used, however.

Instead, we can rework the toolbars in the method SmalltalkWorkspaceDocument>>resource_Default_view.

Open up the SmalltalkWorkspaceDocument class-side in a System Browser, and look for the resource_Default_view method. Follow the instructions in there for opening that view in a View Composer—usually selecting the whole openOn: (Smalltalk.ResourceIdentifier class: self selector: #resource_Default_view) line and Ctl-E (Evaluate) will bring up the Composer on the view.

Note that this line changed a bit between Dolphin 7.1 and 7.2/8.x, as class categories have had a fairly substantial reorganization for 7.2. This is reflected in some of the images that follow.

7.1 Properties tab: ![Properties-7.1](WorkspaceCorrectionStep1.png)

7.2/8.x Properties tab: ![Properties-7.2/8.x](WorkspaceCorrectionStep1a.png)

Go over to the right side of the View, and open both toolbars. The first toolbar has an embedded toolbar in it that we can use to shuffle toolbar items between.

7.1 drop into this toolbar ![Expanded toolbars](WorkspaceCorrectionStep2.png)

7.2/8.x drop into this toolbar ![Expanded toolbars](WorkspaceCorrectionStep2a.png)

Grab the first entry from toolbar2, and drag it over to the little embedded toolbar. You'll see that the boxes don't go in the right direction, we'll cure that right now.

![Select extent](WorkspaceCorrectionStep3a.png)

Change the extent by swapping the two integers.

![Swap extent integers](WorkspaceCorrectionStep4a.png)

For example, where it might be (23@125), change that to (125@23) and hit Accept.

![Correct extent integers](WorkspaceCorrectionStep5a.png)

Drag the toolbar item up from the embedded toolbar to the parent toolbar. You should then see the boxes of the toolbar item turn up in the top toolbar.

![All entries shifted](WorkspaceCorrectionStep6a.png)

Repeat the steps above for the other two toolbar items still in toolbar2. The edit tools will also need a change of extent much like the Workspace tools.

![Menu entry Ctl-T](WorkspaceCorrectionStep7.png)

Once you've done this, test out the new dialog (Ctl-T, found in the File menu of the View Composer). You should see all the items in the top toolbar, though depending on the width of the workspace, some of these might drop down to the next line so that they take two lines of items. This should be fine. You can also rearrange the groups of items with the Arrange tab at the bottom of the view window to your taste before saving. Check each to see how it works for you.

At this stage, the now-empty toolbar2 still shows at the right hand side of the workspace.

![Workspace - almost](DolphinWorkspaceWorks-almost.png)

You can either elect to leave this as is, or remove the empty toolbar—but not the embedded one—in the View Composer. 

 When you're happy with the look, save the view back to the image and close out of the Composer.

![Workspace image](DolphinWorkspaceWorks.png)

You should now have a Workspace that'll work happily under Linux without causing graphical glitches in the rest of Dolphin Smalltalk.


