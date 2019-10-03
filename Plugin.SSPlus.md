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

# SS Plus

<div id="alt-donate-float">

Please support ![NextPVR](pub/skins/npvr/images/logo_small_dark.png
"NextPVR") [![Please support
NextPVR](pub/skins/npvr/images/donate_small.png
"Please support NextPVR")](http://www.nextpvr.com/donate/ "Please support NextPVR")

</div>

</div>

<div id="content" class="wiki-page" role="main">

<div id="wikitext">

SSPlus is more than just a replacement for the default screensaver. It
provides a range of user selectable Views from a simple logo to detailed
Now Playing information including Album Art and tag information. While
music is playing it can display fullscreen Fanart/Backgrounds from the
users own collection. It has a Photo Slideshow facility based on user
defined Collections (albums) featuring a comprehensive navigation
system.

The following screenshots are just a small sample of the views
available...

<div class="vspace">

</div>

<div>

![](Plugin.SSPlus?action=download&upname=SSPlus_Image1.jpg)

</div>

NPVR idle

<div class="vspace">

</div>

<div>

![](Plugin.SSPlus?action=download&upname=SSPlus_Image2.jpg)

</div>

Music playing with Fanart

<div class="vspace">

</div>

<div>

![](Plugin.SSPlus?action=download&upname=SSPlus_Image3.jpg)

</div>

Music Playing with no Fanart

<div class="vspace">

</div>

<div>

![](Plugin.SSPlus?action=download&upname=SSPlus_Image4.jpg)

</div>

Photo Slideshow (paused)

<div class="vspace">

</div>

## Key Features

  - works with MusicBox4, WebRadio and the built-in Music plugin to
    enhance your music experience
  - will optionally display your own music Fanart collection
  - start a MusicBox4 random playlist with one click on your remote (or
    Alt-R on your keyboard)
  - passive Slideshow mode - simply startup and watch - SSPlus will do
    the rest
  - active Slideshow mode - easily navigate through your Collections,
    Directories, and Photos
  - build a Favourites Photo Album - quickly add Photos to your
    Favourites Directory with a single keystroke
  - large choice of Views for each mode - selectable while SSPLus is
    running
  - View/Mode memory - as you change Mode, the View changes
    automatically
  - Client-Specific settings - each one of your Clients/Extenders can
    have their own individual SSPlus settings

<div class="vspace">

</div>

## Downloading and Installing

The latest version of the SSPlus plugin is v1.2.0

Download, uncompress and run the installer, then set SSPLus as your
default screensaver (see below). When the screensaver kicks in, follow
the instructions on the introductory view.

[Download:SSPlus.zip](Plugin.SSPlus?action=downloadman&upname=SSPlus.zip)
(646 downloads)

The installer includes a 'Universal' skin which will be installed under
Skin\\Default.

If your preferred skin supports SSPlus, it will be used in preference to
the Universal skin.

If your preferred skin does not support SSPlus, for best results you
will need to copy the following font files from your "[Data
Directory](QuickStart.InstalledParts#datadirectory)\\Skin\\Default" to
"[Data
Directory](QuickStart.InstalledParts#datadirectory)\\Skin\\*YourSkin*"

aescrawl.ttf (if MB4 is installed)  
aenigmascrawl.txt (if MB4 is installed)  
DroidSans.ttf  
DroidSans-Bold.ttf  

<div class="vspace">

</div>

## To set SSPlus as your default screen saver

edit "[Data
Directory](QuickStart.InstalledParts#datadirectory)\\config.xml"  
(Using **Notepad.exe** or similar **NOT** Wordpad.exe)

and change

<div class="vspace">

</div>

<div id="sourceblock1" class="sourceblock">

<div class="sourceblocktext">

<div class="xml">

<span class="sc3"><span class="re1">\<ActiveScreenSaver<span class="re2">\></span></span></span>FixedImage<span class="sc3"><span class="re1">\</ActiveScreenSaver<span class="re2">\></span></span></span>

</div>

</div>

<div class="sourceblocklink">

</div>

</div>

to

<div class="vspace">

</div>

<div id="sourceblock2" class="sourceblock">

<div class="sourceblocktext">

<div class="xml">

<span class="sc3"><span class="re1">\<ActiveScreenSaver<span class="re2">\></span></span></span>SSPlus<span class="sc3"><span class="re1">\</ActiveScreenSaver<span class="re2">\></span></span></span>

</div>

</div>

<div class="sourceblocklink">

</div>

</div>

<div class="vspace">

</div>

-----

<div class="vspace">

</div>

## To activate Fanart

``` 
 edit "Data Directory\Plugins\SSPlus\SSPConfig.xml"
(Using Notepad.exe or similar NOT Wordpad.exe)
```

and add the following between \<settings\> and \</settings\>

<div class="vspace">

</div>

<div id="sourceblock3" class="sourceblock">

<div class="sourceblocktext">

<div class="xml">

<span class="sc3"><span class="re1">\<displayFanart<span class="re2">\></span></span></span>True|True<span class="sc3"><span class="re1">\</displayFanart<span class="re2">\></span></span></span>

</div>

</div>

<div class="sourceblocklink">

</div>

</div>

SSPlus will look for Fanart called *ArtistName*\*.jpg in "[Data
Directory](QuickStart.InstalledParts#datadirectory)\\Media\\Artists" -
if you are using the latest version of Music Box 4 this will already
exist, otherwise you may need to create this directory and populate it
with your own Fanart. If no Fanart is found for the currrently playing
*ArtistName*, SSPLus will display a (pseudo)random image from "[Data
Directory](QuickStart.InstalledParts#datadirectory)\\Skin\\Default\\MusicBox4\\Backdrops".
Again, you may need to create this directory and populate it with your
own Backdrops.

<div class="vspace">

</div>

-----

<div class="vspace">

</div>

## To activate Slideshow

``` 
 edit "Data Directory\Plugins\SSPlus\SSPConfig.xml"
(Using Notepad.exe or similar NOT Wordpad.exe)
```

and add the following between \<settings\> and \</settings\>

<div class="vspace">

</div>

<div id="sourceblock4" class="sourceblock">

<div class="sourceblocktext">

<div class="xml">

<span class="sc3"><span class="re1">\<slideShowStatus<span class="re2">\></span></span></span>False|auto|0|0|0<span class="sc3"><span class="re1">\</slideShowStatus<span class="re2">\></span></span></span>  
<span class="sc3"><span class="re1">\<slideShowCycleMode<span class="re2">\></span></span></span>S|S<span class="sc3"><span class="re1">\</slideShowCycleMode<span class="re2">\></span></span></span>  
<span class="sc3"><span class="re1">\<PictureLibrary</span>
<span class="re0">extensions</span>=<span class="st0">"^.+\\.(bmp|jpg|png|tiff|tif|gif)$"</span><span class="re2">\></span></span>  
  <span class="sc3"><span class="re1">\<Collection</span>
<span class="re0">name</span>=<span class="st0">"All"</span><span class="re2">\></span></span>  
   
<span class="sc3"><span class="re1">\<Directory<span class="re2">\></span></span></span>N:\\Video
Clips And
Photos\\Family\\<span class="sc3"><span class="re1">\</Directory<span class="re2">\></span></span></span>  
   
<span class="sc3"><span class="re1">\<Directory<span class="re2">\></span></span></span>\\\\sbs2003\\Media
Stuff B\\Video Clips And
Photos\\Scans\\<span class="sc3"><span class="re1">\</Directory<span class="re2">\></span></span></span>  
 
<span class="sc3"><span class="re1">\</Collection<span class="re2">\></span></span></span>  
  <span class="sc3"><span class="re1">\<Collection</span>
<span class="re0">name</span>=<span class="st0">"Holidays"</span><span class="re2">\></span></span>  
   
<span class="sc3"><span class="re1">\<Directory<span class="re2">\></span></span></span>N:\\Video
Clips And
Photos\\Family\\2009-07\\<span class="sc3"><span class="re1">\</Directory<span class="re2">\></span></span></span>  
   
<span class="sc3"><span class="re1">\<Directory<span class="re2">\></span></span></span>\\\\sbs2003\\Media
Stuff B\\Video Clips And Photos\\Scans\\198907 -
N0074\\<span class="sc3"><span class="re1">\</Directory<span class="re2">\></span></span></span>  
 
<span class="sc3"><span class="re1">\</Collection<span class="re2">\></span></span></span>  
<span class="sc3"><span class="re1">\</PictureLibrary<span class="re2">\></span></span></span>

</div>

</div>

<div class="sourceblocklink">

</div>

</div>

Change the paths in the \<Directory\>\</Directory\> nodes to point to
your own Photo Directories and change the Collection name(s) as
required. You can use Drive letter paths of the form **C:\\My Photos**
or full network paths of the form **\\\\PCName\\My Photos**.

You can have one or more Collection(s) each containing one or more
Directory(s). SSPLus does not enforce a limit on the number of
Collections or Directories. SSPlus will look for photos in the specified
directories and first level sub-directories.

<div class="vspace">

</div>

-----

<div class="vspace">

</div>

## Requirements

This plugin has been tested with NPVR v2.4.3 or later.

<div class="vspace">

</div>

## Configuration

SSPlus keeps its settings in the "[Data
Directory](QuickStart.InstalledParts#datadirectory)\\Plugins\\SSPlus\\SSPConfig.xml"

**The following settings are user configurable:**  
(Edit using **Notepad.exe** or similar **NOT** Wordpad.exe)

Change to false to stop displaying the Date/Time at the top/bottom of
the screen

<div class="vspace">

</div>

<div id="sourceblock5" class="sourceblock">

<div class="sourceblocktext">

<div class="xml">

<span class="sc3"><span class="re1">\<showClockOnStatusBar<span class="re2">\></span></span></span>true<span class="sc3"><span class="re1">\</showClockOnStatusBar<span class="re2">\></span></span></span>

</div>

</div>

<div class="sourceblocklink">

</div>

</div>

Number of seconds between screensaver moves

<div class="vspace">

</div>

<div id="sourceblock6" class="sourceblock">

<div class="sourceblocktext">

<div class="xml">

<span class="sc3"><span class="re1">\<moveFrequency<span class="re2">\></span></span></span>10<span class="sc3"><span class="re1">\</moveFrequency<span class="re2">\></span></span></span>

</div>

</div>

<div class="sourceblocklink">

</div>

</div>

List of FileTypes to be included in Album Art search - add or remove any
valid image types

<div class="vspace">

</div>

<div id="sourceblock7" class="sourceblock">

<div class="sourceblocktext">

<div class="xml">

<span class="sc3"><span class="re1">\<artExtension<span class="re2">\></span></span></span>jpg|gif|png<span class="sc3"><span class="re1">\</artExtension<span class="re2">\></span></span></span>

</div>

</div>

<div class="sourceblocklink">

</div>

</div>

This controls where SSPlus looks for Album Art and the order images are
displayed

<div class="vspace">

</div>

<div id="sourceblock8" class="sourceblock">

<div class="sourceblocktext">

<div class="xml">

<span class="sc3"><span class="re1">\<artSource<span class="re2">\></span></span></span>embedded|directory<span class="sc3"><span class="re1">\</artSource<span class="re2">\></span></span></span>

</div>

</div>

<div class="sourceblocklink">

</div>

</div>

Supported sources are...

<div class="vspace">

</div>

<div class="indent">

embedded - images stored in tags in the source music file

</div>

<div class="indent">

directory - all valid images in the source music file's containing
directory

</div>

<div class="indent">

folder - all valid folder.*imagetype* in the source music file's
containing directory

</div>

<div class="indent">

track - all valid *SourceMusicFileName*.*imagetype* in the source music
file's containing directory

</div>

The option above can also be over-ridden for specific music directories
by creating a file in the directory named **sspartsource.txt**
containing options from the list above - for example:
<span style="font-size:83%">track|folder|embedded</span>

Change to false to disable Fanart

<div class="vspace">

</div>

<div id="sourceblock9" class="sourceblock">

<div class="sourceblocktext">

<div class="xml">

<span class="sc3"><span class="re1">\<displayFanart<span class="re2">\></span></span></span>True<span class="sc3"><span class="re1">\</displayFanart<span class="re2">\></span></span></span>

</div>

</div>

<div class="sourceblocklink">

</div>

</div>

Client Specific settings

<div class="vspace">

</div>

<div id="sourceblock10" class="sourceblock">

<div class="sourceblocktext">

<div class="xml">

<span class="sc3"><span class="re1">\<ClientSpecificSettings<span class="re2">\></span></span></span>  
 
<span class="sc3"><span class="re1">\<PCH-0006DC420DBE<span class="re2">\></span></span></span>  
   
<span class="sc3"><span class="re1">\<moveFrequency<span class="re2">\></span></span></span>15<span class="sc3"><span class="re1">\</moveFrequency<span class="re2">\></span></span></span>  
 
<span class="sc3"><span class="re1">\</PCH-0006DC420DBE<span class="re2">\></span></span></span>  
<span class="sc3"><span class="re1">\</ClientSpecificSettings<span class="re2">\></span></span></span>

</div>

</div>

<div class="sourceblocklink">

</div>

</div>

For users with extenders (NMT/MVP), each client can over-ride any and
all of the general SSPlus settings. Simply add a
\<PCH-*MACADDRESS*\>\</PCH-*MACADDRESS*\> with your extender's MAC
Address to the \<ClientSpecificSettings\> node (or change one of the
supplied ones) and insert/remove any settings you want. In the example
above, *\<moveFrequency\>15\</moveFrequency\>* is for illustration
purposes only and can be removed.

<div class="vspace">

</div>

## Using the Plugin

SSPlus is a screensaver with a variety of **Views** which can be
scrolled through while SSPlus is active, each displaying a different
combination of available metadata. Different Views are designed for
different NPVR **Modes** like music playing, slideshow running, both
active, NPVR is idle, etc. SSPlus will 'remember' the current View for
each Mode between NPVR sessions. A View can be **Locked** to a specific
mode.

Pressing Home then Home (or Info then Info) anytime while SSPlus is
active will display a context sensitive menu of the keystrokes which are
available for the current Mode.

While SSPlus is running (All Modes)

<div class="vspace">

</div>

| Action                                 | Keyboard                      | Remote Control                |
| -------------------------------------- | ----------------------------- | ----------------------------- |
| Display context sensitive Help         | Home then Home                | Info then Info                |
| Close context sensitive Help           | Home                          | Info                          |
| Change to the next SSPlus view         | Right Arrow                   | Right Arrow                   |
| Change to the previous SSPlus view     | Left Arrow                    | Left Arrow                    |
| Lock or Unlock the current SSPlus view | Home then Left or Right Arrow | Info then Left or Right Arrow |
| Toggle Slideshow on/off                | Alt-Y                         | Yellow Button                 |

While SSPlus is running (Music not playing)

<div class="vspace">

</div>

| Action                                     | Keyboard | Remote Control |
| ------------------------------------------ | -------- | -------------- |
| Start a Random MB4 Playlist (requires MB4) | Alt-R    | Red Button     |

While SSPlus is running (Music playing)

<div class="vspace">

</div>

| Action                | Keyboard        | Remote Control          |
| --------------------- | --------------- | ----------------------- |
| Skip to next track    | ^Right Arrow    | Skip                    |
| Replay previous track | ^Left Arrow     | Replay                  |
| Pause the playlist    | ^Q              | Pause                   |
| Restart the playlist  | ^P              | Play                    |
| Stop the playlist     | ^S              | Stop                    |
| Toggle Fanart on/off  | Home then Alt-Y | Info then Yellow Button |

While SSPlus is running (Slideshow active)

<div class="vspace">

</div>

| Action                                 | Keyboard            | Remote Control    |
| -------------------------------------- | ------------------- | ----------------- |
| Skip to next Photo                     | Down Arrow          | Down Arrow        |
| Skip to previous Photo                 | Up Arrow            | Up Arrow          |
| Toggle Slideshow Pause mode            | Home then ^Q        | Info then Pause   |
| Toggle Slideshow Manual mode           | Home then ^S        | Info then Stop    |
| Toggle Slideshow Random Photo mode     | Alt-G               | Green Button      |
| Toggle Slideshow Random Directory mode | Alt-B               | Blue Button       |
| Add Current Photo to Favourites        | ^K                  | Record            |
| Skip to next Dir in Collection         | Page Down           | CH Down           |
| Skip to previous Dir in Collection     | Page Up             | CH Up             |
| Skip to next Collection                | Home then Page Down | Info then CH Down |
| Skip to previous Collection            | Home thenPage Up    | Home then CH Up   |

<div class="vspace">

</div>

## Skinning

You can create your own views by adding your own Elements(s) to
SSPlus.xml. (You should also keep a separate copy of your xml code for
adding to future releases of the skin.)  
  
The file ***SSPlus Skin Fields.txt*** in the SSPlus skin folder contains
a list of the text and image fields provided by SSPlus.  

## Support

This plugin is discussed in the [Plugin & Skin support
forum](http://forums.nextpvr.com/forumdisplay.php?51-Add-ons-3rd-party-plugins-utilities-and-skins)

<div class="vspace">

</div>

## Un-installation

\<Instructions on how to un-install the plugin.\>

<div class="vspace">

</div>

## Todo

  - Our policy is one of continued improvement...

<div class="vspace">

</div>

## Author(s)

Developed by [ACTCMS](Profiles.ACTCMS?action=edit)
[Jaggy](Profiles.Jaggy?action=edit). Thanks to psycik for the original
MLPanel source which paved the way for SSPLus and for the continued use
of his Interfaces.dll tag interface. Thanks to mvallevand for
suggestions, testing and help with NMT support as well as continuing to
develop and support Interfaces.dll. Thanks to Steeb for help with the
wiki stuff.

Fanart: thanks to mvallevand for making it so easy to build a Fanart
collection using [MusicBox4](Plugin.MusicBox4).

<div class="vspace">

</div>

## History

v1.2.0 (12 August 2012)

  - added support for Music Fanart
  - fixed the bugs reported for v1.1.0 BETA
  - fixed some untidyness when NPVR running in command line mode

v1.1.0 BETA (17 June 2012)

  - added Photo Slideshow feature

v1.0.0 (23 January 2012)

  - fixed a rendering problem where initial display was not being
    cleared
  - fixed a bug where Album Art wouldn't cycle on the last track in a
    playlist
  - fixed a bug where the Album Art cycle could start on the second
    image
  - fixed a bug where skin field @ArtistTitle was not correctly
    displayed
  - suppress NPVR static Date/Time/Nowplaying when running as a plugin
    (needs NPVR 2.2.6 or later)

v0.9.1 BETA (17 July 2011)

  - Initial public release

<div class="vspace">

</div>

-----

Category:[Plugin](Category.Plugin)

</div>

<span style="font-size:69%">*Page last modified on October 17, 2015, at
05:01 PM*</span>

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

[Wiki Login](Plugin.SSPlus?action=login)

[Page History](Plugin.SSPlus?action=diff)  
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
