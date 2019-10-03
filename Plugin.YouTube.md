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

# You Tube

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

![](Plugin.YouTube?action=download&upname=YouTube-plugin.jpg)

</div>

This plugin allows you to watch YouTube videos on almost any NextPVR 3.x
client. Features include:

<div class="vspace">

</div>

  - Completely customizable lists
  - Ability to buffer videos to disk in MPEG-TS format.
  - Automatic cleanup of buffer files.
  - Ability to select prefered streams.
  - Honors NextPVR's \<HideDotDot\> setting.
  - Watch YouTube trailers from mvallevand's [SearchLite
    plugin](Plugin.SearchLite).

Requirements:

<div class="vspace">

</div>

  - NextPVR 3.x (.Net 4.0 editions)
  - Updated ffmpeg (any static 32 bit build from 2011 or newer) which
    can be downloaded from [Zeranoe's FFmpeg
    Builds](http://ffmpeg.zeranoe.com/builds/)

<div class="vspace">

</div>

## Downloading and Installing

Download:
[YouTube.zip](Plugin.YouTube?action=downloadman&upname=YouTube.zip) (35
KB, 747 downloads)

<div class="vspace">

</div>

### Installation

Extract the zip's contents into NextPVR's [Data
Directory](QuickStart.InstalledParts#datadirectory).

If you are installing to a client in a client/server setup, you will
need to copy the "web\\public\\youtube" folder to the same relative
location in your server's web folder. This only needs to be done once,
not after every client install. The entire plugin does not need to be
installed to headless servers, only the contents of the web folder.

<div class="vspace">

</div>

### Activation

Start NextPVR. Right mouse click and select "Settings". Select "Plugins"
in the left hand menu. Check the box for "YouTube" on the right hand
screen. Configure YouTube (see Configuration section).

<div>

![](Plugin.YouTube?action=download&upname=YouTube-enableplugin.jpg)

</div>

<div class="vspace">

</div>

## Configuration

### General Settings

<div>

![](Plugin.YouTube?action=download&upname=YouTube-settingsgeneral.jpg)

</div>

<div class="vspace">

</div>

  - **Show Image Reflection** (disabled by default): This will show a
    reflection below the Menu/Video thumbnails.
    <div class="vspace">
    </div>
  - **Show Image At Angle** (disabled by default): This will show the
    Menu/Video thumbnails angled away from you.

<div class="indent">

![](Plugin.YouTube?action=download&upname=YouTube-prettythumbs.jpg)

</div>

<div class="vspace">

</div>

  - **Show List On Right** (disabled by default): In List View, metadata
    will be displayed on the left of the screen and the video list will
    be displayed on the right.
    <div class="vspace">
    </div>
  - **NMT Mode Always On** (disabled by default): PC clients will act
    like NMT clients. Instead of playing videos directly from the web,
    they will be buffered to disc as MPEG-TS first. The buffer NextPVR's
    Live TV Buffer setting for \* the location. This option requires
    ffmpeg if it is enabled. *Note: When enabled, only MP4 streams from
    your prefered streams list will be used.*
    <div class="vspace">
    </div>
  - **Signature Decoding URL**: Some videos will have an encrypted
    signature that needs to be decrypted before YouTube will send the
    video file. Signature decryption is done by this plugin in an addon
    to NEWA. By default, the signature decryption URL will be detected
    when the plugin is first configured. For PC clients, it will use the
    URL of the server by default.
    <div class="vspace">
    </div>
  - **Auto Update Signature Decoding** (enabled by default): When
    enabled, the plugin's NEWA addon will periodically check the open
    source [YouTube-DL project](http://rg3.github.io/youtube-dl/) for
    updates to their signature decryption routine and apply them to this
    plugin's signature decryption.

<div class="vspace">

</div>

### Menu Items Settings

<div>

![](Plugin.YouTube?action=download&upname=YouTube-settingsmenu.jpg)

</div>

<div class="vspace">

</div>

### Stream Preference Settings

<div>

![](Plugin.YouTube?action=download&upname=YouTube-settingsstreams.jpg)

</div>

2D Stream lists with approximate bitrate (when known)

| Stream ID | Description | Video Size            | Container | Bitrate      |
| --------- | ----------- | --------------------- | --------- | ------------ |
| 5         | small       | 320x240               | FLV       |              |
| 17        | small       | 176x144               | 3GP       |              |
| 18        | medium      | 640x360               | MP4       | 480578 bps   |
| 22        | hd720       | 1280x720              | MP4       | 2158900 bps  |
| 34        | medium      | 640x360               | FLV       |              |
| 35        | large       | 854x480               | FLV       |              |
| 36        | small       | 320x240               | 3GP       |              |
| 37        | hd1080      | 1920x1080             | MP4       | 3752875 bps  |
| 38        | 2k/4k       | 2048x1536 / 3840x2160 | MP4       | 34321507 bps |
| 43        | medium      | 640x360               | WEBM      | 352708 bps   |
| 44        | large       | 854x480               | WEBM      | 2030027 bps  |
| 45        | hd720       | 1280x720              | WEBM      | 1397982 bps  |
| 46        | hd1080      | 1920x1080             | WEBM      | 2762511 bps  |

3D Stream lists

| Stream ID | Description | Video Size | Container |
| --------- | ----------- | ---------- | --------- |
| 82        | medium      | 640x360    | MP4       |
| 83        | large       | 854x480    | MP4       |
| 84        | hd720       | 1280x720   | MP4       |
| 85        | hd1080      | 1920x1080  | MP4       |
| 100       | medium      | 640x360    | WEBM      |
| 101       | large       | 854x480    | WEBM      |
| 102       | hd720       | 1280x720   | WEBM      |

<div class="vspace">

</div>

## Un-installation

Delete the following folders in your NextPVR data folder:

  - Media\\YouTube
  - Plugins\\YouTube
  - Skins\\Default\\YouTube
  - web\\public\\youtube

<div class="vspace">

</div>

## Support

For help, discussion, or reporting any issues with this plugin, please
use the [3rd Party
Plugins](http://forums.gbpvr.com/forumdisplay.php?51-Add-ons-3rd-party-plugins-utilities-and-skins)
area of the NextPVR forum.

<div class="vspace">

</div>

## Source Code

Available soon.

<div class="vspace">

</div>

## Author(s)

Main development by
[whurlston](http://forums.gbpvr.com//member.php?11274-whurlston) with
signature decryption auto updater by
[UncleJohnsBand](http://forums.gbpvr.com//member.php?2646-UncleJohnsBand)

<div class="vspace">

</div>

-----

Category:[Plugin](Category.Plugin)

</div>

<span style="font-size:69%">*Page last modified on October 15, 2013, at
07:40 PM*</span>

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

[Wiki Login](Plugin.YouTube?action=login)

[Page History](Plugin.YouTube?action=diff)  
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
