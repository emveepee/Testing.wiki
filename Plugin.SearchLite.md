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

# Search Lite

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

![](Plugin.SearchLite?action=download&upname=SearchLite.jpg)

</div>

SearchLite is a search plugin for NextPVR. It uses the NEWA search
engine to search and also queries TVDb.com and TMDB.org to get
television and movie program information and artwork.

<div class="vspace">

</div>

## Downloading and Installing

The latest version of the SearchLite plugin is v1.4.6

[Download:SearchLiteSetup.7z](Plugin.SearchLite?action=downloadman&upname=SearchLiteSetup.7z)
(2676 downloads)

Uncompress the file and run SearchLiteSetup.exe and it will
automatically install to the appropriate NPVR folders.

<div class="vspace">

</div>

## Requirements

This plugin requires NextPVR v3.1.1+ This plugin will access the
Internet. No personal information (other than your IP) will be sent.

<div class="vspace">

</div>

## Configuration

Normally no configuration is necessary, host and client modes are
automatically detected. Firewall access to NEWA running on your prime
NextPVR server may be required.

<div class="vspace">

</div>

## Using the Plugin

# Normal Searches

\- Enter text with the the keyboard or via cellphone style on a remote

\- Backspace or Rewind to erase the previous character

\- Use the \* (asterisk) to switch to mixed case queries

\- Ctrl-F or Fast Forward turn on accented characters. Due to a
limitation of SQLite when accents are used, a case specific search is
required.

\- Ctrl-K or Record key to quick record or cancel a recording  
\- Alt-G or Green keys toggles sort by name / date  
\- Alt-R or Red loads NEWA saved searches  
\- Alt-Y or Yellow key to toggle search criteria  
  
"Title" Title contains search text  
"Detail" Subtitle - Description contain search text  
"Start" Title starts with search text  
"Exact" Title exactly matches search text  

If you search 2 characters or less you get a list in names order (with a
count), and you can drill down on the search by hitting enter. Note 1-2
character names (ie V) can be searched in Exact mode.

<div class="vspace">

</div>

# Search Results

Hitting Enter on a returned program from your EPG gets additional
details from web services provided by theTVDb.com and themoviedb.org
storing show metadata to Media\\Shows You can optionally download a
"cover" for these shows to Media\\Shows.

<div class="vspace">

</div>

<div>

![](Plugin.SearchLite?action=download&upname=SearchLite3.jpg)

</div>

If you have whurlston's [YouTube plugin](Plugin.YouTube) installed you
can also view available movie trailers

<div class="vspace">

</div>

<div>

![](Plugin.SearchLite?action=download&upname=SearchLite4.jpg)

</div>

If you have Exact mode search on, when the search isn't found in your
EPG SearchLite will still look it up online.

You can save searches to NEWA from the NPVR Button menu at the top

<div class="vspace">

</div>

# NEWA Saved Searches

From the Recall Button menu you can list NEWA saved searches. Hitting
Enter gives you an option to Delete or Run the search. You can also run
the search with the Ctrl-P Play button

From normal searches you have the option to save a new query to NEWA The
filename will be the Phrase + Date/Time

If a search is not found you will be prompt to save to NEWA

<div class="vspace">

</div>

# NEWA Auto Run

From the button bar you run force an NEWA Auto Run at any time, if you
want to schedule on each startup add this file in the
DataDirectory\\Plugins\\SearchLite\\SearchLite.xml  

<div class="vspace">

</div>

<div id="sourceblock1" class="sourceblock">

<div class="sourceblocktext">

<div>

\<?xml version="1.0"?\>\\\\  
\<settings\>\\\\  
\<PluginSettings\>\\\\  
\<SearchLite\>\\\\  
\<AutoRecordStartup\>true\</AutoRecordStartup\>\\\\  
\</SearchLite\>\\\\  
\</PluginSettings\>\\\\  
\</settings\>\\\\  

</div>

</div>

<div class="sourceblocklink">

