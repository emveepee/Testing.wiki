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

# Auto Refresh

<div id="alt-donate-float">

Please support ![NextPVR](pub/skins/npvr/images/logo_small_dark.png
"NextPVR") [![Please support
NextPVR](pub/skins/npvr/images/donate_small.png
"Please support NextPVR")](http://www.nextpvr.com/donate/ "Please support NextPVR")

</div>

</div>

<div id="content" class="wiki-page" role="main">

<div id="wikitext">

If the content rate (in frames per second) of your media does not match
a multiple of the refresh rate (in hertz) of your video output, then you
may notice video playback juddering or stuttering.

AutoRefresh uses [MediaInfo](http://mediainfo.sourceforge.net) to
inspect the frame rate of your media (just before playback begins) and
then sets your video output to a suitable matching refresh rate.

<div class="vspace">

</div>

## Downloading and Installing

Download:
[AutoRefresh.zip](Plugin.AutoRefresh?action=downloadman&upname=AutoRefresh.zip)
(1.2 MB, 2125 downloads)

To install, simply extract the zip's contents into NextPVR's [Data
Directory](QuickStart.InstalledParts#datadirectory).

(For NPVR 2.6, you must use
[AutoRefresh-NPVR2.zip](Plugin.AutoRefresh?action=downloadman&upname=AutoRefresh-NPVR2.zip)
instead)

<div class="vspace">

</div>

## Requirements

You must be using a NextPVR video renderer that is compatible with
having its refresh rate changed dynamically. EVR is known to work well.

<div class="vspace">

</div>

## Configuration

All settings for the plugin can be configured using NextPVR's Settings
dialog (right-click, and select Settings). These settings are written to
\\Plugins\\AutoRefresh\\AutoRefresh.xml.

<div class="vspace">

</div>

<div>

[![](Plugin.AutoRefresh?action=download&upname=AutoRefresh-Configuration.png)](Plugin.AutoRefresh?action=imagelink&i=AutoRefresh-Configuration.png)

</div>

**Monitor Settings:**

<div class="vspace">

</div>

  - **Enable content rate detection and automatic refresh rate
    switching** - enables or disables the plugin.
  - **Restore desktop refresh rate whenever video playback ends** - if
    selected, the display will return to the refresh rate selected under
    Desktop whenever video playback ends.

You can configure a range of content rate/monitor refresh rate pairings.
Any rates chosen must match those available for your video card/display
device. There are three special options:

<div class="vspace">

</div>

  - **Desktop/NPVR (no video playing)** - specifies a rate to use when
    not playing video. The plugin can switch to this rate when a video
    ends if the **Restore desktop** option (above) is selected.
  - **Default/Live TV/unknown** - specifies the default media refresh
    rate, which is usually selected for Live TV (as MediaInfo cannot
    detect this), or other unknown or unusual media files.
  - **Blu-ray discs/folders (index.bdmv)** - specifies the refresh rate
    to use when playing Blu-ray discs or folder rips.

If you have a multi-monitor setup, then you can also select which
monitor any refresh rate changes will affect. Monitor 0 is the default
(and primary) as seen by Windows.

If you have media files containing frame rates different to those
configurable in the Settings dialog, then you can add a custom rate for
them by editing AutoRefresh.xml and adding extra `RefreshRate` elements,
for example:

<div class="vspace">

</div>

<div id="sourceblock1" class="sourceblock">

<div class="sourceblocktext">

<div class="xml">

<span class="sc3"><span class="re1">\<RefreshRate</span>
<span class="re0">content</span>=<span class="st0">"15.000"</span><span class="re2">\></span></span>30<span class="sc3"><span class="re1">\</RefreshRate<span class="re2">\></span></span></span>

</div>

</div>

<div class="sourceblocklink">

</div>

</div>

**Forcing a Redraw:**

On some systems, you may find NextPVR does not redraw its interface if a
refresh rate change occurs at the end of video playback. You can edit
the following AutoRefresh.xml entry to specify a time (in milliseconds)
to wait - after playback ends and the refresh rate is changing - before
requesting NextPVR to do a redraw.

<div class="vspace">

</div>

<div id="sourceblock2" class="sourceblock">

<div class="sourceblocktext">

<div class="xml">

<span class="sc3"><span class="re1">\<ForceRepaintWaitTimeMS<span class="re2">\></span></span></span>2500<span class="sc3"><span class="re1">\</ForceRepaintWaitTimeMS<span class="re2">\></span></span></span>

</div>

</div>

<div class="sourceblocklink">

</div>

</div>

**Manual Overrides:**

There may be times when MediaInfo incorrectly detects framerates, or
when you wish to use an alternative rate (for instance if using ReClock
and 23.976fps is desired with NTSC DVDs rather than 29.970fps).

You can manually override the detected framerate by including either a
`<videoname>.autorefresh` file or a `folder.autorefresh` file, the
latter allowing you to apply a single override to an entire folder of
videos at once.

The override file should include a single line of text stating the
framerate, for example: `23.976`

<div class="vspace">

</div>

## Using the Plugin

AutoRefresh runs automatically, detecting and switching refresh rates
just before any video playback begins. On some digital displays or TVs
you may notice a small delay or screen-blackout while this happens.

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

To uninstall the plugin, simply remove the AutoRefresh folder from
\\Plugins. You can temporarily disable the plugin by renaming
\\Plugins\\AutoRefresh to \\Plugins\\\_AutoRefresh (adding the
underscore).

<div class="vspace">

</div>

## Author(s)

Developed by [imilne](http://forums.gbpvr.com/member.php?17405-imilne).
The source code for the AutoRefresh plugin is available upon request.

<div class="vspace">

</div>

## History

2014-05-03 : v3.14.05.03

  - Added an extra setting so that the desktop rate can be set
    independently of any media playback rates

2013-10-27 : v3.13.10.27

  - Added support for specifying which monitor to use in multi-monitor
    setups

2013-10-11 : v3.13.10.11

  - Updated for NextPVR 3 (and .NET 4) compatibility
  - Fixed a minor issue with unnecessary refresh changes when playing
    music

2012-12-21 : v2.12.12.21

  - Settings are now stored in /Plugins/AutoRefresh/AutoRefresh.xml
    rather than config.xml
  - Updated MediaInfo to version 0.7.61
  - Added an additional option to control how much logging is produced
  - Added functionality to support changing refresh rates when called by
    the MovieTrailers plugin
  - Added EventBus handling for AUTOREFRESH\_PATH and
    AUTOREFRESH\_FRAMERATE

2012-04-13 : v2.12.04.13

  - Added a specific override setting for blu-ray discs (or folder rips)

2012-02-18 : v2.12.02.18

  - Fixed a problem that stopped AutoRefresh working with the YouTube
    plugin

2011-09-25 : v2.11.09.25

  - Added support for additional refresh rates
  - Added support for ForceRepaintWaitTimeMS in config.xml
  - Added support for overriding video rates via .autorefresh files on
    disk

2011-09-07

  - Initial public release for alpha feedback

-----

Category:[Plugin](Category.Plugin)

</div>

<span style="font-size:69%">*Page last modified on May 03, 2014, at
06:31 AM*</span>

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

[Wiki Login](Plugin.AutoRefresh?action=login)

[Page History](Plugin.AutoRefresh?action=diff)  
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
