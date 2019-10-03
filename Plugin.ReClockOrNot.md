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
  - [About](http://www.nextpvr.com/#about)
  - [Donate](http://nextpvr.com/donate.html)
  - [Contact](http://www.nextpvr.com/#contact)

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

# Re Clock Or Not

<div id="alt-donate-float">

Please support ![NextPVR](pub/skins/npvr/images/logo_small_dark.png
"NextPVR") [![Please support
NextPVR](pub/skins/npvr/images/donate_small.png
"Please support NextPVR")](http://www.nextpvr.com/donate/ "Please support NextPVR")

</div>

</div>

<div id="content" class="wiki-page" role="main">

<div id="wikitext">

NextPVR uses transport stream files (.ts) for its Live TV and
recordings. If more than one audio codec is selected in the [Decoders
Settings](Configuration.Decoders) tab, perhaps because you have some TV
channels with MPEG audio and others with AC3 audio, then
[ReClock](http://forum.slysoft.com/forumdisplay.php?f=85) will no longer
function correctly. This is because it can only work with one audio
decoder at a time, but NextPVR must add all the enabled decoders to the
playback graph because it doesn't know in advance which ones will
actually be required.

ReClockOrNot is a small plugin that works around this situation by
disabling ReClock whenever a .ts file is in use, but keeping it active
for all other video files.

<div class="vspace">

</div>

## Downloading and Installing

The latest version of the ReClockOrNot plugin is v2.12.01.04, released
on January 4th, 2012.

Download:
[ReClockOrNot.zip](Plugin.ReClockOrNot?action=downloadman&upname=ReClockOrNot.zip)
(13 KB, 596 downloads)

To install, simply extract the zip's contents into NextPVR's [Data
Directory](QuickStart.InstalledParts#datadirectory).

(For NPVR 2.6, you must use
[ReClockOrNot-NPVR2.zip](Plugin.ReClockOrNot?action=downloadman&upname=ReClockOrNot-NPVR2.zip)
instead)

<div class="vspace">

</div>

## Requirements

This plugin requires ReClock to be installed.

<div class="vspace">

</div>

## Configuration

For ReClockOrNot to work correctly, you must tell ReClock to **never
load** NextPVR automatically. To do this, ensure that your ReClock
settings match those highlighted in the image below.

ReClockOrNot will work automatically for .ts files and any other video
file type played by NextPVR(mkv, mp4, avi, etc). If you also wish to use
[ReClock](http://forum.slysoft.com/forumdisplay.php?f=85) for DVD
playback, then you must change the audio renderer within the [DVD
Settings](Configuration.DVD) tab to "ReClock Audio Renderer".

<div class="vspace">

</div>

<div>

![](Plugin.ReClockOrNot?action=download&upname=ReClockOrNot-ReClock.png)

</div>

You can also - optionally - provide two batch files in the plugin's
installation directory: SetDefault.bat and SetReClock.bat. If found,
they will be run whenever ReClockOrNot changes the audio renderer and
can be used to make any further tweaks you might want, such as changing
the settings for an audio decoder based on whether it is being used for
Live TV (without ReClock) or videos (with ReClock).

<div class="vspace">

</div>

## Support

This plugin is discussed here:
<http://forums.gbpvr.com/showthread.php?50920-ReClockOrNot-Support-Thread>

<div class="vspace">

</div>

## Un-installation

To remove ReClockOrNot, simply delete the ReClockOrNot directory from
within /Plugins.

<div class="vspace">

</div>

## Source Code

The source code for the ReClockOrNot plugin is available on request by
sending a PM to
[imilne](http://forums.gbpvr.com//member.php?17405-imilne).

<div class="vspace">

</div>

## Author(s)

Developed by [imilne](http://forums.gbpvr.com//member.php?17405-imilne)

<div class="vspace">

</div>

## History

2013-10-11 : v3.13.10.11

  - Updated for NextPVR 3 (and .NET 4) compatibility

2012-01-04 : v2.12.01.04

  - Added support for running batch files on decoder change

2011-03-26 : v2.11.03.26

  - Initial public release

<div class="vspace">

</div>

-----

Category:[Plugin](Category.Plugin)

</div>

<span style="font-size:69%">*Page last modified on October 11, 2013, at
08:37 AM*</span>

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

[Wiki Login](Plugin.ReClockOrNot?action=login)

[Page History](Plugin.ReClockOrNot?action=diff)  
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
