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

# Video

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

[![](Manual.Video?action=download&upname=ManualVideo1.png)](Manual.Video?action=imagelink&i=ManualVideo1.png)

</div>

This screen allows you to browse and watch your video files that were
not recorded by NextPVR (for example from a digital video camera, ripped
from a DVD or downloaded from the Internet.

<div class="vspace">

</div>

<div class="toc">

<span id="toc"></span>**On this page...**
([hide](javascript:toggle\('tocid'\);))

  - [Buttons](#toc1)
      - [Back](#toc2)
      - [View](#toc3)
      - [Delete](#toc4)
  - [File types](#toc5)
  - [Directories](#toc6)
  - [Media Art](#toc7)
  - [Metadata](#toc8)
  - [Remote Control and Keyboard Shortcuts](#toc9)
  - [Additional Notes](#toc10)

</div>

<div class="vspace">

</div>

## <span id="toc1"></span> Buttons

Depending on the current view mode, pressing left or up will show the
[menu bar](Manual.HiddenMenuBar). You can also move the mouse towards
the top left of the screen or press the Info button on some remote
controls.

<div class="vspace">

</div>

#### <span id="toc2"></span> Back

Returns to the Main Menu.

<div class="vspace">

</div>

#### <span id="toc3"></span> View

Cycles between the types of view:

<div class="vspace">

</div>

|                                                                                                                       |                                                                                                                       |
| :-------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------- |
| [![](Manual.Video?action=download&upname=ManualVideoView1.png)](Manual.Video?action=imagelink&i=ManualVideoView1.png) | [![](Manual.Video?action=download&upname=ManualVideoView2.png)](Manual.Video?action=imagelink&i=ManualVideoView2.png) |
| *List*                                                                                                                | *Icon*                                                                                                                |

<div class="vspace">

</div>

|                                                                                                                       |
| :-------------------------------------------------------------------------------------------------------------------- |
| [![](Manual.Video?action=download&upname=ManualVideoView3.png)](Manual.Video?action=imagelink&i=ManualVideoView3.png) |
| *Covers*                                                                                                              |

<div class="vspace">

</div>

#### <span id="toc4"></span> Delete

Deletes the selected item.

<div class="vspace">

</div>

## <span id="toc5"></span> File types

The NextPVR video screen will show all files which match the extensions
set in the config.xml file. Shortcuts to video files are also shown.

`<VideoLibrary
extensions="="^.+\.(mpeg|mpg|m2v|avi|ty|avs|ogm|mp4|mov|m2ts|wmv|cdg|iso|rm|dvr-ms|ts|mkv|vob|divx|flv|ratDVD|m4v|3gp|rmvb|wtv)$">`

With the right codec it is able to play almost any type of video file.

<div class="vspace">

</div>

## <span id="toc6"></span> Directories

The directories used for videos are configured on the [Media Folders
tab](Configuration.MediaFolders) of the settings dialog.

<div class="vspace">

</div>

## <span id="toc7"></span> Media Art

The NextPVR videos screen can display media art such as thumbnails and
fan-art.

<div class="vspace">

</div>

### Thumbnails

NextPVR looks for files named folder.jpg or default.jpg and if found
will display them as a directory thumbnails. For individual video files,
a .png or .jpg with same name and location as the video file will be
used as it's thumbnail.

<div class="vspace">

</div>

<div>

[![](Manual.Video?action=download&upname=ManualVideoView2.png)](Manual.Video?action=imagelink&i=ManualVideoView2.png)

</div>

<div class="vspace">

</div>

### Fan Art

NextPVR will look for a file named fanart.jpg in a directory. If found
that will be used as the background when browsing that directory. This
feature is commonly known as fanart by HTPC users.

<div class="vspace">

</div>

<div>

[![](Manual.Video?action=download&upname=ManualVideoFanArt.png)](Manual.Video?action=imagelink&i=ManualVideoFanArt.png)

</div>

<div class="vspace">

</div>

### Example

\-\[My Videos\]  
\-- \[Cartoons\]  
\--- Bob The Builder SE01EP1.avi  
\--- Bob The Builder SE01EP2.avi  
\--- folder.jpg  
\-\[Shared\]  
\-- \[Shows\]  
\--- Top Gear.wmv  
\--- Top Gear.png  
\--- fanart.jpg  

## <span id="toc8"></span> Metadata

Some skins can show additional metadata such as genre and synopsis from
[various sources](Configuration.VideoMetadata).

<div class="vspace">

</div>

## <span id="toc9"></span> Remote Control and Keyboard Shortcuts

| Action                                                                | Keyboard                                                        | Remote Control                                                       |
| --------------------------------------------------------------------- | --------------------------------------------------------------- | -------------------------------------------------------------------- |
| Play video file                                                       | Ctrl-P                                                          | PLAY button                                                          |
| Show (hidden) menu bar                                                | Home                                                            | Info                                                                 |
| Jump to 0-90 percent of the way through the list                      | 0-9                                                             | 0-9                                                                  |
| Jump to the first item that starts with that letter.                  | A-Z                                                             |                                                                      |
| Play All                                                              | Ctrl-P (when a directory is highlighted in the list)            | PLAY button (when a directory is highlighted in the list)            |
| Play All least recently watched (or oldest if none have been watched) | Ctrl-P (when the up one \[..\] item is highlighted in the list) | PLAY button (when the up one \[..\] item is highlighted in the list) |

<div class="vspace">

</div>

## <span id="toc10"></span> Additional Notes

If you leave a video before it has completed, the next time you enter
that video you will be asked whether you want to resume watching at the
last point, or start over. Selecting "Resume" will start the video from
the last watched point. Selecting "Restart" will play the video from the
beginning.

</div>

<span style="font-size:69%">*Page last modified on September 25, 2012,
at 01:03 PM*</span>

</div>

</div>

<div id="side">

[About this Wiki](Main.HomePage)

-----

[Quick Start](QuickStart.QuickStart)

[Using NextPVR](Manual.Manual)

  - [TV Guide](Manual.TVGuide)
  - [Recordings](Manual.Recordings)
  - [Search](Manual.Search)
  - [Live TV](Manual.LiveTV)
  - [Music](Manual.Music)
  - [Video](Manual.Video)
  - [Pictures](Manual.Pictures)
  - [DVD](Manual.DVD)
  - [Web Interface](Manual.NEWA)
  - [Keyboard Reference](KeyboardReference.KeyboardReference)

[Configuration](Configuration.Configuration)

[FAQ](FAQ.FAQ)

[Walkthroughs](Walkthrough.Walkthrough)

[Plugins](Plugin.Plugin)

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

[Wiki Login](Manual.Video?action=login)

[Page History](Manual.Video?action=diff)  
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
