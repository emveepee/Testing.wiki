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

# OTA2XML

<div id="alt-donate-float">

Please support ![NextPVR](pub/skins/npvr/images/logo_small_dark.png
"NextPVR") [![Please support
NextPVR](pub/skins/npvr/images/donate_small.png
"Please support NextPVR")](http://www.nextpvr.com/donate/ "Please support NextPVR")

</div>

</div>

<div id="content" class="wiki-page" role="main">

<div id="wikitext">

This system uses [DVBGuide](http://www.dvbguide.com/) to capture OTA
programme data as transmitted by the broadcaster , and save it to an
XMLTV file which can be updated at a quiet time.

<div class="vspace">

</div>

## OTA2XML Features

Although NextPVR has easy to use [OTA EPG](Configuration.OTAEPG)
features built in, using DVBGuide to create an XMLTV file has some
benefits:

<div class="vspace">

</div>

  - Supports "encrypted" EPG for UK Freesat
  - Use of an intermediate XMLTV file allows for pre-processing, for
    example adding extra details to the description field such as audio
    format and aspect ratio.
  - Useful if your OTA listings are slow to load and display.

<div class="vspace">

</div>

## Usage

Download and install DVBGuide from
[dvbguide.com.](http://www.dvbguide.com/). Then create a [Windows batch
file](Configuration.BatchFiles) to run DVBGuide and capture the data
required. Here is an example:

<div id="sourceblock1" class="sourceblock">

<div class="sourceblocktext">

<div>

@echo off  
rem  
rem Batch file to capture DVBEPG from Canal Digital Cable and Riks-Tv
antenna  
rem  
rem change to working directory  
rem  
  
C:  
CD \\DVBCollector  
rem  
rem Get rid of old .xml files  
rem  
del /Q \*.xml  
rem  
rem Now collect all epg from cable provider, by "cut and try" it is
found to be on 394000 MHz, QAM64  
rem  
dvbguide -fX -aC -c394000 -e1800 -m64QAM -s6950
-oc:\\DVBCollector\\DVBC-EPG.xml  
rem  
rem Now there are four dvb-t frequencies transmitting epg for the
channels on that mux only  
rem so we have to collect from each freq. in turn  
rem  
dvbguide -fX -aT -c490000 -e1800 -b8 -oc:\\DVBCollector\\DVBT1-EPG.xml  
dvbguide -fX -aT -c586000 -e1800 -b8 -oc:\\DVBCollector\\DVBT2-EPG.xml  
dvbguide -fX -aT -c682000 -e1800 -b8 -oc:\\DVBCollector\\DVBT3-EPG.xml  
dvbguide -fX -aT -c786000 -e1800 -b8 -oc:\\DVBCollector\\DVBT4-EPG.xml  
rem  
rem merge the two first temporary epg-files  
rem  
Xmltvmerge DVBT1-EPG.xml DVBT2-EPG.xml /output:Temp1.xml  
rem  
rem merge the next two. In theory all files could be merged at once,  
rem but that crashes xmltvmerge (possibly because of a bug)  
rem  
Xmltvmerge DVBT3-EPG.xml DVBT4-EPG.xml /output:Temp2.xml  
Xmltvmerge Temp1.xml Temp2.xml /output:DVBT-EPG.xml  
rem  
rem finally merge all togather  
rem  
Xmltvmerge DVBC-EPG.xml DVBT-EPG.xml /output:TVGuide.xml  
copy TVGuide.xml D:\\XMLTV\\  

</div>

</div>

<div class="sourceblocklink">

[\[$\[Get Code\]\]](Configuration.EPGOTA2XML?action=sourceblock&num=1)

</div>

</div>

</div>

<span style="font-size:69%">*Page last modified on January 09, 2012, at
06:35 AM*</span>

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

[Wiki Login](Configuration.EPGOTA2XML?action=login)

[Page History](Configuration.EPGOTA2XML?action=diff)  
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
