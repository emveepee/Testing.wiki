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

# Bluray Player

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

![](Plugin.BlurayPlayer?action=download&upname=BlurayPlayer.jpg)

</div>

This plugin will override the default player when selecting a Bluray
movie or ISO from the default Videos plugin in NextPVR.

When selecting an ISO, a popup will be displayed until the ISO has been
mounted (ignoring the \<DaemonToolsDelay\> setting in config.xml) and
then the appropriate player will be launched. If the ISO is a DVD, it
will play via the default DVD player once the ISO is mounted. If the ISO
or selected video is a Bluray movie, it will be played via this plugin
which utilizes a special build of the
[dslibbluray](http://forum.doom9.org/showthread.php?t=164314) project.
The main difference between this build and the original project is that
UOPs are ignored. There are also some changes to the IBDNav interface to
make NextPVR plugin integration easier.

<div class="vspace">

</div>

## Requirements

EVR: This is the only video renderer supported at the moment.

AnyDVD HD. Encrypted movies are not supported.

For java discs/menus, you need Java (any version 5-7 should work.
Version 8 is not supported):
<http://javadl.sun.com/webapps/download/AutoDL?BundleId=86895>

DaemonTools or Virtual Clone Drive for ISOs.

<div class="vspace">

</div>

## Recommended AnyDVD HD settings

### Video Bluray

"Enable Blu-ray support" checked (required).

All other settings in this screen are optional. "Remove prohibited user
operations" is not required as this build of dslibbluray ignores UOPs
anyway.

<div class="vspace">

</div>

### Video Bluray -\> Speedmenu

"Enabled with Java discs" selected. All HDMV menus should work but there
are some Java discs that may not work properly.

"Keep original menu" checked. You can select "Original menu" from the
Speedmenu once playback starts. If there is an issue playing the
original Java menu, stop/restart playback and launch the movie from the
Speedmenu selections.

<div class="vspace">

</div>

## Downloads

The latest version of the BlurayPlayer plugin is v0.0.

[Download:dslibbluray.zip](Plugin.BlurayPlayer?action=downloadman&upname=dslibbluray.zip)
(299 downloads)

[Download:BlurayPlayer.zip](Plugin.BlurayPlayer?action=downloadman&upname=BlurayPlayer.zip)
(204 downloads)

<div class="vspace">

</div>

## Installation

1\. Exit NextPVR.exe

2\. Extract dslibbluray.zip to the folder of your choice (eg: C:\\DShow
).

3\. Run C:\\DShow\\dslibbluray\\register.bat (Vista+ users must right
click and select "Run as administrator").

4\. Extract BlurayPlayer.zip to your NPVR data folder

5\. Start NextPVR.exe, right click anywhere in the window and select
"Settings".

6\. Go to "Plugins" -\> "BlurayPlayer" and configure decoders/options
(see below).

<div class="vspace">

</div>

## Configuration

<div>

![](Plugin.BlurayPlayer?action=download&upname=BlurayPlayerConfiguration.png)

</div>

<div class="vspace">

</div>

### Prefered decoders

Select your preferred video and audio decoders as well as your preferred
audio renderer. Video decoders must support MPEG2, H.264 and VC-1.

<div class="vspace">

</div>

### General

"Use chapter skipping": Currently ignored. Skip will use chapter
skipping, FF/Rew (short skips) will skip forward 60 seconds and backward
30 seconds.

"Use Fast Play": Currently ignored.

"Notify AutoRefresh": If checked will send a notification in NextPVR of
the frame rate on title changes. If the AutoRefresh plugin is installed,
it will respond to this notification.

<div class="vspace">

</div>

### Cyberlink Settings Tweaker

Allows you to set the default settings for the Cyberlink Video decoders
for use in NextPVR (globally).

<div class="vspace">

</div>

### LAV Video Settings

Allows you to set the H/W acceleration used by the LAV Video Decoder
when playing Blurays via this plugin.

If different from your normal LAV Video setting, this will set the video
decoder to the selected mode before the Bluray video starts. When
playback is complete, your previous setting will be restored.

<div class="vspace">

</div>

## Special Keymappings

ESC : Launches the Top Menu, it does not exit the player and return to
NextPVR. To stop playback and return to NextPVR, press stop at anytime.

Blue: Launches/Closes the Popup Menu during playback (if the disc
supports it).

<div class="vspace">

</div>

## Support

This plugin is discussed in the [Plugin & Skin support
forum](http://forums.gbpvr.com/forumdisplay.php?51-Add-ons-3rd-party-plugins-utilities-and-skins)

<div class="vspace">

</div>

## Un-installation

1\. Exit NextPVR.exe

2\. Delete the BlurayPlayer folder from your NPVR Data\\Plugins folder.

3\. Run C:\\DShow\\dslibbluray\\unregister.bat (Vista+ users must right
click and select "Run as administrator").

4\. Delete the dslibbluray folder.

<div class="vspace">

</div>

## Source Code

Contact [whurlston](http://forums.gbpvr.com/member.php?11274-whurlston)
to request copies of the source code.

<div class="vspace">

</div>

## Todo

Get some type of overlay working so we can display messages from
NextPVR.

Implement Fast Play / selectable skipping mode.

Test PIP.

Test 3D titles.

<div class="vspace">

</div>

## Author(s)

Plugin developed by
[whurlston](http://forums.gbpvr.com/member.php?11274-whurlston).  
Original dslibbluray and EVRMixer filters developed by cb2000 and dukey
of doom9.

<div class="vspace">

</div>

## History

<div class="vspace">

</div>

-----

Category:[Plugin](Category.Plugin)

</div>

<span style="font-size:69%">*Page last modified on July 09, 2014, at
12:09 AM*</span>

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

[Wiki Login](Plugin.BlurayPlayer?action=login)

[Page History](Plugin.BlurayPlayer?action=diff)  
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
