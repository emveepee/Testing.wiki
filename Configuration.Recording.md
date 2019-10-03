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

# Recording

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

[![](Configuration.Recording?action=download&upname=ConfigurationRecording1.png)](Configuration.Recording?action=imagelink&i=ConfigurationRecording1.png)

</div>

This tab contains configuration options for the recordings related
features of NextPVR.

<div class="vspace">

</div>

<div class="toc">

<span id="toc"></span>**On this page...**
([hide](javascript:toggle\('tocid'\);))

  - [Recording](#toc1)
      - [Initial Recording List](#toc2)
      - ['Whats New' Days](#toc3)
      - [Recording Directories](#toc4)
      - [Default to recording with the most space available (local paths
        only)](#toc5)
      - [Use out-of-process digital recording](#toc6)
      - [Block shutdown while recording](#toc7)
  - [Default Padding](#toc8)
      - [Pre-Padding Mins](#toc9)
      - [Post-Padding Mins](#toc10)
      - [Recurring Match](#toc11)
      - [Avoid duplicate recordings where possible](#toc12)
  - [Import / Export Recordings](#toc13)
      - [Import Recordings](#toc14)
      - [Export Recordings](#toc15)

</div>

<div class="vspace">

</div>

## <span id="toc1"></span> Recording

Configuration options for the [Recordings screen](Manual.Recordings).

<div class="vspace">

</div>

### <span id="toc2"></span> Initial Recording List

Set the default recordings list view.

<div class="vspace">

</div>

### <span id="toc3"></span> 'Whats New' Days

Set the maximum age (in days) of a recording in order for it to appear
in the What's New view.

<div class="vspace">

</div>

### <span id="toc4"></span> Recording Directories

Configure the locations used to store and archive recorded TV Shows.

<div class="vspace">

</div>

### <span id="toc5"></span> Default to recording with the most space available (local paths only)

Commonly referred to as 'spread mode'. To use it, first define your
default and additional recording folders.

If enabled, NextPVR will send new recordings to whichever path has the
most available space. You can also explicitly send one-off and recurring
recordings to paths you define here, and you can use the Archive
function to move recordings around.

Tip: if you have a recording location you want to be able to use for
specific recordings or archiving, but don't want recordings going there
automatically based on disk space, then share the directory in Windows
and then define the path in as network location. NextPVR will then
ignore it when considering locations based on disk space.

<div class="vspace">

</div>

### <span id="toc6"></span> Use out-of-process digital recording

Set whether to use a separate process to manage digital recordings more
stable. It is suggested to only disable this feature if recommended by a
forum knowledgeable support forum member.

<div class="vspace">

</div>

### <span id="toc7"></span> Block shutdown while recording

Set whether shutdown operations should be blocked giving a 'NextPVR is
currently recording' message as the status on the Vista and higher
'force close' screen. This does not apply to standby/hibernate
operations as Microsoft doesn't support this.

Note that this feature requires [NextPVR
Tray](QuickStart.InstalledParts) to be running.

<div class="vspace">

</div>

## <span id="toc8"></span> Default Padding

In some areas, the TV Guide and the actual start and finish times of TV
shows can differ. These options allow you extend the recording so shows
don�t get cut off if it starts earlier or finishes later than the
published times.

<div class="vspace">

</div>

### <span id="toc9"></span> Pre-Padding Mins

The number of minutes to record *before* the scheduled start of a show.

<div class="vspace">

</div>

### <span id="toc10"></span> Post-Padding Mins

The number of minutes to record *after* the scheduled start of a show.

<div class="vspace">

</div>

### <span id="toc11"></span> Recurring Match

Set the way NextPVR will match the titles of the show when processing
season recordings.

**Match Exact Title** will only record the show if the title exactly
matches. For example, setting a season recording for "Match of The Day"
will not result in "Match of The Day Two" being recorded.

**Match Start Of Title** will only record the show if the start of the
title matches. For example, setting a season recording for "The Best TV
Show" will cause "The Best TV Show : Part 2" "The Best TV Show : Part 3"
to also be recorded.

<div class="vspace">

</div>

### <span id="toc12"></span> Avoid duplicate recordings where possible

Set if NextPVR should not record shows which have previously been
recorded. Note that this function requires an [EPG](Configuration.EPG)
which uniquely identifies each show and episode, as of September 2011,
only the [Schedules Direct EPG](Configuration.EPGSchedulesDirect) source
for North America provide this.

<div class="vspace">

</div>

## <span id="toc13"></span> Import / Export Recordings

These options allow you to import and export XML files containing
recordings information. This can be useful when re-installing NextPVR or
even Windows itself.

<div class="vspace">

</div>

### <span id="toc14"></span> Import Recordings

Imports recordings from a specified XML file. It is also possible to
import a .ts file as a recording it has associated metadata.

<div class="vspace">

</div>

### <span id="toc15"></span> Export Recordings

Will export the details of all the recordings held in the NextPVR
database to *recording-backup.xml* and *recurring-backup.xml* in the
[data directory](QuickStart.InstalledParts#directories).

</div>

<span style="font-size:69%">*Page last modified on November 29, 2013, at
01:33 PM*</span>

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

[Wiki Login](Configuration.Recording?action=login)

[Page History](Configuration.Recording?action=diff)  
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
