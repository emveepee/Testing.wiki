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

# XMLTV EPG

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

<div class="toc">

<span id="toc"></span>**On this page...**
([hide](javascript:toggle\('tocid'\);))

  - [XMLTV EPG Sources](#toc1)
  - [Mapping XML data file to Channels](#toc2)
  - [How to automate XML EPG updates](#toc3)

</div>

You will need an XMLTV grabber to download your EPG data into a file,
and then point NextPVR to that file which can be stored anywhere on your
system. NextPVR can also link directly to an XMLTV file on a web server.
Configure your grabber according to any given instructions. Once you've
set the options correctly and executed the grabber it will produce a
data.xml file (the name may vary but the extension will always be
\*\*\*\*.xml).

<div class="vspace">

</div>

## <span id="toc1"></span>XMLTV EPG Sources

Here are the XMLTV grabbers that users have working with NextPVR:

<div class="vspace">

</div>

| Name                                  | Region                | Cost                                         | Comment                                                                                                                                                                                                                                      |
| :------------------------------------ | :-------------------- | -------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [DigiGuide](http://digiguide.tv/)     | UK only               | Subscription required (free trial available) | Used in conjunction with XMLTVGUI.                                                                                                                                                                                                           |
| [mc2xml](Configuration.EPGMC2XML)     | Worldwide             | Free but donations welcome.                  | Grabs Windows Media Center EPG data.**(WARNING\! Only the donators versions of mc2xml are still working. The free "Microsoft media center legacy service" stopped working in July 2015 when Microsoft changed their backend data provider)** |
| Schedules Direct                      | USA/Canada and others | Subscription required (free trial available) | Schedules Direct can be used via XMLTV, but most people instead favour using the integrated Schedules Direct support instead. See [SchedulesDirect](Configuration.EPGSchedulesDirect).                                                       |
| [XMLTV](Configuration.EPGXMLTV)       |                       |                                              |                                                                                                                                                                                                                                              |
| [XMLTVGUI](Configuration.EPGXMLTVGUI) | UK and others         | Free (donations welcome)                     | Main function to grab Radio Times listings but also highly customizable.                                                                                                                                                                     |

<span id="mapxmltv"></span>

## <span id="toc2"></span>Mapping XML data file to Channels

Once you have successfully produced the \*\*\*\*.xml file you need to
integrate it with NextPVR. From the Channels screen in Settings, select
your first channel and click "Details". There you specify XMLTV as your
source and point it to the location of your \*\*\*\*.xml file.

<div class="vspace">

</div>

<div>

![](Configuration.XMLTVEPG?action=download&upname=XMLTVChannelXML.jpg)

</div>

If the scanned channel name and the channel name in the XMLTV file are
identical NextPVR will automatically find it for you. Often channel
names may have variations between the broadcaster and your XMLTV source,
if this is the case and NextPVR does not match the channel automatically
use the drop down box to select the channel data you wish to map to the
chosen channel.

<div class="vspace">

</div>

<div>

![](Configuration.XMLTVEPG?action=download&upname=XMLTVChannelMatch.jpg)

</div>

Once you've done the first channel map the rest with Bulk Map. For each
channel just click the "XMLTV Channel" field and pick the channel in the
EPG that matches the physical channel. You may also change the channel
numbers at this point to something more suitable for your use. At the
end of this process click "UpdateEPG" to have it load and populate your
TVGuide with the listings data.

<div class="vspace">

</div>

## <span id="toc3"></span>How to automate XML EPG updates

Once you setup your XMLTV grabber, you can put the commands to run the
grabber in to the updateepg.bat file in the npvr\\scripts directory.
NextPVR runs this file first before updating the EPG each time.

To automate the EPG update each night, create an UpdateEPG.bat file in
the NPVR\\Scripts directory (found in the [data
directory](QuickStart.InstalledParts#directories), not program files
directory). Just put whatever command you need to update your
\*\*\*\*.xml file. For MC2XML it would be as simple as this:

<div class="vspace">

</div>

<div id="sourceblock1" class="sourceblock">

<div class="sourceblocktext">

<div>

cd \\path\\to\\mc2xml  
mc2xml  

</div>

</div>

<div class="sourceblocklink">

</div>

</div>

</div>

<span style="font-size:69%">*Page last modified on March 28, 2017, at
12:09 AM*</span>

</div>

</div>

<div id="side">

[About this Wiki](Main.HomePage)

-----

[Quick Start](QuickStart.QuickStart)

[Using NextPVR](Manual.Manual)

[Configuration](Configuration.Configuration)

  - [General](Configuration.General)
  - [Devices](Configuration.Devices)
  - [Channels](Configuration.Channels)
  - [Recording](Configuration.Recording)
  - [Media Folders](Configuration.MediaFolders)
  - [Decoders](Configuration.Decoders)
  - [Misc](Configuration.Misc)
  - [Misc2](Configuration.Misc2)
  - [DVD](Configuration.DVD)
  - [NMT and Web](Configuration.ClientAndWeb)
  - [Status](Configuration.Status)
  - [Plugins](Configuration.Plugins)
  - [EPG](Configuration.EPG)
  - [Advanced (config.xml)](Configuration.Advanced)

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

[Wiki Login](Configuration.XMLTVEPG?action=login)

[Page History](Configuration.XMLTVEPG?action=diff)  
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
