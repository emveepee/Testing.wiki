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

# Music Box 4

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

[![](Plugin.MusicBox4?action=download&upname=MusicBox4Main.jpg)](Plugin.MusicBox4?action=imagelink&i=MusicBox4Main.jpg)

</div>

Music Box 4 is a plugin that does not use a directory structure for
holding music files. It is based on
[psycik's](http://forums.gbpvr.com/member.php?5002-psycik) MusicLibrary
2 and 3 plugin, updated and refreshed for NextPVR.

<div class="vspace">

</div>

  - It supports basic ID3v1 and ID3v2 tag reading.
  - Multiple Directories/Drives for media
  - Playlists - M3U importing now supported
  - Album Art (including embedded)
  - Album Art Downloading
  - Music Collections
  - Jukebox mode
  - CUE file support
  - Audioscrobbling/Last.FM updating (TBD)

<div class="vspace">

</div>

### Album Compilation Menu

<div>

[![](Plugin.MusicBox4?action=download&upname=MB4Playlist3.jpg)](Plugin.MusicBox4?action=imagelink&i=MB4Playlist3.jpg)

</div>

### Standard Jukebox View

### Icon Jukebox View

<div>

[![](Plugin.MusicBox4?action=download&upname=MB4Playlist2.jpg)](Plugin.MusicBox4?action=imagelink&i=MB4Playlist2.jpg)

</div>

<div class="vspace">

</div>

## Downloading and Installing

The latest version of the MusicBox4 plugin is v10.0.1

Uncompress and run the installer. The installer only includes support
for the Default skin (thanks to Jaggy). If your preferred skin doesn't
support MB4, the Default skin will be used but the look and feel may not
match.

**Music Box4 - 9.4**
[Download:MusicBox4.7z](Plugin.MusicBox4?action=downloadman&upname=MusicBox4.7z)
(2263 downloads)

<div class="vspace">

</div>

## Explanation of Components

Here is what the different DLLs do:

Tag-lib-sharp.dll is an external tag reader ultraid3lilb.dll is an
external (MP3 only) tag reader. Interop.wmp.dll - this is the Windows
Media player DLL.

<div class="vspace">

</div>

## Requirements

This plugin has been tested with NextPVR v2.1.4 and above - it requires
the .NET 2.0 framework to be installed.

It uses the following external id3 tag libraries.

UltraID3Lib - this is a very good, MP3 only tag reader. It supports
album art within mp3 files and can be downloaded from
<http://home.fuse.net/honnert/UltraID3Lib/>

Taglib-sharp - this library handles almost anything you can throw at it,
and also handles embedded album art. Available from
<http://download.banshee.fm/taglib-sharp>

For your convenience these libraries are preinstalled, Taglib-sharp in
the NPVR Program directory and UltraID3Lib in the NPVR
Program\\plugins\\common directory.

<div class="vspace">

</div>

## Configuration

Configuration is done through standard NextPVR Config by right clicking
on the NextPVR screen

<div class="vspace">

</div>

### General

  - **Database settings** - set the type and location of your MusicBox4
    database file
  - **Always Query** - on by default means every key press re-queries
    the database. To improve performance, turn this off, this will mean
    navigating the left hand screen will only update unless you press
    enter, or move off the left hand screen.
  - **Play Button Queues** - Make the play button queue tracks instead
    of starting a new playlist.
  - **Delete Dead Files** will remove missing files from the database
    that cannot be found during a scan
  - **Insanely Stupid Amount of Logging** Special logging, makes huge
    logs files, so only do so on request.
  - **Internal ML2 Logging** - Creates a separate log file for MusicBox
    - kept in NPVR\\Logs directory\*

<div class="vspace">

</div>

### View

  - **Remove (All) option** - remove the (ALL) option from the left
    panel. Designed for people with very large collections
  - **Sort By Track** - sets the default sort to track, off, sorts
    alphabetically - in NPVR change from Home Menu
  - **Remove "The"** remove's "The" or "A" from the start of an artist
    and puts it at the end, e.g Perfect Circle, The

<div class="vspace">

</div>

### Playlists/Playing

  - **Default Random Period** - how many mintues of music to play when
    the random playlist button or menu option is hit.
  - **Jukebox Mode Wait Time** - *tkgafs* - once MB4 has been started
    and opened, if it is just left, after this period of time, in
    seconds, a random playlists will be started - 0 to turn off.
  - **At the End of a Random Playlist** - start a new random playlist or
    just stop.
  - **M3U Playing Indicator** - adds "(M3U)" to the end of an imported
    playlist.
  - **Remote Text Entry** - use remote text entry rather that the
    OnScreen keyboard for saving playlist names.\*
  - **Random Always ALL/ALL** - when in random ML2 will normally take
    what is currently shown in the title screen as it's selection of
    tracks to create a random play list from. This option just forces
    ML2 to always select all tracks before creating a playlist
  - **While Playing Show** set the default viewing. Also sets whether
    playback position is shown.\*
  - **Export/Import Playlists** Exports play lists held in the DB to
    files, can be used before/after an upgrade\*

<div class="vspace">

</div>

### Media Library/Collections

  - **Set the paths and collections** - set paths and collections
    details below.

<div class="vspace">

</div>

### Library Update

  - **Fast Scan Interval** - the number of hours between fast scans -
    only updated those files that have changed - added/deleted or
    renamed, since the last scan O to disable.
  - **Skip File Name** - customizable file name for skipping a directory
    from the main database - this used to be hard coded as noindex.txt
  - **Skip file Recursive** - whether to skip all files in a directory
    structure rather that just the individual directory.

<div class="vspace">

</div>

### Last.FM

  - Last.FM/Audioscrobbler settings for uploading current listened to
    tracks to the Last.FM social website This has never been tested
    looking for volunteers.

<div class="vspace">

</div>

### Album Art

Album Art is read from a file folder.jpg or default.jpg, cover.jpg in
the directory containing the MP3 file. UltraID3 lib is included this
will attempt to read embedded album art.

In order album art is read: Embedded in track Song name.jpg Album
name.jpg Folder.jpg Default.jpg.

<div class="vspace">

</div>

### FanArt and Backdrops

MusicBox4 is automatically configured to download and display music
artist backdrops from the great collection at htbackdrops.com in the
Jukebox view. The art is stored in the NextPVR Data Folder
Media\\Artists and you will need to create this folder. The config
settings for this in MusicBox.xml are

<div class="vspace">

</div>

``` 
      <DownloadFanart>true</DownloadFanart>
      <ArtistFanart>true</ArtistFanart>
```

Additionally when no art is found it will look in your Skin folder for
generic art for display for the folder
Skin\\Default\\MusicBox4\\Backdrops

This is the setting for it.

<div class="vspace">

</div>

``` 
      <DefaultFanart>true</DefaultFanart>
```

Some nice generic is available here

<http://www.htbackdrops.com/v2/thumbnails.php?album=9>

<div class="vspace">

</div>

### Configuring Paths

In the config app under **Media Library/Collections**

Specify the directories where media is housed. When starting for the
first time a default path of C:\\ is included. This can be deleted. It
will be attached to a collection called system. See below for an
explanation of collections.

Paths are stored in the MusicBox4 database.

These are collections of music, say Xmas, Kids etc.

  - First set up the all paths that will be used in the system - these
    will all appear under the system heading
      - eg: C:\\Music\\Xmas, C:\\Music\\Kids, C:\\Music\\EverythingElse
  - The Click on Collections, then click new collection - name the
    collection in the pop up box, and choose the paths for that
    collection
      - eg Xmas - choose the C:\\Music\\Xmas path
  - Click ok. - You should now have "System" at the top with 3 paths in
    it, and under "collections" there should be "Xmas" with one path.
  - To set a collection is default (rather than system), right click on
    the collection name and set as default.

Confused yet?? Try it and see.

Now you can scan everything, if you've made changed to the collections
they will need to be saved for the scan to work.

<div class="vspace">

</div>

## Using the Plugin

### Library Screen

  - Press the right and left buttons to navigate between the Artists,
    Albums and titles.
  - Pressing "Play" on the Artists will play all songs by the selected
    artist
  - Pressing "Play" on the Album will play all songs from that album
  - Pressing "Play" on each title will play that song
    <div class="vspace">
    </div>
  - Pressing the OK/Enter will shuffle the selected songs instead of
    creating a new playlist. On the tracklisting it will give several
    options to Play or Queue
    <div class="vspace">
    </div>
  - A random playlist can be generated by pressing the Red Button
    (Alt-R). The amount of time the playlist will try to fill is
    selected in the config app (Default Random Period)
    <div class="vspace">
    </div>
  - There is a context sensitive menu accessible with the Menu button -
    home key to change views, options and select Random play without a
    button on the remote.
    <div class="vspace">
    </div>
  - The Options sub menu contains options for changing the sort order of
    tracks, switching between collections and genre updating the
    library\* and a few other options.
    <div class="vspace">
    </div>
  - The Green key (Alt-G) switches MusicBox4 from an Artist/Album/Title
    configuration to Compilation/Artist/Title and Genre/Artist/Title
    <div class="vspace">
    </div>
  - Ctrl-K (record on Hauppauge remotes) removes an entry from a
    playlist
    <div class="vspace">
    </div>
  - You can use your remote control key pad to "type" letters, these
    will make the cursor jump to the first artist, album or genre
    starting with those letters. With the Hauupauge 45 Key remote "Prev
    Channel" button (CTRL-W) to erase a character, the '\*' to shift
    between Caps lock on or off - has no effect while searching, space
    is the '0' key. Press ok to accept that entry and clear or move to
    the right.
    <div class="vspace">
    </div>
  - Pressing the Yellow (Alt-Y) button will show the playlists screen.

<div class="vspace">

</div>

### Playlist Screen

  - If playing, the playlist screen will show tracks currently playing.
    <div class="vspace">
    </div>
  - The last played Playlists is saved for replay

Press the Ctrl-K key (record) to delete a playlist. M3U playlists will
come back in the next scan. - \[B\]- NOT YET IMPLEMENTED\[/B\]

Pressing the record key on a track will delete the track from the
playlist, if playing, it will restart the current play after deletion.

If a track has been identified as having an associated cue file by
showing "(CUE)" on the title, this track can be "opened" by hitting
enter (ok) on it, this will show all of the sub tracks - and as the
track plays it will update with the currently playing. **NOTE:** hitting
next or previous track will skip to the next track in the playlist, not
the next track in that cue file\!\! \[B\]- NOT YET IMPLEMENTED\[/B\]

<div class="vspace">

</div>

### CUE Files

psycik used to listen to a Trance radio show every week from Holland.
These are 2 hour long sets, and what some people do is add a cue sheet
for these large mp3s. Psycik implemented CUE files as a way of showing
the contents of a large, radio show mp3 file. It just means it shows
what track you're up to.

Originally Cue files were used for ISO files. Or using tools like
mp3Direct cut, it will take a cue file and split the mp3 tracks up into
individuals for storing on a an audio cd.

<div class="vspace">

</div>

## Support

This plugin is discussed in the [Recording2, MusicLibrary2, SystemStatus
Support forum](http://forums.gbpvr.com/forumdisplay.php?f=19)

<div class="vspace">

</div>

## Source Code

<div class="vspace">

</div>

## Known Limitations

  - I sure there are some more.

<div class="vspace">

</div>

## Donations

If you feel like you would like to donate to Psycik for the original
MusicLibrary 2 or 3.
<http://gbpvr.com/pmwiki/pmwiki.php/Plugin/MusicLibrary3>

<div class="vspace">

</div>

## Todo

  - Create an album table
  - Better support for boxed sets multiple disk CD's
  - Multiple artists? - add option to take '&' 'and' '/' 'feat' and
    treat as sep artists, exclude certain ones (Simon and Garfunkel"
  - Change remote text entry to be a screen (ala winamp), search
    everything, not just the one field.

<div class="vspace">

</div>

## Author(s)

[mvallevand](Profiles.Mvallevand?action=edit)
[psycik](Profiles.Psycik?action=edit) [jaggy](Plugin.Jaggy?action=edit)

<div class="vspace">

</div>

## History

**10.0** **25-Aug-2015**

  - various fixes

**9.4** **11-July-2012**

  - Remove debug popup, turn off options when folders not found.

**10-July-2012**

  - Music Fanart (backdrop) support display and automatic downloads

**9.3** **14-December-2011**

  - Improved mouse support
  - Navigate in music

**9.2 Beta** **22-July-2011**

  - Improved handling of files with no album tag
  - Multiple issues resolved with single folders containing several
    files
  - Added @controlSelected for active column

**02-July-2011**

  - Album art downloading
  - FSW updates
  - Pause changes for 2.1.4

**9.1 Beta**

**29-May-2011**

  - Album view on menu
  - Delay screen write option
  - Update UltraID3Lib
  - Added IDV3v22 tag support

**26-May-2011**

  - Added new Album Artist View options

**23-May-2011**

  - Completed the re-write from ML3 to MB4 - Thanks to Jaggy and ACTCMS
    for lots of alpha testing and valuable comments

Category:[Music](Category.Music) [Plugin](Category.Plugin)

</div>

<span style="font-size:69%">*Page last modified on October 06, 2015, at
01:58 AM*</span>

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

[Wiki Login](Plugin.MusicBox4?action=login)

[Page History](Plugin.MusicBox4?action=diff)  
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
