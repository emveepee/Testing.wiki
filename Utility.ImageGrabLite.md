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

# Image Grab Lite

<div id="alt-donate-float">

Please support ![NextPVR](pub/skins/npvr/images/logo_small_dark.png
"NextPVR") [![Please support
NextPVR](pub/skins/npvr/images/donate_small.png
"Please support NextPVR")](http://www.nextpvr.com/donate/ "Please support NextPVR")

</div>

</div>

<div id="content" class="wiki-page" role="main">

<div id="wikitext">

ImageGrabLite is a small utility program inspired by JavaWiz's
WizImageGrab, and based on SearchLite's online search engine. If you
haven't run SearchLite before the searches will get metadata and cover
art from thetvdb.com, tvrage.com and themoviedb.org.

ImageGrabLite is self-contained so you need not install
[SearchLite](Plugin.SearchLite).

You can run it from the command line for testing or add to the Script
batch file(s). It must be run from the NPVR Program Files folder because
it uses NPVR plugin DLLs.

<div class="vspace">

</div>

## Downloading and Installing

The latest version of the imageGrabLite utility is here

[Download:imageGrabLiteSetup.7z](Utility.ImageGrabLite?action=downloadman&upname=imageGrabLiteSetup.7z)
(1126 downloads)

Uncompress the file and run imageGrabLiteSetup.exe; it will
automatically install to the appropriate NPVR folders.

<div class="vspace">

</div>

## Requirements

This plugin requires NextPVR v3.1.1+. This plugin will access the
Internet. No personal information (other than your IP) will be sent.

<div class="vspace">

</div>

## Configuration

imageGrabLite configuration takes place on the command line. Typical use
of the utility is in one of the predefined NextPVR batch files (e.g.
PostProcessing.bat).

NOTE: If you test imageGrabLite by running it manually, "--oid
\<value\>" corresponds to the npvr.db3 **scheduled\_recording.oid**
value for the recording of interest. During normal NextPVR batch
processing this value is passed in parameter 3, hence use of "--oid %3"
in the batch file examples below.

Also, fully qualified filename examples below correspond to 32 bit
systems. Change these examples according to your own file locations.

<div class="vspace">

</div>

1.  To grab images for individual recordings when started, add the
    following line to ParallelProcessing.bat:
    <div class="vspace">
    </div>
    "C:\\Program Files\\NPVR\\imageGrabLite.exe" --oid %3
    <div class="vspace">
    </div>
2.  If you want to grab images and rename individual recordings add the
    following line to PostProcessing.bat:
    <div class="vspace">
    </div>
    "C:\\Program Files\\NPVR\\imageGrabLite.exe" --oid %3 --rename
    <div class="vspace">
    </div>
    Your recording filenames will change from the NPVR default to
    **Series.S\#\#E\#\#.Episode**. Movies will be renamed to
    **MovieTitle (year)** format when imageGrabLite is able to determine
    year of release.
    <div class="vspace">
    </div>
3.  If you want the internal NextPVR season and episode information to
    override anything found online, add "--season" to your command line.
    <div class="vspace">
    </div>
4.  If you want to rename recordings to **Series.Episode** format, use
    the "--subtitle" option. Option "--subtitle" also serves as a backup
    renaming format when used with options "--rename" and/or "--season"
    (e.g. if the web search fails or season recording information is
    missing).
    <div class="vspace">
    </div>
5.  If you want to grab images when new recordings are scheduled during
    EPG update, add the following line to PostUpdateEPG.bat:
    <div class="vspace">
    </div>
    "C:\\Program Files\\NPVR\\imageGrabLite.exe" --updateepg
    <div class="vspace">
    </div>
6.  If you are using Schedules Direct or another zap2it based EPG add
    "--zap2it" to the command line to stop searching files that aren't
    marked as movies on themovedb.org.
    <div class="vspace">
    </div>
7.  To create XBMC compatible .NFO files to preserve all imageGrabLite
    information, add the following line to ParallelProcessing.bat or
    PostProcessing.bat:
    <div class="vspace">
    </div>
    "C:\\Program Files\\NPVR\\imageGrabLite.exe" --oid %3 --nfo
    <div class="vspace">
    </div>
    The "--rename" option may be used along with the "--nfo" option in
    PostProcessing.bat. In those cases imageGrabLite will either rename
    files as previously described, or create .NFO files when the
    recording can't be found online or otherwise renamed.
    <div class="vspace">
    </div>
    Note that if the file can be renamed, existing NFO files for that
    file will be deleted.

$ To rename and move live recording created in the live tv folder in EPG
Mode add --live

<div class="vspace">

</div>

1.  If you want to reverse the imageGrabLite renaming operation for
    testing or other reasons, use the "--reset" parameter manually on
    the command line, e.g.:
    <div class="vspace">
    </div>
    "C:\\Program Files\\NPVR\\imageGrabLite.exe" --oid \<value\> --reset
    --zap2it
    <div class="vspace">
    </div>
    This will revert the recording back to the NextPVR default filename.

<div class="vspace">

</div>

## File Exclusion

If you want to exclude generic file name patterns from searching, modify
excluded.txt in the Plugins\\SearchLite folder. You can have as many
real regular expression searches as you'd like. For example, to exclude
any show with news just enter

<div class="vspace">

</div>

``` 
  News

  Regular expression assume *News*
```

A unique name would be

<div class="vspace">

</div>

``` 
  ^Criminal Minds$
```

In some cases there are specific channels that don't return many
matches. To exclude channels use the SkipChannels option in
excluded.txt, e.g.:

<div class="vspace">

</div>

``` 
  SkipChannels=54, 56
```

Files that aren't found are marked in Plugins\\SearchList\\Skips

Files that are found are in Media\\Shows as .xml and .jpg

<div class="vspace">

</div>

## Bulk Execution

This batch file will run ImageGrabLite against all the recordings in
your database. Thanks to
[JavaWiz](http://forums.nextpvr.com/member.php?11681-JavaWiz).

NOTE: This batch file requires that you have
[sqlite3.exe](https://www.sqlite.org/2015/sqlite-shell-win32-x86-3090200.zip)
installed.

<div class="vspace">

</div>

  - Download
    [Download:IGLBatch.zip](Utility.ImageGrabLite?action=downloadman&upname=IGLBatch.zip)
    (1 downloads)
  - Uncompress the file.
  - Check that the first four SET commands in the extracted IGLBatch.bat
    file are suitable for your environment and reflect the IGL command
    parameters you want to run.
  - Make a copy of your npvr.db3 file.
  - Run IGLBatch.bat.

<div class="vspace">

</div>

## Support

This plugin is discussed in the [3rd Party Plugins Utilities & Skin
support
forum](http://forums.nextpvr.com/forumdisplay.php?51-Add-ons-3rd-party-plugins-utilities-and-skins)

<div class="vspace">

</div>

## Un-installation

Remove any invocation of imageGrabLite.exe in your Scripts batch files,
delete the executable.

<div class="vspace">

</div>

## Source Code

Source code is currently not available.

<div class="vspace">

</div>

## Todo

Development is informal and ongoing.

<div class="vspace">

</div>

## Author(s)

Developed by
[mvallevand](http://forums.nextpvr.com/member.php?8683-mvallevand).

<div class="vspace">

</div>

## History

v2.2.5432.32981 16 Nov 2014)

  - download .fanart.jpg
  - strip extra characters after SE
  - force specific TVDB series

v2.2.5433.16677(2 Nov 2014)

  - search for season/episode matches first

v2.2.5416.30262 (30 Oct 2014)

  - \--zap2it checks for bad metadata d/ls

2.2.5399.23174 (13 Oct 2014)

  - updates database with season and episode
  - misc fixes

2.2.5124.26115 (11 Jan 2014)

  - .nfo and .rename conflict
  - possible to creating empty directories with --live

v2.2.5037.36382 (16 Oct 2013)

  - \-- changes for bad folder set in config.xml

v2.2.5032.35170 (11 Oct 2013)

  - \-- .NET 40 for NextPVR 3

Previous Versions

v1.2.1.35094 (24 April 2013)

  - \--language option not working with thetvdb

[Download:imageGrabLiteSetup-v1.7z](Utility.ImageGrabLite?action=downloadman&upname=imageGrabLiteSetup-v1.7z)
(35 downloads)

v1.2.0.42647 (6 March 2013)

  - forced daily recording not always renaming

v1.2.0.42580 (1 March 2013)

  - leave tvshow.nfo when needed for XBMC

v1.2.0.401 (23 February 2013)

  - Added --subtitle description.

v1.2.0.401 (22 February 2013)

  - Created Wiki document; copying information from various forum posts.

v0.0 (26 June 2011)

  - Initial beta release.

<div class="vspace">

</div>

-----

Category:[Utility](Category.Utility)

</div>

<span style="font-size:69%">*Page last modified on December 29, 2015, at
06:00 PM*</span>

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

[Wiki Login](Utility.ImageGrabLite?action=login)

[Page History](Utility.ImageGrabLite?action=diff)  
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
