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

# Web Radio

<div id="alt-donate-float">

Please support ![NextPVR](pub/skins/npvr/images/logo_small_dark.png
"NextPVR") [![Please support
NextPVR](pub/skins/npvr/images/donate_small.png
"Please support NextPVR")](http://www.nextpvr.com/donate/ "Please support NextPVR")

</div>

</div>

<div id="content" class="wiki-page" role="main">

<div id="wikitext">

The plugin will natively play Web Radio streams in the Windows Media
format. With an external player like VLC, Winamp or mPlayer it will play
almost any streaming format. Streaming Radio to PopCorn Hour NMT devices
and the Hauppauge MVP is also supported.

**Web Radio - Main Menu**  
**Radio Station Detail View**  
**DVB Radio**  

<div class="vspace">

</div>

## Features

  - Menu for Last Played Station
  - Add to Favourites with Recording Button (Ctrl-K) when playing a
    Station
  - Edit Favourites Menu. Sort stations, edit metadata and assign icon.
  - Add favourites online and play them locally.
  - Play favourites saved with GBPVR's Net Radio
  - Play Digital (DVB,QAM,ATSC) Radio
  - User Menu allows you to add you own Menu Icons, eg your DVB radio
    file, your M3U Playlist, your "country selection" etc.
  - Shows Now Playing in Web Radio and other screens.
  - Use several external players for playing most streamtypes.
  - Supports most streamtypes, WMA, ASX, MP3, M3U, PLS, OGG, AAC with
    VLC and Real Audio with mPlayer
  - Supports playing of Sirius Radio online content (subscription
    required) using SiriusStreamer utility
  - Built in stream support for MVP and PCH is enabled by built-in
    "UbuStream Lite" function.
    <div class="vspace">
    </div>
  - Choose from many Radio Stations in menus
  - RadioTime - 60.000+ stations
  - Mikes - 5.000+ stations
  - Penbex - 10.000+ stations
  - Reciva - 16.000+ stations
  - Shoutcast - 30.000+ stations
  - IceCast - 2.400+ stations
  - Sirius Radio - 100+ stations
  - RSS Podcasts

<div class="vspace">

</div>

## Supported and tested External Players

  - VideoLan player, VLC version 1.0.1 or higher
    (<http://www.videolan.org/vlc/download-windows.html>)
  - Winamp player, version 5.x or higher
    (<http://www.winamp.com/player>)
  - mPlayer, version x.x or higher
    (<http://www.mplayerhq.hu/design7/dload.html>)
  - Screamer Radio, Bass player
    (<http://www.screamer-radio.com/download/>)
  - Internal mp3 player

<div class="vspace">

</div>

## Configuration of External Players and Icon Directory

Below "nodes" are inserted into \<PluginSettings\> section in config.xml
by the installer.  
The \<player\> "node" can be configured to almost any external command
line driven player of your choice.

This information is stored in WebRadio.xml

<div class="vspace">

</div>

<div id="sourceblock1" class="sourceblock">

<div class="sourceblocktext">

<div class="xml">

 

</div>

</div>

<div class="sourceblocklink">

</div>

</div>

**Temp Directory**  
Web Radio will require a directory where it will cache Radio Station
menus. In order of selection

1\. Taken from the WebRadioxml ie \<Cache\>C:\\Some Folder\</Cache\>  
2\. C:\\temp  
3\. The configured Windows Temp folder  

<div id="sourceblock2" class="sourceblock">

<div class="sourceblocktext">

<div class="xml">

<span class="sc3"><span class="re1">\<?xml</span>
<span class="re0">version</span>=<span class="st0">"1.0"</span><span class="re2">?\></span></span>  
<span class="sc3"><span class="re1">\<settings<span class="re2">\></span></span></span>  
 
<span class="sc3"><span class="re1">\<PluginSettings<span class="re2">\></span></span></span>  
   
<span class="sc3"><span class="re1">\<WebRadio<span class="re2">\></span></span></span>  
     
<span class="sc3"><span class="re1">\<StationFile<span class="re2">\></span></span></span>C:\\Users\\Public\\NPVR\\Plugins\\WebRadio\\RadioStations.xml<span class="sc3"><span class="re1">\</StationFile<span class="re2">\></span></span></span>  
     
<span class="sc3"><span class="re1">\<MyRadioStations<span class="re2">\></span></span></span>C:\\Users\\Public\\NPVR\\Plugins\\WebRadio\\MyRadioStations.xml<span class="sc3"><span class="re1">\</MyRadioStations<span class="re2">\></span></span></span>  
     
<span class="sc3"><span class="re1">\<IconDirectory<span class="re2">\></span></span></span>C:\\Users\\Public\\NPVR\\Media\\RadioLogos\\<span class="sc3"><span class="re1">\</IconDirectory<span class="re2">\></span></span></span>  
     
<span class="sc3"><span class="re1">\<vlc<span class="re2">\></span></span></span>C:\\Program
Files\\VideoLAN\\VLC\\vlc.exe<span class="sc3"><span class="re1">\</vlc<span class="re2">\></span></span></span>  
     
<span class="sc3"><span class="re1">\<player<span class="re2">\></span></span></span>C:\\Program
Files\\VideoLAN\\VLC\\vlc.exe<span class="sc3"><span class="re1">\</player<span class="re2">\></span></span></span>  
      <span class="sc-1">\<\!--player\>C:\\Program Files
(x86)\\VideoLAN\\VLC\\vlc.exe\</player--\></span>  
      <span class="sc-1">\<\!--player\>C:\\Program
Files\\winamp\\winamp.exe\</player--\></span>  
      <span class="sc-1">\<\!--mplayer\>\</mplayer--\></span>  
     
<span class="sc3"><span class="re1">\<Cache<span class="re2">\></span></span></span>C:\\temp\\<span class="sc3"><span class="re1">\</Cache<span class="re2">\></span></span></span>  
     
<span class="sc-1">\<\!--Live365Session\>\_\&amp;password=\_\</Live365Session--\></span>  
   
<span class="sc3"><span class="re1">\</WebRadio<span class="re2">\></span></span></span>  
 
<span class="sc3"><span class="re1">\</PluginSettings<span class="re2">\></span></span></span>  
<span class="sc3"><span class="re1">\</settings<span class="re2">\></span></span></span>

</div>

</div>

<div class="sourceblocklink">

</div>

</div>

## User Menu configuration

The User Menu is located in ./media/WebRadio/UserMenu.xml  
With the installer the user menu comes pre-configured with 4 MenuFile
items.

<div class="vspace">

</div>

  - My Online Favorites (create and account at <http://penbex.mine.nu>,
    and change the demo.csv account to your "name.csv")
  - My M3U Playlist (specify path and filename to desired playlist file)
  - My Country (you can select any cache file in C:\\temp as you country
    specific MenuFile)
  - DVB Radio  
    \-Uses Digital Radio Stations found during a scan with a digital
    device. Enabled in the Web Radio plugin options.  
    \- will currently lock the tuner from recording, preference to use
    the live tv cache file.  
    \- no channel config necessary.  
    \- 30 second delay caching for the NMT - requires an mvpmcx2 update
    as well.
  - Station list from radiofeeds.co.uk can be added to UserMenu.xml with
    this setup  
    <div id="sourceblock3" class="sourceblock">
    <div class="sourceblocktext">
    <div class="xml">
    <span class="sc3"><span class="re1">\<StationList<span class="re2">\></span></span></span>  
       
    <span class="sc3"><span class="re1">\<Type<span class="re2">\></span></span></span>RadioMenu<span class="sc3"><span class="re1">\</Type<span class="re2">\></span></span></span>  
       
    <span class="sc3"><span class="re1">\<Title<span class="re2">\></span></span></span>UK
    Radio
    Feeds<span class="sc3"><span class="re1">\</Title<span class="re2">\></span></span></span>  
       
    <span class="sc3"><span class="re1">\<Description<span class="re2">\></span></span></span>Lists
    from
    radiofeeds.co.uk<span class="sc3"><span class="re1">\</Description<span class="re2">\></span></span></span>  
       
    <span class="sc3"><span class="re1">\<Icon<span class="re2">\></span></span></span>UK.PNG<span class="sc3"><span class="re1">\</Icon<span class="re2">\></span></span></span>  
       
    <span class="sc3"><span class="re1">\<MenuFile<span class="re2">\></span></span></span>radiofeeds.csv<span class="sc3"><span class="re1">\</MenuFile<span class="re2">\></span></span></span>  
    <span class="sc3"><span class="re1">\</StationList<span class="re2">\></span></span></span>
    </div>
    </div>
    <div class="sourceblocklink">
    </div>
    </div>

## Download Full Web Radio Plugin Package

The Installer contains **WebRadio plugin**. ZIP contains directories  
./KeyMappings/ (MainMenu.xml keymapping file with termination of
external player)  
./media/Country/ (flags for all countries)  
./media/RadioLogos/ (Logos and Radio shown in GUI)  
./media/WebRadio/ (Menu files RadioStations)  
./skin/default/ (Skin files for Web Radio)  
./Third Party/bass (External player using bass dlls)  
/Source Code directory  
Extract ZIP and run Batch-Installer.exe to install plugin and skin
files. It should work fine right out of the "box", without any
configuration.  
If you want to change the external player, there are BAT files in the
Installer root that will change the \<player\> setting in config.xml, if
you run the BAT files. Check the path to your player.  
  
The latest version of the WebRadio plugin is v4.0 Updated 2014-09-08  
[Web Radio
v4.0](Plugin.WebRadio?action=downloadman&upname=WebRadioBaseSetup.7z)
(1347 downloads)  
[Web Radio AddOns
(2010-06-04)](Plugin.WebRadio?action=downloadman&upname=NWebRadioAddOns.7z)
(892 downloads)  
Note the addons are redundant now use the HD icons
<http://forums.gbpvr.com/showthread.php?55198-HD-Logos-for-the-NPVR-WebRadio-Plugin>
with 4.0\! Thanks Lao Pan

<div class="vspace">

</div>

## Extender AddOns

**PopCorn Hour and MVP Addon**  
If you don't have UbuRadio or UbuStream installed, the attached file
needs to be installed for playback of non-mp3 streams on the NMT or MVP.
\\\\

[Download:UbuRecordingServiceSetup.zip](Plugin.WebRadio?action=downloadman&upname=UbuRecordingServiceSetup.zip)

**Sirius Radio AddOn**  
Sirius Radio subscribers can listen to online audio hosted by Sirius (if
you do not yet have a Sirius Online account, please call Sirius, they
will give you your username/pass)

<div class="vspace">

</div>

  - Install
  - Configure the SiriusStreamer server to use the default port and
    local machine ip (127.0.0.1)
  - Configure protocol as HTTP and format as M3U
  - You may configure SiriusStreamer to start with Windows and always
    minimize to the tray icon (it won't stream from Sirius unless you
    are actually listening via the client end (like with NextPVR and
    WebRadio\!)

(now the work begins, but the payoff is coming)

  - Create a file (use notepad) in the /NPVR/media/WebRadio folder
    called SiriusStreamer.csv this file should have the following
    format  
      
    csv\_ver:0001,,,  
    "Sirius-Hits1",<http://127.0.0.1:51710/sirius?channel=1,m3u,0>  
    "Sirius-70s on 7",<http://127.0.0.1:51710/sirius?channel=7,m3u,0>  
    "Sirius-80s on 8",<http://127.0.0.1:51710/sirius?channel=8,m3u,0>  
      
    etc. Add as many as you like. Each entry is on a single line, the
    channel name is in quotes, the http points to the local machine (or
    wherever SiriusStreamer is pointing to), the port must match the
    config in SiriusStreamer, and the sirius?channel= must match that of
    the Channels tab in SiriusStreamer.  
      
  - Finally.. open up /NPVR/media/WebRadio/UserMenu.xml using notepad.
    Add a new UserMenu item like this:  
      
    <div id="sourceblock4" class="sourceblock">
    <div class="sourceblocktext">
    <div class="xml">
    <span class="sc3"><span class="re1">\<StationList<span class="re2">\></span></span></span>  
       
    <span class="sc3"><span class="re1">\<Type<span class="re2">\></span></span></span>RadioMenu<span class="sc3"><span class="re1">\</Type<span class="re2">\></span></span></span>  
       
    <span class="sc3"><span class="re1">\<Title<span class="re2">\></span></span></span>Sirius
    Radio<span class="sc3"><span class="re1">\</Title<span class="re2">\></span></span></span>  
       
    <span class="sc3"><span class="re1">\<Description<span class="re2">\></span></span></span>Sirius
    Radio
    Relay<span class="sc3"><span class="re1">\</Description<span class="re2">\></span></span></span>  
       
    <span class="sc3"><span class="re1">\<Icon<span class="re2">\></span></span></span>Sirius.png<span class="sc3"><span class="re1">\</Icon<span class="re2">\></span></span></span>  
       
    <span class="sc3"><span class="re1">\<MenuFile<span class="re2">\></span></span></span>SiriusStreamer.csv<span class="sc3"><span class="re1">\</MenuFile<span class="re2">\></span></span></span>  
     <span class="sc3"><span class="re1">\</StationList<span class="re2">\></span></span></span>
    </div>
    </div>
    <div class="sourceblocklink">
    </div>
    </div>

  

## Requirements

This plugin has been tested with NextPVR v3.

<div class="vspace">

</div>

## Support

This plugin has no support.  
This plugin might be discussed in the [Developers
forum](http://forums.gbpvr.com/forumdisplay.php?f=9)

<div class="vspace">

</div>

## Authors

[Sub](Profiles.Sub?action=edit),
[mvallevand](Plugin.Mvallevand?action=edit),
[ubu](Plugin.Ubu?action=edit), [MixMan](Plugin.MixMan?action=edit)

<div class="vspace">

</div>

## History

2014-09-08 : v4.0 - NextPVR  
2012-01-11 : v3.7 - NextPVR  
2011-04-08 : v3.6 - NextPVR  
2011-03-04 : v3.5 - NextPVR  
2010-12-24 : v3.4 - NextPVR  
2010-08-15 : v3.3 - NextPVR  
... other releases not included  
2009-10-01 : v2.0 - mvallevand amd mixman's massive update of the
plugin  
2008-03-01 : v1.0 - Initial public release

<div class="vspace">

</div>

-----

Category:[Plugin](Category.Plugin)

</div>

<span style="font-size:69%">*Page last modified on September 08, 2014,
at 05:17 PM*</span>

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

[Wiki Login](Plugin.WebRadio?action=login)

[Page History](Plugin.WebRadio?action=diff)  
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
