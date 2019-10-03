<div id="outer-wrap">

<div id="wrapper">

<div id="inner-wrap">

<div id="logo">

</div>

<div id="header-links">

<div class="navbar navbar-inverse navbar-fixed-top" role="navigation">

<div class="container">

<div class="navbar-header">

<span class="sr-only">Toggle navigation</span>
<span class="icon-bar"></span> <span class="icon-bar"></span>
<span class="icon-bar"></span>

[NextPVR](http://nextpvr.com)

</div>

<div id="navbar" class="collapse navbar-collapse">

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

# Files

<div id="alt-donate-float">

Please support ![NextPVR](pub/skins/npvr/images/logo_small_dark.png
"NextPVR") [![Please support
NextPVR](pub/skins/npvr/images/donate_small.png
"Please support NextPVR")](http://www.nextpvr.com/donate/ "Please support NextPVR")

</div>

</div>

<div id="content" class="wiki-page" role="main">

<div id="wikitext">

<div class="vspace">

</div>

<div>

![](Plugin.Files?action=download&upname=Files.jpg)
![](Plugin.Files?action=download&upname=Files2.jpg)

</div>

Files plugin is intended to:

<div class="vspace">

</div>

  - run external commands with a selected file/directory as an argument,
  - move a file/directory to predefined locations and update the NPVR
    database accordingly.

<div class="vspace">

</div>

## Downloading and Installing

The latest version of the Files plugin is v1.0.4537.beta

[Download:Files.zip](Plugin.Files?action=downloadman&upname=Files.zip)
(1021 downloads)

<div class="vspace">

</div>

  - Copy files.dll to c:\\Users\\Public\\NPVR\\Plugins\\Files or
    equivalent.
    <div class="vspace">
    </div>
  - Copy skin.xml, left.png, right.png to
    c:\\Users\\Public\\NPVR\\Skin\\Default\\Files or equivalent.
    <div class="vspace">
    </div>
  - Copy MediaInfo.dll to c:\\Program Files\\NPVR or equivalent.

<div class="vspace">

</div>

## Requirements

This plugin has been tested with nPVR v2.4.3 only. It will (probably)
not work with earlier versions.

<div class="vspace">

</div>

## Configuration

**The plugin modifies the NPVR database. Before trying it make sure to
backup the NPVR database and export recordings to restore in the case of
problems\!**

1\. Enable plugin in NPVR.

2\. Configure plugin in NPVR:

<div class="vspace">

</div>

  - Set up Commands. %fullpath%, %dir%, %fname% and %ext% in the field
    Arguments will be replaced with the actual values on execution. Each
    command can be configured to accept a directory or file. If none of
    those is ticked it will be available for the root menu folders only.
    If not more than one instance of the command is to be run (e.g. for
    transcoding) WaitCompletion tick box needs to be ticked. If HideWnd
    is ticked the command will be started without opening a window. When
    both WaitCompletion and HideWnd are ticked the last line of the
    standard output is shown in the status field.
    <div class="vspace">
    </div>
  - Set up Filters. Example: "\*.mpg|\*.ts|\*.avi". If no filters are
    defined all files are shown in the file browser.
    <div class="vspace">
    </div>
  - Set up Locations where you want to move files/directories to. They
    will also appear in the root of the file browser. The directories
    defined in the Video library are automatically included in the root.
    If Name2Title is ticked the title of the show will be prepended to
    the subtitle and the title will be set to the destination name. This
    enables manual grouping of the shows in the NPVR database to have 1
    level tree structure in the Recordings menu. If HideInRoot is ticked
    the location will not appear in the plugin root directory.

You may need to update all Locations, Commands and Filters on upgrade by
opening them in the setup dialog and selecting OK to include new options
in the configuration file.

<div class="vspace">

</div>

## Usage

Select the file/directory and then select an appropriate action.

\<Play\> brings up the commands menu.

\<Enter\> plays a file or enters a directory.

\<Esc\> exits a directory.

<div class="vspace">

</div>

## Limitations

File lists are not dynamically updated.

Dialog boxes not clickable.

<div class="vspace">

</div>

## Support

This plugin is discussed in the
<http://forums.gbpvr.com/showthread.php?52215-Files-plugin>

<div class="vspace">

</div>

## Un-installation

Remove the files copied at installation.

<div class="vspace">

</div>

## Source Code

Available on request from author.

<div class="vspace">

</div>

## Todo

Finding and fixing bugs.

<div class="vspace">

</div>

## Author(s)

Developed by [tmrt](Profiles.Tmrt?action=edit).

Skin by [Jaggy](Profiles.Jaggy?action=edit).

<div class="vspace">

</div>

## History

25 February 2011:

  - Initial public release: alpha

31 May 2012:

  - The first complete version with skin: v1.0.beta

3 June 2012:

  - Race condition bug during the move execution fixed.
  - Possibility to hide Locations from the root added.
  - Proper aborting of the move operation during the program exit.

-----

``` 
 Category:Plugin
```

</div>

<span style="font-size:69%">*Page last modified on June 03, 2012, at
01:16 PM*</span>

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

[Wiki Login](Plugin.Files?action=login)

[Page History](Plugin.Files?action=diff)  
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
