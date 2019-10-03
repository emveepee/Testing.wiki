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

# Windows Desktop Gadget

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

![](Utility.WindowsDesktopGadget?action=download&upname=DesktopGadget1.jpg)

</div>

This is a Windows Desktop/Sidebar gadget that shows a few scheduled
recordings in the gadget and the full schedule in the flyout. It also
optionally shows the available disk space in the gadget and full system
status in a separate flyout. It works on any Windows 7 or Vista PC with
network access to your PC running [NEWA](Manual.NEWA).

<div class="vspace">

</div>

## Setup

  - Enable the NEWA web server in NextPVR on the PC that does the
    recording.
  - Close and uninstall any previous versions of the gadget that you may
    be running on the target PC (right click entry in Gadget Gallery and
    choose 'Uninstall').
  - Open a browser on the target PC where you want to install the gadget
    and go to the NEWA Statistics page.
  - Click on the 'Install NPVR Recording Status Gadget' button.
  - Either open the file directly from the browser or double-click the
    downloaded '.gadget' file to install and add to the desktop.
  - Right-click the gadget and choose 'Options'.
  - Set the appropriate server and port.
  - Click OK for it to connect and show the recording schedule and
    (optionally) free disk space.

<div class="vspace">

</div>

## Usage

  - Click on the recording schedule area to show a flyout with the full
    recording schedule.
  - Click on the free disk space area to show a flyout with the system
    status.

<div class="vspace">

</div>

## Support

[Windows Desktop Gadget support thread in the NEWA support
forum.](http://forums.gbpvr.com/showthread.php?51012)

<div class="vspace">

</div>

## Customize Recording Schedule Item

Customizing what is displayed for each recording schedule item is
possible in the Options. It is a javascript string that is easy to mess
up so edit with care. The "rec" object has the following properties
available for each schedule item: Title, Subtitle, Description, Start,
Stop, ChannelName, ChannelNumber, ChannelLogo, Status, oid, rid

<div class="vspace">

</div>

### Example

The following example adds the channel logo and Subtitle for each item
(see image below). Go to the Schedule Options page in the gadget, change
the 'Schedule item height' to 50, and copy all the text below and
replace the text that is in the 'HTML string' text box in the Options.

<div class="vspace">

</div>

<div id="sourceblock1" class="sourceblock">

<div class="sourceblocktext">

<div class="xml">

"<span class="sc3"><span class="re1">\<div</span>
<span class="re0">class</span>=<span class="st0">'RecordingTitle'</span>
<span class="re0">style</span>=<span class="st0">'height:20px'</span><span class="re2">\></span></span>"  
\+ "<span class="sc3"><span class="re1">\<img</span>
<span class="re0">style</span>=<span class="st0">'position:relative;top:3px'</span>
<span class="re0">height</span>=<span class="st0">'15px'</span>
<span class="re0">src</span>=<span class="st0">'" + rec.ChannelLogo +
"'</span>
<span class="re2">/\></span></span><span class="sc1">\&nbsp;</span>"  
\+ rec.Title +
"<span class="sc3"><span class="re1">\</div<span class="re2">\></span></span></span>"  
\+ (rec.Subtitle \!= "" ?
"<span class="sc3"><span class="re1">\<div</span>
<span class="re0">class</span>=<span class="st0">'RecordingSub'</span><span class="re2">\></span></span>"
+ rec.Subtitle +
"<span class="sc3"><span class="re1">\</div<span class="re2">\></span></span></span>"
: "" )  
\+ "<span class="sc3"><span class="re1">\<div</span>
<span class="re0">class</span>=<span class="st0">'RecordingSub'</span><span class="re2">\></span></span>"
+ (isRecordingNow ? "-" + rec.Stop.format(gTimeFormat) : (date \!= today
? date : rec.Start.format(gTimeFormat))) + " " + rec.ChannelName + " ("
+ rec.ChannelNumber +
")<span class="sc3"><span class="re1">\</div<span class="re2">\></span></span></span>"

</div>

</div>

<div class="sourceblocklink">

</div>

</div>

<div class="vspace">

</div>

<div>

![](Utility.WindowsDesktopGadget?action=download&upname=DesktopGadget2.jpg)

</div>

<div class="vspace">

</div>

## Author(s)

Developed by [cncb](Utility.Cncb?action=edit).

Category:[Utility](Category.Utility)

</div>

<span style="font-size:69%">*Page last modified on August 10, 2012, at
04:59 PM*</span>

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

[Skins](Skin.Skin)

[Utilities](Utility.Utility)

<div class="fpltemplate">

  - [Comskip](Utility.ComSkip)
  - [CutChunk](Utility.CutChunk)
  - [FilterCheck](Utility.FilterCheck)
  - [GuidePlus](Utility.GuidePlus)
  - [Hauppauge SoftPVR™](Utility.HauppaugeSoftPVR)
  - [ImageGrabLite](Utility.ImageGrabLite)
  - [nDroid](Utility.NDroid)
  - [nDroid (TE)](Utility.NDroidTE)
  - [NEWA Auto-Search CLI](Utility.NEWAAuto-SearchCLI)
  - [NextEnd](Utility.NextEnd)
  - [UltraXMLTV](Utility.UltraXMLTV)
  - [VidImport](Utility.VidImport)
  - [Windows Desktop Gadget](Utility.WindowsDesktopGadget)
  - [XmltvExtras](Utility.XmltvExtras)

</div>

[Media](Media.Media)

[Community](Community.Community)

[Hardware](Hardware.Hardware)

[Clients/Extenders](Client.Client)

<div class="vspace">

</div>

-----

[Glossary](Glossary.Glossary)

-----

[Wiki Login](Utility.WindowsDesktopGadget?action=login)

[Page History](Utility.WindowsDesktopGadget?action=diff)  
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
