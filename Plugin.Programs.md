<div id="outer-wrap">

<div id="wrapper">

<div id="inner-wrap">

<div id="logo">

</div>

<div id="header-links">

<div class="navbar navbar-inverse navbar-fixed-top" role="navigation">

<div class="container">

<div class="navbar-header">

[NextPVR](http://nextpvr.com)

</div>

<div class="collapse navbar-collapse">

  - [Forums](http://forums.nextpvr.com/)
  - [Wiki](/)
  - [Download](http://forums.nextpvr.com/showthread.php?57587-3-6-6-available-\(5th-Dec\))
  - [About](http://nextpvr.com/about.html)
  - [Donate](http://nextpvr.com/donate.html)
  - [Contact](http://nextpvr.com/contact.php)

</div>

</div>

</div>

</div>

<div id="menu">

</div>

<div id="main">

<div id="container">

<div id="ad_global_below_navbar">

|  |
|  |
|  |

</div>

<div id="alt-donate">

# Programs

<div id="alt-donate-float">

Please support ![NextPVR](pub/skins/npvr/images/logo_small_dark.png
"NextPVR") [![Please support
NextPVR](pub/skins/npvr/images/donate_small.png
"Please support NextPVR")](http://www.nextpvr.com/donate/ "Please support NextPVR")

</div>

</div>

<div id="content" class="wiki-page" role="main">

<div id="wikitext">

<div>

[![](Plugin.Programs?action=download&upname=ProgramsPlugin1.jpg)](Plugin.Programs?action=imagelink&i=ProgramsPlugin1.jpg)
[![](Plugin.Programs?action=download&upname=ProgramsPlugin2.jpg)](Plugin.Programs?action=imagelink&i=ProgramsPlugin2.jpg)

</div>

This plugin allows you to launch emulators, utilities, applications and
Windows games from within NextPVR.

<div class="vspace">

</div>

## Downloading and Installing

The latest version of the Programs plugin is v1.3. To install, extract
the zip file into your [NextPVR data
directory](QuickStart.InstalledParts).

[Download:Programs.zip](Plugin.Programs?action=downloadman&upname=Programs.zip)
(1428 downloads)

<div class="vspace">

</div>

## Configuration

<div>

![](Plugin.Programs?action=download&upname=ProgramsPlugin3.jpg)

</div>

<span style="font-size:120%">Launch Programs</span>  
Create a new directory on your computer and add a standard Windows
shortcut to it for each program you want to launch. Specify this
directory and a category name to group them under.

<span style="font-size:120%">Launch Programs (with a file)</span>  
Allows you to open files with an associated program.

  - **Name:** The name you wish to display for this program.
  - **Executable:** The program's executable, eg
    C:\\WINDOWS\\notepad.exe.
  - **Arguments:** The command line arguments needed to launch a file in
    the executable program, eg "%file%" where %file% will be replaced by
    the actual file name and path (for 90% of programs, you MUST include
    quotes around %file%, ie "%file%" NOT %file%.
  - **Extensions:** The file extensions which can be opened with the
    program and so be visible in the plugin when browsing, eg
    "txt|bat|xml".
  - **Files:** The path where you store the files that can be launched
    by this program.
  - **Category:** The category name to group this program under.

<span style="font-size:120%">Default Category</span>  
Choose the default category to show when the plugin is first activated.

<span style="font-size:120%">Item Thumbnail Images</span>

  - If an image of the same name is found in the directory for either
    the file, program executable or shortcut, that image will be
    displayed.
  - eg for C:\\WINDOWS\\notepad.exe, if the image
    C:\\WINDOWS\\notepad.jpg is found, it will be displayed.
  - or for a shortcut D:\\data\\todo.lnk\[^.lnk is the standard Windows
    shortcut extension, but Windows ALWAYS hides this extension from the
    user, so the file "D:\\data\\todo.lnk" will just appear as
    "D:\\data\\todo" ^\] , if the image D:\\data\\todo.jpg is found, it
    will be displayed.
  - Supported extensions are: jpeg, jpg, gif and png.

<div class="vspace">

</div>

## Using the Plugin

Very similar to the other plugins, browse the items and press Enter to
launch a game or application. Note that it will be launched in its own
window so it may not be visible when running NextPVR is using certain
render modes. It will never be visible on MVP or NMT devices.

<div class="vspace">

</div>

## Recommended Emulators

| Platform           | Name                                                                     | Executable       | Arguments    |   Extensions   |
| ------------------ | :----------------------------------------------------------------------- | ---------------- | ------------ | :------------: |
| Arcade Machines    | [MAME](http://www.mame.net/)                                             | mame.exe         | "%file%"     |      zip       |
| Arcade Machines    | [ZetaMAME32](http://www.mbox32.com/zeta/)                                | ZetaMAME32en.exe | "%file%"     |      zip       |
| Super Ninetendo    | [ZSNES](http://www.zsnes.com)                                            | zsnes.exe        | "%file%"     |      smc       |
| Ninetendo          | [FCE Ultra](http://www.emulator-zone.com/doc.php/nes/fceultra.html)      | fceu.exe         | "%file%"     |    nes|zip     |
| Sega Genesis       | [Gens32](http://gens32.emubase.de/)                                      | gens32.exe       | "%ROM%"      | bin|md|mgd|smd |
| Playstation        | [adripsx](http://www.emuxhaven.net/emuxhaven/psx/adripsx-dos-010201.zip) | adripsx.exe      | "%file%"     |    bin|iso     |
| GameBoy            | [VisualBoyAdvanced](http://vba.ngemu.com/downloads.shtml)                | vba.exe          | "%file%"     |    gba|gbc     |
| Ninetendo 64       | [Project 64](http://www.pj64.net/)                                       | pj64.exe         | %file%       |  rom|v64|z64   |
| Old LucasArts RPGs | [ScummVM](http://www.scummmvm.org)                                       | scumm.exe        | \-f "%file%" |      zip       |

These emulators all support command-line operation (so can work with the
plugin), and the majority handle overscan which is commonly required in
an HTPC environment. If you know of an emulator that should be added to
the list then let us know by posting in the [plugins support
forum](http://forums.gbpvr.com/forumdisplay.php?f=51).

[This
site](http://gbatemp.net/threads/cover-collections-for-emulators-with-cover-support.324714/)
has some greate images for game systems and their games.

<div class="vspace">

</div>

## Support

This plugin is discussed in the [Add-ons support
forum](http://forums.gbpvr.com/forumdisplay.php?f=51).

<div class="vspace">

</div>

## Un-installation

To uninstall, simply delete the \\Plugins\\ProgramsPlugin and
\\Skin\\Default\\ProgramsPlugin directories found under your [NextPVR
data directory](QuickStart.InstalledParts).

<div class="vspace">

</div>

## Source Code

PM McBainUK via the forums if you want the source code.

<div class="vspace">

</div>

## Todo

  - Publish to Google Code Project.

<div class="vspace">

</div>

## Author(s)

Developed by [McBainUK](Profiles.McBainUK).

<div class="vspace">

</div>

## History

v1.3 (17 December 2012)

  - Fixed a bug which caused the files to be incorrectly sorted if the
    list contained different types of files.
  - Fixed a bug in the Settings screen which made the "Launch Programs
    (with a file)" list uneditable.

v1.2 (1 December 2011)

  - Added support for double clicking a program or file to launch it.
    [ref](http://forums.gbpvr.com/showthread.php?51179-Programs-plugin-request&p=424718#post424718)

v1.1 (1 February 2010)

  - Fixed a problem with using <span class="file"> inside quotes.
    [ref](http://forums.gbpvr.com/showthread.php?49158-Programs-for-NextPVR&p=402542#post402542)</span>
  - Skin update to support NextPVR 1.5.36+.
    [ref](http://forums.gbpvr.com/showthread.php?49158-Programs-for-NextPVR&p=401699#post401699)

v1.0 (1 December 2010)

  - Initial public release.

<div class="vspace">

</div>

-----

Category:[Plugin](Category.Plugin)

</div>

<span style="font-size:69%">*Page last modified on December 17, 2012, at
07:21 AM*</span>

</div>

</div>

<div id="side">

[About this Wiki](Main.HomePage)

-----

[Quick Start](QuickStart.QuickStart)

[Using NextPVR](Manual.Manual)

[Configuration](Configuration.Configuration)

[FAQ](FAQ.FAQ)

[Walkthroughs](Walkthrough.Walkthrough)

[Plugins](Plugin.Plugin)

<div class="fpltemplate">

  - [AudioAdjust](Plugin.AudioAdjust)
  - [AutoRefresh](Plugin.AutoRefresh)
  - [BlurayPlayer](Plugin.BlurayPlayer)
  - [Files](Plugin.Files)
  - [Movies](Plugin.Movies)
  - [MovieTrailers](Plugin.MovieTrailers)
  - [MusicBox4](Plugin.MusicBox4)
  - [MusicMonkey](Plugin.MusicMonkey)
  - [NetworkRecorder](Plugin.NetworkRecorder)
  - [PhotoFilter](Plugin.PhotoFilter)
  - [Programs](Plugin.Programs)
  - [ReClockOrNot](Plugin.ReClockOrNot)
  - [RSSReader](Plugin.RSSReader)
  - [SearchLite](Plugin.SearchLite)
  - [SSPlus](Plugin.SSPlus)
  - [SubMenu](Plugin.SubMenu)
  - [System](Plugin.System)
  - [TVListings](Plugin.TVListings)
  - [Universe](Plugin.Universe)
  - [VolumeOSD](Plugin.VolumeOSD)
  - [Weather](Plugin.Weather)
  - [WebRadio](Plugin.WebRadio)
  - [YouTube](Plugin.YouTube)

</div>

[Skins](Skin.Skin)

[Utilities](Utility.Utility)

[Media](Media.Media)

[Community](Community.Community)

[Hardware](Hardware.Hardware)

[Clients/Extenders](Client.Client)

<div class="vspace">

</div>

-----

[Glossary](Glossary.Glossary)

-----

[Wiki Login](Plugin.Programs?action=login)

[Page History](Plugin.Programs?action=diff)  
[Site History](Site.AllRecentChanges)

<div class="vspace">

</div>

-----

<div class="vspace">

</div>

<div>

[![Donate](http://www.gbpvr.com/donate.png
"Donate")](http://www.nextpvr.com/donate/)

</div>

<span style="font-size:83%">*Help pay the bills, and keep the project
alive\!*</span>

<span style="font-size:69%">Support NextPVR by viewing this ad</span>

</div>

</div>

</div>

<div class="clear">

</div>

</div>

<div class="container">

-----

[Back to top](#)

© 2015 NextPVR Technologies

</div>

</div>
