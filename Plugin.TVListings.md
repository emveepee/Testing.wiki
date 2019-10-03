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

# TV Listings

<div id="alt-donate-float">

Please support ![NextPVR](pub/skins/npvr/images/logo_small_dark.png
"NextPVR") [![Please support
NextPVR](pub/skins/npvr/images/donate_small.png
"Please support NextPVR")](http://www.nextpvr.com/donate/ "Please support NextPVR")

</div>

</div>

<div id="content" class="wiki-page" role="main">

<div id="wikitext">

# TV Listings

<div>

![](Plugin.TVListings?action=download&upname=TVListings_1.jpg)

</div>

<div class="vspace">

</div>

<div style="font-size: small;">

This plugin is a replacement for the built-in TV Guide and Recordings
plugins.

<div class="vspace">

</div>

### Features:

  - Same base functionality as the default TV Guide plugin
  - Same "Look & Feel" as the default TV Guide plugin
  - Support for multiple TV Guides
  - Support for video overlay
  - Immediate startup when activating the plugin - the complete listings
    will be loaded in the background
  - The plugin recognizes EPG-Updates and restarts loading the data
    automatically
  - Advanced "Details Popup":
      - Support for long descriptions (scrollable text)
      - Support for images, either loaded from the internet or from
        harddisk
      - Additional icons to indicate a premiere ("new" show), audio and
        video quality and star-rating
  - Advanced "Find More Popup":
      - Search in titles, subtitles or descriptions
      - Search all channels or only the current one
      - Search for all or any words of the title
      - Search for all capitalized words or any capitalized words
      - Search on Amazon (.com, .co.uk, .de, .co.jp, .fr, .ca) for the
        current keywords
      - Search on TheTVDB or TheMovieDB for the current keywords
      - Common words (so called "stopwords") can be optionally excluded
  - Adjustable recording-quality setting for "Quick Record"
  - Possibility to update scheduled and in-progress recordings directly
  - Ability to use icons to indicate scheduled recordings in guide
  - Highly customizable TV Recordings plugin similar to the core
    recordings plugin
  - Built-in TheTVDB integration with automatic episode lookup, no
    external application needed
  - Genre-based colorization of tv programmes in the listings
  - Recordings Panel to display upcoming recordings inside the 'now
    playing' area
  - Categories popup to list all upcoming shows of a genre

<div class="vspace">

</div>

### More Screenshots:

<div>

![](Plugin.TVListings?action=download&upname=TVListings_2.jpg)
![](Plugin.TVListings?action=download&upname=TVListings_3.jpg)
![](Plugin.TVListings?action=download&upname=TVListings_4.jpg)
![](Plugin.TVListings?action=download&upname=TVListings_5.jpg)
![](Plugin.TVListings?action=download&upname=TVListings_6.jpg)
![](Plugin.TVListings?action=download&upname=TVListings_7.jpg)

</div>

<div class="vspace">

</div>

## Downloading and Installing

The plugin is available here:
[TVListings.zip](Plugin.TVListings?action=downloadman&upname=TVListings.zip)

The .zip package contains all files necessary to run the plugin in the
necessary subfolders, simply put them into your [NPVR data
directory](QuickStart.PartsOfN-PVR?action=edit). Skin files are included
for the default skin. If you're using another Skin, please make sure to
download the skin files for your skin in the correct version.

Note: When upgrading from a previous version, you do not need to
overwrite your existing `TV Listings.db3` file and keep your settings
and data.

After installing, both the TV Listings and TV Recordings can be enabled
in the "Plugins"/"Visible Menu Plugins" section of NPVR's config screen.
The settings can be adjusted in the "TV Listings" plugin section (see
below).

<div class="vspace">

</div>

## Additional programme information and categories/genres

To display additional audio and video information for shows, the plugin
looks into the skin subdirectory for small icons that are displayed by
the details popup. There are already some icons included, but you can
add more depending on the xmltv-source you're using. E.g. if your xmltv
source indicates that the video aspect is "16:9", the plugin looks for
an image file named `169` (note that illegal filename characters are
removed) with an image extension (`.jpg|.jpeg|.png|.gif|.bmp`). Or if
the programme is broadcasted in "Dolby Digital", the plugin looks for an
image file named `Dolby Digital` and so on. The same is done with some
additional information that is retrieved when displaying an amazon
search result.

To colorize the programmes in the listings, the plugin uses the color
definitions from npvr (configurable via the settings form, section
"Misc2"). Colorization can be enabled or disabled in the skin file, see
Skin Configuration below for details.

If you're from Germany and are using 'TV Movie Clickfinder', I can
provide an utitlity that converts the data from Clickfinder (including
the additional information) to xmltv. Please contact me over at the
forums for details.

<div class="vspace">

</div>

## TheTVDB integration

The plugin is able to automatically enhance the tv shows with
information from TheTVDB.com, once a tv show's title has been linked to
a TheTVDB series. In order to do so, the following simple steps are
needed: In the listings, open the details for a programme of a series
you wish to link. Select "Find More", and choose "TheTVDB" from the
dropdown button. If a series with the programme's title could be found,
the episodes are shown in the results list. Now, select one of the
episodes and click "Create Link" to establish a link between the show's
title and the series information on TheTVDB. After that, all episodes in
the listings will automatically contain the additional information
(description, star-rating, images, ...) found on TheTVDB.

Note: TheTVDB.com is an open database that can be modified by anybody.
Everyone is encouraged to contribute information and artwork if
possible. More details can be found at <http://thetvdb.com/> .

<div class="vspace">

</div>

## Images for Programmes

The utility [XmltvExtras](Utility.XmltvExtras) adds additional
information for programme images automatically if your xmltv-source
includes them. Alternatively or in combination with the images generated
by XmltvExtras, the plugin looks in the "Media\\Shows" directory for
programme-images. See Configuration below for details. Images from
TheTVDB are used automatically for linked shows.

<div class="vspace">

</div>

## Requirements

NPVR 3.3 and above. For displaying additional images from xmltv for
programmes, the utility [XmltvExtras](Utility.XmltvExtras) is needed.

<div class="vspace">

</div>

## Configuration

The plugins' configuration is done via the settings dialog NPVR, both
for TV Listings and TV Recordings plugin:

<div class="vspace">

</div>

#### TV Listings:

  - **Fill gaps with "no show details" programmes:**  
    Whether timespans without epg data should be filled with
    placeholders or not.
  - **Image directory:**  
    Path to a directory where the plugin loads images matching a show's
    title from.
  - **Guides:**  
    Add, edit or remove guides here. You need to provide a name for a
    guide, and check the channels this guide should include. You can
    reorder the channels by using the "Channel position" up/down
    control. At least one guide must be defined, and each guide must
    contain at least one enabled channel.

<div class="vspace">

</div>

#### TV Recordings:

  - **Default View:**  
    Specify which view should be opened when the plugin is activated.
  - **View enabled:**  
    Each view can be enabled or disabled with the checkbox next to the
    view's name. The configured default view is always enabled.
  - **Default Sort Order:**  
    For each view, you can configure the default sort order of the shown
    recordings.
  - **Ready - Group Mode:**  
    In the ready view, you can choose between 4 modes how the recordings
    are organized:
      - Always group recordings: All recordings are listed in separate
        subfolder-groups based on their title
      - Never group recordings: All recordings displayed in one single
        list
      - Group only multiple recordings: Multiple recordings with the
        same title are put into subfolder-groups, single recordings are
        shown directly in the ready-list
      - Group only season recordings: Recurring recordings are listed in
        subfolder-groups, while normal recordings appear ungrouped
  - **What's New - Day Count:**  
    Up to how many days in the past recordings are treated as 'new'
  - **What's New - Include failed recordings:**  
    Whether failed recordings should appear in the list or not
  - **What's New - Include in-progress recordings:**  
    Whether in-progress recordings should appear in the list or not
  - **Last Watched - Day Count:**  
    Up to how many days in the past partly watched recordings appear in
    the list
  - **Pending - Include conflicting recordings:**  
    Whether conflicting recordings should appear in the list or not
  - **Videos - Group Mode:**  
    In the videos view, you can choose between 2 modes how the
    recordings are organized:
      - No grouping, skip recording files: All video files that are not
        stored as recordings are listed in a single list
      - No grouping, include recording files: All video files are listed
        in a single list
  - **Videos - Directories:**  
    Specify which directories are scanned for video files
  - **Videos - Filename extensions:**  
    Specify which filename extensions are used

<div class="vspace">

</div>

#### Find More:

  - **Exclude stop words from 'Find More' search:**  
    Whether you want to exclude too common words from the search or not.
    You can edit the list of stop words by clicking the 'Edit...'
    button. Lists of stop-words in your language are available in the
    internet, e.g. on www.ranks.nl/tools/stopwords.html
  - **Exclude single character words:**  
    Whether you want to exclude single-character words from the search
    or not.
  - **'Find More' using cached data:**  
    Whether to search in the already loaded tv listings data when
    performing a 'Find More' search or to always search in the database.
  - **Automatically append 'Further Showings' information to show
    details:**  
    When enabled, the details popup appends the dates of the next shows
    with the same title on the same channel to indicate possible
    repeats.
  - **Include recordings in 'Find More' search:**  
    Whether to search through the existing recordings when performing a
    'Find More' search or not

<div class="vspace">

</div>

#### External Search:

  - **Amazon Locale:**  
    The localisation information used for the Amazon-Lookup
  - **TheMovieDb Language tag:**  
    The preferred language tag (e.g. 'en-US', 'en-CA', 'es-MX', 'fr-PF')
    used for TheMovieDb searches
  - **TheTVDB Language:**  
    The primary language used for the TheTVDB-Lookup
  - **TheTVDB Data directory:**  
    The path to the local TVDB cache directory
  - **TheTVDB Cache update interval:**  
    The number of days between updates of the cached information from
    TheTVDB
  - **Always prefer data from TheTVDB if available:**  
    When enabled, the default description is replaced with the
    description from TheTVDB if it exists

<div class="vspace">

</div>

#### Genres:

  - **Genres selectable in 'Categories' popup:**  
    Here you can select all genres that should be selectable by the
    'Categories' popup.

<div class="vspace">

</div>

#### Panel:

  - **Recordings Panel:**  
    When enabled, the plugin displays upcoming recordings inside the
    'Now Playing' area.
  - **Display duration:**  
    The time in seconds after which the panel shows the next recording.
  - **Recording Soon time:**  
    Configures the timeframe of the start time recordings to be shown in
    the panel.
  - **Restrict to main menu:**  
    Whether the panel is only acive inside the main menu or not.

<div class="vspace">

</div>

#### Misc:

  - **Default recording quality:**  
    Here you can select a recording profile that will be used when doing
    quick recordings.
  - **Font smoothing mode:**  
    Here you can change the way how the text is displayed by the plugin.
  - **Use 'friendly' date formats:**  
    Whether to use default date formats or some more intuitive ones like
    'Tomorrow' or 'Last Sunday'.
  - **Wrap around in lists:**  
    When enabled, pressing the 'Down' key wraps to the first item in
    recording lists when being at the bottom and the other way around
  - **Use default schedule popup:**  
    Whether to use the default (NPVR built in) schedule popup or the tv
    listings schedule popup.
  - **Confirmations - Confirm 'Delete' of completed recordings:**  
    When enabled, a confirmation dialog is shown when deleting a
    recording
  - **Confirmations - Confirm 'Cancel' of pending / in progress
    recordings:**  
    When enabled, a confirmation dialog is shown when deleting a pending
    or in-progress recording
  - **Confirmations - Confirm 'Remove' of failed recordings:**  
    When enabled, a confirmation dialog is shown when deleting a failed
    recording
  - **Confirmations - Default button:**  
    Whether to default to the 'OK' or 'Cancel' button when a
    confirmation dialog is shown

<div class="vspace">

</div>

## Skin Configuration

To change the appearance of the TV Listings plugin, a few parameters can
be changed in the TV Listings skin.xml file. In the upper section, the
following named values can be adjusted:

<div class="vspace">

</div>

  - **`<NamedValue name="ListingsLineAlignment" value="Near"/>` :**  
    Adjusts how the show titles in the grid are aligned vertically.
    Possible values are `Center`, `Near` and `Far`.
  - **`<NamedValue name="ListingsRows" value="7"/>` :**  
    Adjusts the number of displayed channel rows in the grid
  - **`<NamedValue name="ListingsMinutes" value="120"/>` :**  
    Adjusts the timepsan in minutes that is shown on one page
  - **`<NamedValue name="ScrollMinutes" value="60"/>` :**  
    Adjusts the timepsan in minutes the listings scroll to the left or
    right per keypress
  - **`<NamedValue name="ShowNavigation" value="false"/>` :**  
    Whether to show navigation arrows for mouse control or not. Possible
    values are `true` and `false`.
  - **`<NamedValue name="ShowRecordingStatusColor" value="false"/>`
    :**  
    Whether to colorize scheduled recordings based on their state or
    not. Possible values are `true` and `false`.
  - **`<NamedValue name="ShowGenreColor" value="false"/>` :**  
    Whether to colorize programmes based on their genre or not. Possible
    values are `true` and `false`.
  - **`<NamedValue name="ShowRecordingStatusIcon" value="true"/>` :**  
    Whether to show a status icon for scheduled recordings or not.
    Possible values are `true` and `false`.
  - **`<NamedValue name="ShowFirstRunStatusIcon" value="true"/>` :**  
    Whether to show a status icon for 'first run' programmes or not.
    Possible values are `true` and `false`.
  - **`<NamedValue name="ColorizationMode" value="2"/>` :**  
    Controls which mode is used internally when colorizing programmes in
    the gird. Possible values are `1` and `2`.
  - **`<NamedValue name="ColorizationFlags" value="SkipGrays"/>` :**  
    Controls which areas of the programme images in the grid are
    colorized. Possible values are `Default` and `SkipGrays`.
  - **`<NamedValue name="ColorizationStrength" value="75"/>` :**  
    Adjusts the strength of the applied colorization in percent (0 -
    100).
  - **`<NamedValue name="ChannelHeaderType" value="1"/>` :**  
    Defines the type of the used channel header. Possible values are
    `1`, `2` and `3`.

<div class="vspace">

</div>

## Support

This plugin is discussed here:
<http://forums.gbpvr.com/forumdisplay.php?f=45>

<div class="vspace">

</div>

## Author(s)

[alibert](Profiles.Alibert?action=edit)

<div class="vspace">

</div>

## History

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<thead>
<tr class="header">
<th style="text-align: center;">Date</th>
<th style="text-align: center;">Version</th>
<th style="text-align: left;">Comments</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: center;">2014-12-24</td>
<td style="text-align: center;">v3.7.1</td>
<td style="text-align: left;">- added workaround for a potential null reference in the default schedule popup<br />
- added support for "@expanded" / "!@expanded" parameters for dropdown skin elements<br />
- considering "cast_member" and "crew" fields when building the description string for epg events<br />
- fixed an issue where the clicked location was not translated to the correct channel row when there are only few channels in a guide<br />
- added support for choosing 'major.minor' channel numbers for custom guides<br />
- using a channel's formatted number now for the '@number' skin attribute</td>
</tr>
<tr class="even">
<td style="text-align: center;">2013-10-23</td>
<td style="text-align: center;">v3.7.0</td>
<td style="text-align: left;">- added logic to activate listings screen during video playback on F1 key if plugin is configured as default guide<br />
- added changes to TheMovieDB integration to reflect upcoming API changes<br />
- upgraded to .NET 4.0 for NPVR 3.0</td>
</tr>
<tr class="odd">
<td style="text-align: center;">2013-03-09</td>
<td style="text-align: center;">v3.6.2</td>
<td style="text-align: left;">- changed TVDB data preference setting to also use images from TVDB in favor of others<br />
- added option to sort 'ready' recordings and groups by last watched date<br />
- fixed an issue where the overlay guide caused a crash when being opened a second time</td>
</tr>
<tr class="even">
<td style="text-align: center;">2012-08-05</td>
<td style="text-align: center;">v3.6.1</td>
<td style="text-align: left;">- added "please wait" message when starting live tv<br />
- added option to initiate 'Archive' procedure on complete recordings<br />
- added option to delete all recordings from a recording group at once (Ctrl+K on the group in TV Recordings)<br />
- adjusted TVDB mapping logic to include a generic series information as fallback in specific situations<br />
- added logic to use the plugin during video playback (available with F9 key)<br />
- added config option for the image directory<br />
- added support for the extra recording directories and 'archive' functionality<br />
- added support to tag/flag recordings with the red, green, yellow and blue keys<br />
- fixed an issue where the 'next' recording in the panel was not really the next one</td>
</tr>
<tr class="odd">
<td style="text-align: center;">2012-03-19</td>
<td style="text-align: center;">v3.6.0</td>
<td style="text-align: left;">- added TheMovieDB lookup<br />
- fixed daymask for scheduling manual recurring recordings<br />
- improved startup behaviour of recording panel<br />
- added 'failure reason' for failed scheduled recordings to description string<br />
- fixed an issue regarding start- and endtime calcualtion for manual recordings<br />
- added option to update an existing image in \Media\Shows from the details popup<br />
- using the stock npvr data for genre, audio-/video-descriptions and 'first run' information<br />
- added status indicator image to indicate first-runs inside listings grid (enable/disable in skin file)<br />
- added checkbox-selection of genres for categories popup<br />
- added preview image for selected show details area on tv listings main screen<br />
- taking 'WatchedKickInSeconds' from config.xml in account for playback positions<br />
- fixed an issue where the recording schedule did not get updated automatically<br />
- fetching the complete epg event prior scheduling now<br />
- added logic to invalidate cached programmes after updating an image<br />
- applied timezone corrections to calculation for recording now/next/soon times in panel</td>
</tr>
<tr class="even">
<td style="text-align: center;">2011-11-20</td>
<td style="text-align: center;">v3.5.1</td>
<td style="text-align: left;">- added additional check to recognize external EPG updates<br />
- fixed fallback mechanism for multiple possible images<br />
- fixed opening the default manual recording popup<br />
- changed keymapping to toggle the current guide from Ctrl+Y to Alt+Y (yellow button)<br />
- updated amazon lookup to reflect API changes of the webservice<br />
- added support for the numpad keys to jump to a specific channel in the listings</td>
</tr>
<tr class="odd">
<td style="text-align: center;">2011-06-15</td>
<td style="text-align: center;">v3.5.0</td>
<td style="text-align: left;">- added new images and different font for selected programme<br />
- added option to use the default schedule popups (to use advanced rules etc.)<br />
- added option to change the sort order of the guides<br />
- added 'Categories' popup that lists all upcoming shows of a genre<br />
- added logic to move the guide to the current time after playback has stopped<br />
- added support for the inset rectangle<br />
- the panel no longer tries to clear the now playing area when the application exits<br />
- added option to disable the panel on the mvp<br />
- on the mvp, the panel no longer tries to call ForceRender() after updateing the panel<br />
- added logic that wraps the first line of the description when a star-rating image overlaps</td>
</tr>
<tr class="even">
<td style="text-align: center;">2011-02-13</td>
<td style="text-align: center;">v3.4.1</td>
<td style="text-align: left;">- fixed a problem with the next recording panel on the nmt</td>
</tr>
<tr class="odd">
<td style="text-align: center;">2011-02-11</td>
<td style="text-align: center;">v3.4.0</td>
<td style="text-align: left;">- fixed last recording date of recording groups being displayed in utc time<br />
- added channel names in conflict popup<br />
- added logic to save an image from the details popup (amazon item or thetvdb episode) to the .\media\shows directory<br />
- added option to exclude/include single character words in find more searches<br />
- removed obsolete 'past days' config setting<br />
- including '-' character in find more searches now<br />
- added support for categories / genres, including display of the genre in the description, genre-based colorization of the programmes in the grid, genre-based 'find more' searches<br />
- fixed an issue where find more results show wrong data of imported recordings<br />
- added logic to detect renamed recording files<br />
- added recordings panel to display upcoming recordings inside the 'now playing' area</td>
</tr>
<tr class="even">
<td style="text-align: center;">2011-01-16</td>
<td style="text-align: center;">v3.3.0</td>
<td style="text-align: left;">- added workaround for the buttonstrip always requesting render updates<br />
- increased width for the timespan in the selected show details ui element<br />
- added option to prefer descriptions from TheTVDB if available<br />
- added quick jump navigation using the first letter of the title in recording lists<br />
- added option to include existing recordings in 'Find More' search<br />
- added alternative keymappings for paging up/down in recording lists<br />
- implemented quick jumps in lists using the number keys to relative positions (0%, 10%, ..., 90%)</td>
</tr>
<tr class="odd">
<td style="text-align: center;">2010-12-28</td>
<td style="text-align: center;">v3.2.2</td>
<td style="text-align: left;">- fixed an issue where the plugin tries to access a non-existant directory</td>
</tr>
<tr class="even">
<td style="text-align: center;">2010-12-28</td>
<td style="text-align: center;">v3.2.1</td>
<td style="text-align: left;">- fixed an issue where the plugin tries to access a non-existant language service</td>
</tr>
<tr class="odd">
<td style="text-align: center;">2010-12-28</td>
<td style="text-align: center;">v3.2.0</td>
<td style="text-align: left;">- fixed a bug where the what's new list was based on universal time<br />
- fixed a potential threading problem in recordings lists<br />
- added combined skin parameters for recording list items representing 'selected' and 'preview image' state<br />
- included new default skin<br />
- added option to define the channel header type</td>
</tr>
<tr class="even">
<td style="text-align: center;">2010-12-06</td>
<td style="text-align: center;">v3.1.2</td>
<td style="text-align: left;">- fixed an issue where the PCH client identifier was not interpreted correctly</td>
</tr>
<tr class="odd">
<td style="text-align: center;">2010-12-04</td>
<td style="text-align: center;">v3.1.1</td>
<td style="text-align: left;">- fixed a bug where images were not loaded from the "Media\Shows" subdirectory<br />
- increased log output when collecting images<br />
- added "@abbrPeriod" parameters for video file items<br />
- when available, "resume" is now prefered against "play" action</td>
</tr>
<tr class="even">
<td style="text-align: center;">2010-11-30</td>
<td style="text-align: center;">v3.1.0</td>
<td style="text-align: left;">- improved performance when rendering tv recordings lists<br />
- added more details for amazon lookups<br />
- fixed recording status colorization for recording states other than pending<br />
- added fallback for tvdb episode lookups where the epsidoe name not matches or is empty<br />
- added confirmation message when cancelling recurring recordings<br />
- added "@abbrPeriod" skin parameter with abbrevations of the day and month names<br />
- added possibility to cancel recurring recordings from the recurring list<br />
- changed TV Listings keymappings: Ctrl+R now moves one page back in listings (previously Ctrl+D), Ctrl+S reloads the listings (previously Ctrl+R)<br />
- changed TV Recordings keymappings: Ctrl+S now sorts the reocrdings in reverse order (previously Ctrl+R)<br />
- improved background image scanning for TV Recordings lists and details popup images</td>
</tr>
<tr class="odd">
<td style="text-align: center;">2010-11-13</td>
<td style="text-align: center;">v3.0.2</td>
<td style="text-align: left;">- fixed an issue where the daymask of weekly reucrring recordings was calcualted in utc time<br />
- included xml serializers to avoid assembly generation latency<br />
- fixed a bug where the buttons in the schedule popup didn't respond to mouseclicks</td>
</tr>
<tr class="even">
<td style="text-align: center;">2010-11-12</td>
<td style="text-align: center;">v3.0.1</td>
<td style="text-align: left;">- fixed a bug with a static path to the TVDB cache directory<br />
- increased general log output<br />
- fixed an issue where the recurring recordings list showed utc timeslots<br />
- added logic for better recognition of npvr startup</td>
</tr>
<tr class="odd">
<td style="text-align: center;">2010-11-09</td>
<td style="text-align: center;">v3.0.0</td>
<td style="text-align: left;">- initial version for NPVR</td>
</tr>
</tbody>
</table>

Categories:[Plugin](Category.Plugin)

Compatibility: [NPVR\_v3\_3](Category.NPVRV33)

<div class="vspace">

</div>

</div>

</div>

<span style="font-size:69%">*Page last modified on December 24, 2014, at
02:29 PM*</span>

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

[Wiki Login](Plugin.TVListings?action=login)

[Page History](Plugin.TVListings?action=diff)  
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
