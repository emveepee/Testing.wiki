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

# Network Recorder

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

![](Plugin.NetworkRecorder?action=download&upname=NetworkRecorder.jpg)

</div>

Network Tuner plugin for NextPVR. Allows you to use network tuners
designed for SageTV and also remote NextPVR installations.

<div class="vspace">

</div>

<div class="toc">

<span id="toc"></span>**On this page...**
([hide](javascript:toggle\('tocid'\);))

  - [Downloading](#toc1)
  - [Supported network tuners](#toc2)
  - [Requirements](#toc3)
  - [Step-by-Step Installation](#toc4)
  - [Installation](#toc5)
  - [Configuration](#toc6)
      - [NetworkRecorder.xml](#toc7)
      - [Adding Channels](#toc8)
  - [Support](#toc9)
  - [Un-installation](#toc10)
  - [Todo](#toc11)
  - [Author](#toc12)
  - [History](#toc13)

</div>

<div class="vspace">

</div>

## <span id="toc1"></span> Downloading

The latest version of the NetworkRecorder plugin is v0.0.

[Download:NetworkRecorder.7z](Plugin.NetworkRecorder?action=downloadman&upname=NetworkRecorder.7z)
(4111 downloads)

[Download:NetTarget.7z](Plugin.NetworkRecorder?action=downloadman&upname=NetTarget.7z)
(1742 downloads)

<div class="vspace">

</div>

## <span id="toc2"></span> Supported network tuners

|                             |                                                                                                                                           |                                                                             |
| :-------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------- |
| **Name**                    | **Use**                                                                                                                                   | **Website**                                                                 |
| SageGraphRecorder           | Firewire tuning and other local or remote Direct Show Graphs not supported by NextPVR. Note your graph must be able to create a .ts file. | [nolberger.se](http://www.nolberger.se/Sage/GraphRecorder/)                 |
| SageDCT                     | Ceton InfiniTV, also Hauppauge and HDHR Prime CableCard devices                                                                           | [babgvant.com](http://babgvant.com/files/folders/sagetools/entry19846.aspx) |
| SageMCTuner                 | Any tuner supported by Windows Media Center.                                                                                              | [babgvant.com](http://babgvant.com/files/folders/sagetools/entry14737.aspx) |
| r5000 devices               | r5000 devices.                                                                                                                            | [nextcomwireless.com](http://www.nextcomwireless.com/)                      |
| Another instance of NextPVR | Connect to a second copy NextPVR running on your network.                                                                                 |                                                                             |

<div class="vspace">

</div>

## <span id="toc3"></span> Requirements

This plugin requires at minimum NextPVR v2.2.4.

<div class="vspace">

</div>

## <span id="toc4"></span> Step-by-Step Installation

User dljones8053 submitted this guide for installation of the HDHR Prime
with NetworkRecorder including some useful screenshots of how to setup
SageDCT. **NextPVR has NATIVE support for the Prime now**, but these
instructions should work for any device supported bt SageDCT such as the
Ceton Infinity

[Download:How\_to\_get\_HDHomeRun\_Prime\_to\_work\_on\_NextPVR.pdf](Plugin.NetworkRecorder?action=downloadman&upname=How_to_get_HDHomeRun_Prime_to_work_on_NextPVR.pdf)
(7074 downloads)

<div class="vspace">

</div>

## <span id="toc5"></span> Installation

No installer, just extract and copy the dll into
Plugins\\NetworkRecorder under the [NextPVR data
directory](QuickStart.InstalledParts#datadirectory).

<div class="vspace">

</div>

1.  Make a backup copy of npvr.db3 in case you need to start from
    scratch.
2.  Stop the [NextPVR Recording Service](QuickStart.InstalledParts).
3.  Copy NetworkRecorder.xml (as configured below) into the
    Plugins\\NetworkRecorder folder.
4.  Start NextPVR and add the device.
5.  Exit NextPVR (optional).
6.  Restart the [NextPVR Recording Service](QuickStart.InstalledParts).

<div class="vspace">

</div>

## <span id="toc6"></span> Configuration

Edit the NetworkRecorder.xml file, add one \<NetworkRecorder\> block per
device. If you modify the xml file you will need to restart the [NextPVR
Recording Service](QuickStart.InstalledParts) for the changes to take
place.

[Download:NetworkRecorderXML.zip](Plugin.NetworkRecorder?action=downloadman&upname=NetworkRecorderXML.zip)

<div class="vspace">

</div>

<div id="sourceblock1" class="sourceblock">

<div class="sourceblocktext">

<div class="xml">

<span class="sc3"><span class="re1">\<?xml</span>
<span class="re0">version</span>=<span class="st0">"1.0"</span><span class="re2">?\></span></span>  
<span class="sc3"><span class="re1">\<Settings<span class="re2">\></span></span></span>  
 
<span class="sc3"><span class="re1">\<PluginSettings<span class="re2">\></span></span></span>  
   
<span class="sc3"><span class="re1">\<NetworkRecorder<span class="re2">\></span></span></span>  
     
<span class="sc3"><span class="re1">\<FriendlyName<span class="re2">\></span></span></span>Graph
Recorder<span class="sc3"><span class="re1">\</FriendlyName<span class="re2">\></span></span></span>  
     
<span class="sc3"><span class="re1">\<host<span class="re2">\></span></span></span>127.0.0.1<span class="sc3"><span class="re1">\</host<span class="re2">\></span></span></span>  
     
<span class="sc3"><span class="re1">\<port<span class="re2">\></span></span></span>6969<span class="sc3"><span class="re1">\</port<span class="re2">\></span></span></span>  
     
<span class="sc3"><span class="re1">\<delay<span class="re2">\></span></span></span>2000<span class="sc3"><span class="re1">\</delay<span class="re2">\></span></span></span>  
   
<span class="sc3"><span class="re1">\</NetworkRecorder<span class="re2">\></span></span></span>  
 
<span class="sc3"><span class="re1">\</PluginSettings<span class="re2">\></span></span></span>  
<span class="sc3"><span class="re1">\</Settings<span class="re2">\></span></span></span>

</div>

</div>

<div class="sourceblocklink">

</div>

</div>

<div class="vspace">

</div>

### <span id="toc7"></span> NetworkRecorder.xml

The following options can be added in NetworkRecorder.xml

\<SocketOpen\>true\</SocketOpen\>  
Keep the socket to the network encoder open while recording (use with
r5000 devices)

\<RollingFile\>true\</RollingFile\>  
Use NextPVR style live tv file (ie, uses NextPVR TS Writer in the
graph).

\<h264Mode\>2\</h264Mode\>  
0 - Standard MPEG2  
1 - h264 video  
2 - h264 video if channel name ends with "HD" ie. CNNHD

\<RecordingsReplace\>before?after\</RecordingsReplace\>  
\<LiveReplace\>before?after\</LiveReplace\>  
Replace text "before" in source with "after" in destination filenames.
Example
\<RecordingsReplace\>C:\\Recordings?\\\\192.168.1.1\\MyRecordings\</RecordingsReplace\>

\<RemoteNPVR\>true\</RemoteNPVR\>  
Create Recordings from another NextPVR setup on your local network.

\<stream\>true\</stream\>  
Use http streaming for NetTarget

**If you copy an existing entry in an existing NetworkRecord.xml file
<span style="font-size:120%">DO NOT</span> copy the id= or instance=
portions.**

<div class="vspace">

</div>

### <span id="toc8"></span> Adding Channels

Channels can either be added manually one at a time or you can import a
list from Schedules Direct or an XMLTV files. - Right click the Import
Menu to Select/Deselect All

It is best to configure all the channels for one NetworkRecorder first.
Then when you edit the next recorder you will be able to copy the
channels onto the second tuner

Once the channels are added configure the visual channel in the Channel
Windows of config. Use the Bulk Map feature to merge same-named
channels.

<div class="vspace">

</div>

## <span id="toc9"></span> Support

This plugin is discussed in the [Plugin & Skin support
forum](http://forums.gbpvr.com/forumdisplay.php?f=17).

<div class="vspace">

</div>

## <span id="toc10"></span> Un-installation

Remove folder Plugins\\NetworkRecorder. **Note that old tuners are not
removed by NextPVR.**

<div class="vspace">

</div>

## <span id="toc11"></span> Todo

  - Create installer.
  - Create settings dialog to configure XML file.

<div class="vspace">

</div>

## <span id="toc12"></span> Author

Developed by [mvallevand](Profiles.Mvallevand?action=edit).

<div class="vspace">

</div>

## <span id="toc13"></span> History

v0.1 16 Sept 2011

  - changes for http streaming
  - added NetTarget support

v0.0 (29 August 2011)

  - Initial public beta release

<div class="vspace">

</div>

-----

Category:[Plugin](Category.Plugin) [Tuning](Category.Tuning)

</div>

<span style="font-size:69%">*Page last modified on May 17, 2013, at
01:03 AM*</span>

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

[Wiki Login](Plugin.NetworkRecorder?action=login)

[Page History](Plugin.NetworkRecorder?action=diff)  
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