[\[$\[Get Code\]\]](Plugin.SearchLite?action=sourceblock&num=1)

</div>

</div>

<div class="vspace">

</div>

# Ratings Searches

If shows in your guide are rated you can search on ratings several ways.
Rating seach is based on a . (period) in the first 3 characters of the
search.

You can either limit based on a number (1. 2.5 3.0 etc) or number of
stars equal to number of periods . (one period) zero (note now to
eliminate 0 and 0.5 rated movies from the list .. two stars etc

.A, .B etc will show all movies with the starting letter

<div class="vspace">

</div>

# Past Searches

Normal searches in SearchLite are based on the future EPG show. There is
an exception, an experimental search for all recorded (and failed) files
in your database. To get this mode search with just the \< (less than)
key.

<div class="vspace">

</div>

## Support

This plugin is discussed in the [Plugin & Skin support
forum](http://forums.gbpvr.com//forumdisplay.php?17-Plugin-amp-Skin-support)
You may also want support check support for NEWA [Enhanced Web Admin
(EWA)](http://forums.gbpvr.com//forumdisplay.php?21-Enhanced-Web-Admin-EWA)
[EWA
Wiki](http://gbpvr.com/pmwiki/pmwiki.php/EnhancedWebAdmin/EnhancedWebAdmin)

<div class="vspace">

</div>

## Source Code

Source code is currently not available.

<div class="vspace">

</div>

## Known Limitations

You cannot schedule and cancel recordings without doing a second search.

<div class="vspace">

</div>

## Todo

  - Scheduling recurring recording
  - Renaming files based on episode information.

<div class="vspace">

</div>

## Author(s)

Developed by
[mvallevand](http://forums.gbpvr.com/member.php?8683-mvallevand)

<div class="vspace">

</div>

## History

``` 
 18 May 2014
 v2.0.5251  Fixed long outstanding problem with extra directories

 11 October 2013
 v2.0.5032  .NET .40
```

Past Versions

[Download:SearchLiteSetup-v1.7z](Plugin.SearchLite?action=downloadman&upname=SearchLiteSetup-v1.7z)
(109 downloads)

``` 
 22 February 2012
   v1.2.0.401 imageGrabLite - changed current version note (Braklet)
 14 October 2012
   v1.4.6 - changes for NEWA channel splitting, include old
          - has old change to match NextPVR schedule popup
 03 March 2012
   v1.4.5.4 - @channelNumber error on NEWA Saved searches
 28 February 2012
   v1.4.5.3 - Misc fixes, added @channelNumber/Name fields
 07 February 2012
   v1.4.5.2 - Fix when search not found online
            - experimental TV themes.
 03 February 2012
   v1.1.3 imageGrabLite - error on original-air-date search
 29 January 2012
   v1.4.5.1 - Improved multi year online TVDb searching
   v1.1.2 (imageGrabLite)  Ditto
 26 January 2012
   v1.4.5 - Added trailer support using whurlston's YouTube Plugin.  Additional fixes, improves NEWA Run support
 22 January 2012
   v1.4.4.2 - Added new fields used by JustRetro Popup
 21 January 2012
   v1.4.4.1 - Fixed exact search
 21 January 2012
   v1.4.4 - Improved Star-rating support, fixed saved-search bug.
 18 January 2012
   v1.4.3 - Update for 2.3.6 NPVR (Genre, etc)
 26 December 2011
   v1.3? - Update from March-July not posted on wiki (oops)
 04 March 2011 :
   v1.3 - Changes for v2.0, misc fixes 
 05 September 2010 :
   v1.2 - Create recurring searches, misc fixes 
 15 August 2010 :
   v1.1 - Minor changes 
 11 August 2010 :
   v1.0 - Initial public release
```

Category:[Plugin](Category.Plugin)

</div>

<span style="font-size:69%">*Page last modified on May 18, 2014, at
06:43 PM*</span>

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

[Wiki Login](Plugin.SearchLite?action=login)

[Page History](Plugin.SearchLite?action=diff)  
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
