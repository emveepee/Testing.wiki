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

# Audio Adjust

<div id="alt-donate-float">

Please support ![NextPVR](pub/skins/npvr/images/logo_small_dark.png
"NextPVR") [![Please support
NextPVR](pub/skins/npvr/images/donate_small.png
"Please support NextPVR")](http://www.nextpvr.com/donate/ "Please support NextPVR")

</div>

</div>

<div id="content" class="wiki-page" role="main">

<div id="wikitext">

For details on AudioAdjust, please see the following forum thread:

<http://forums.gbpvr.com/showthread.php?48354-Request-Possibility-to-switch-Audio-Renderer-on-the-fly&p=414669#post414669>

<div class="vspace">

</div>

## Downloading and Installing

Download:
[AudioAdjust.zip](Plugin.AudioAdjust?action=downloadman&upname=AudioAdjust.zip)
(11 KB, 637 downloads)

To install, simply extract the zip's contents into NextPVR's [Data
Directory](QuickStart.InstalledParts#datadirectory).

<div class="vspace">

</div>

## Configuration

To use it, copy/paste - and edit - the following into the PluginSettings
section of config.xml:

Code:

\<AudioAdjust\>

``` 
  <Videos>
    <Renderer>Default</Renderer>
    <Renderer>HDMI HD Audio Output</Renderer>
    <Renderer>SPDIF Digital Output</Renderer>
  </Videos>
```

\</AudioAdjust\>

You need to provide a list of renderers that you want to toggle through.
I've just made up the ones above, but any you include must match the
names listed by NPVR when you look at the Decoders tab in Settings. If
you're not sure, set it using the GUI, then look at what was written in
/Settings/Renderers/AudioRenderer in config.xml - that's the text you
want.

To do the actual toggling, make sure a video is playing, then press F4
(the music hotkey). Obviously, restart the video to have the change take
effect.

<div class="vspace">

</div>

## Support

For help, discussion, or reporting any issues with this plugin, please
use the [3rd Party
Plugins](http://forums.gbpvr.com/forumdisplay.php?51-Add-ons-3rd-party-plugins-utilities-and-skins)
area of the NextPVR forum.

<div class="vspace">

</div>

## Un-installation

To uninstall the plugin, simply remove the AudioAdjust folder from
\\Plugins. You can temporarily disable the plugin by renaming
\\Plugins\\AudioAdjust to \\Plugins\\\_AudioAdjust (adding the
underscore).

<div class="vspace">

</div>

## Author(s)

Developed by [imilne](http://forums.gbpvr.com/member.php?17405-imilne).
The source code for the AudioAdjust plugin is available upon request.

<div class="vspace">

</div>

## History

2013-10-11 : v3.13.10.11

  - Updated for NextPVR 3 (and .NET 4) compatibility

2011-07-16 : v2.11.07.16

  - Initial public release

Category:[Plugin](Category.Plugin)

</div>

<span style="font-size:69%">*Page last modified on October 11, 2013, at
03:29 AM*</span>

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

[Wiki Login](Plugin.AudioAdjust?action=login)

[Page History](Plugin.AudioAdjust?action=diff)  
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
