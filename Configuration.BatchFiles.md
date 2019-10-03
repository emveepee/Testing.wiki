<div id="outer-wrap">

<div id="wrapper">

<div id="inner-wrap">

<div id="logo">

[![NextPVR Documentation
Wiki](pub/skins/npvr/images/logo2.png)](/ "NextPVR")

</div>

<div id="header-links">

  - [Forums](http://forums.gbpvr.com/)
  - *[Wiki](Main.HomePage)*

</div>

<div id="menu">

  - [Home](http://www.nextpvr.com/)
  - [Features](http://www.nextpvr.com/features/)
  - [Screenshots](http://www.nextpvr.com/screenshots/)
  - [Downloads](http://www.nextpvr.com/downloads/)
  - [Support](http://www.nextpvr.com/support/)
  - [Licensing](http://www.nextpvr.com/licensing/)

</div>

<div id="main">

<div id="container">

<div id="alt-donate">

# Batch Files

<div id="alt-donate-float">

Please support ![NextPVR](pub/skins/npvr/images/logo_small_dark.png
"NextPVR") [![Please support
NextPVR](pub/skins/npvr/images/donate_small.png
"Please support NextPVR")](http://www.nextpvr.com/donate/ "Please support NextPVR")

</div>

</div>

<div id="content" class="wiki-page" role="main">

<div id="wikitext">

NextPVR allows you to use [Windows batch
files](http://en.wikipedia.org/wiki/Batch_file) to apply custom logic
and perform tasks before and after certain operations.

<div class="vspace">

</div>

<div class="toc">

<span id="toc"></span>**On this page...**
([hide](javascript:toggle\('tocid'\);))

  - [Where to put them](#toc1)
  - [How to create them](#toc2)
  - [Batch files executed by NextPVR:](#toc3)
      - [ParallelProcessing.bat](#toc4)
      - [PostProcessing.bat](#toc5)
      - [PostCancel.bat](#toc6)
      - [UpdateEPG.bat](#toc7)
      - [PostUpdateEPG.bat](#toc8)
      - [Wakeup.bat](#toc9)
      - [PreArchiving.bat](#toc10)
      - [PostArchiving.bat](#toc11)
  - [Tips](#toc12)
  - [Examples](#toc13)

</div>

<div class="vspace">

</div>

## <span id="toc1"></span> Where to put them

Batch files should be stored in the Scripts\\ directory under the [data
directory](QuickStart.InstalledParts).

<div class="vspace">

</div>

## <span id="toc2"></span> How to create them

Batch files are just regular text files and can be created using Notepad
but saving '.bat' instead of '.txt'. As a batch file is a list of
Windows/DOS commands there's a lot of help on the internet regarding
authoring batch files and what they can do.

<div class="vspace">

</div>

## <span id="toc3"></span> Batch files executed by NextPVR:

NextPVR will run (execute) these named batch files if present.

<div class="vspace">

</div>

### <span id="toc4"></span> ParallelProcessing.bat

Run as soon as a recording begins. Commonly used for adding commercial
skipping functionality (comskip).

Arguments:

1.  filename - the full path and file name of the recording file.
2.  channel number - the channel number it is recording from.
3.  oid - unique identifier to the scheduled\_recordings table,
    applicable even if filename (%1) changes
4.  capture Oid - unique identifier to the device used for recording
5.  recording title - the title of the recording

<div class="vspace">

</div>

### <span id="toc5"></span> PostProcessing.bat

Run as soon as a recording ends. Commonly used for adding commercial
skipping functionality (comskip) or transcoding.

Arguments:

1.  filename - the full path and file name of the recording file.
2.  channelNumber - the channel number it was recorded from.
3.  oid - unique identifier to the scheduled\_recordings table,
    applicable even if filename (%1) changes
4.  capture Oid - unique identifier to the device used for recording
5.  recording title - the title of the recording

<div class="vspace">

</div>

### <span id="toc6"></span> PostCancel.bat

Run when a recording is cancelled while recording.

Arguments:

1.  filename - the full path and file name of the recording file.
2.  channel number - the channel number it was recorded from.
3.  oid - unique identifier to the scheduled\_recordings table,
    applicable even if filename (%1) changes
4.  capture Oid - unique identifier to the device used for recording
5.  recording title - the title of the recording

<div class="vspace">

</div>

### <span id="toc7"></span> UpdateEPG.bat

Run when the EPG update begins at the time specified in Settings.
Commonly used to update an XMLTV file used as the EPG source. No
arguments.

<div class="vspace">

</div>

### <span id="toc8"></span> PostUpdateEPG.bat

Run once the update EPG operation has completed. Commonly used for other
nightly maintenance/update tasks and with EPG processing enhancement
tools. No arguments.

<div class="vspace">

</div>

### <span id="toc9"></span> Wakeup.bat

Run after the PC resumes from sleep, before any recordings are started.
No arguments.

<div class="vspace">

</div>

### <span id="toc10"></span> PreArchiving.bat

Arguments:

<div class="vspace">

</div>

1.  source file - the full path and file name of the file to be
    archived.
2.  destination file - the full path and file name where the file will
    be archived to.
3.  recording oid - unique identifier to the scheduled\_recordings table

<div class="vspace">

</div>

### <span id="toc11"></span> PostArchiving.bat

Arguments:

<div class="vspace">

</div>

1.  source file - the full path and file name of the file to be
    archived.
2.  destination file - the full path and file name where the file will
    be archived to.
3.  recording oid - unique identifier to the scheduled\_recordings table

<div class="vspace">

</div>

## <span id="toc12"></span> Tips

Most of these scripts are run by the Recording Service which runs as
'Local System', not your normal desktop user. Among other things, mapped
network drives will not be there. Use \\\\server\\sharename or
\\\\ip\\sharename instead. Additionally, when a script runs the working
directory is NOT what you think it is\! Begin all scripts with a "cd"
command to set the working directory. example cd /d c:\\comskip or cd /d
e:\\mc2xml or even cd /d "%\~dp0" if you just want to run in the scripts
directory.

<div class="vspace">

</div>

## <span id="toc13"></span> Examples

These are examples of batch files which perform NextPVR related tasks.
Some users have also posted batch files they use on the
[forums](http://forums.gbpvr.com).

*Awaiting user submitted examples...*

</div>

<span style="font-size:69%">*Page last modified on October 28, 2013, at
11:07 AM*</span>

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

[Wiki Login](Configuration.BatchFiles?action=login)

[Page History](Configuration.BatchFiles?action=diff)  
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

<div id="footer-wrapper">

<div id="footer">

<div class="footer-col-left">

[![NextPVR](pub/skins/npvr/images/logo_small.png
"NextPVR")](/ "NextPVR")

</div>

<div class="footer-col1">

  - [Download](http://www.nextpvr.com/download/)
  - [Quick Start](http://www.nextpvr.com/quick-start/)
  - [System Requirements](http://www.nextpvr.com/system-requirements/)

</div>

<div class="footer-col2">

  - [Getting Involved](http://www.nextpvr.com/getting-involved/)
  - [Contact](http://www.nextpvr.com/contact/)
  - [Licensing](http://www.nextpvr.com/licensing/)

</div>

<div class="footer-col-right">

[![Please Support NextPVR](pub/skins/npvr/images/donate.png
"Please Support NextPVR")](http://www.nextpvr.com/donate/ "Please Support NextPVR")\<

</div>

<div id="copyright">

© 2011 pmwiki-2.2.74 NextPVR

</div>

</div>

</div>

</div>

<div class="clear">

</div>

</div>

</div>
