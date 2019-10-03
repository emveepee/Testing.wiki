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

# Xmltv Extras

<div id="alt-donate-float">

Please support ![NextPVR](pub/skins/npvr/images/logo_small_dark.png
"NextPVR") [![Please support
NextPVR](pub/skins/npvr/images/donate_small.png
"Please support NextPVR")](http://www.nextpvr.com/donate/ "Please support NextPVR")

</div>

</div>

<div id="content" class="wiki-page" role="main">

<div id="wikitext">

# XmltvExtras

<div style="font-size: small;">

This utility is used to update the TV Listings database with additional
information for programmes from the xmltv-file that is also used as
EPG-source in NPVR. The plugin [TVListings](Plugin.TVListings) then uses
this extra information in the tv guide.

<div class="vspace">

</div>

## Downloading and Installing

The tool is available here:
[XmltvExtras.zip](Utility.XmltvExtras?action=downloadman&upname=XmltvExtras.zip)

Simply put the executable in the "NPVR\\Scripts" directory.

<div class="vspace">

</div>

## Configuration and Usage

Since version 3.1, no more commandline parameters are needed, so that it
is sufficient to just launch the XmltvExtras.exe file. With version 3.2,
the utility has been stripped down to only extract the "icon"
information for programmes, since all other data is available in NPVR
itself in the meantime.

The utility will then search the programmes in your xmltv-file for
additional information about show images and store them in the TV
Listings database.

The update procedure is incremental, so if you're only downloading your
xmltv-file for one day (and are not using the "Complete EPG-Reload"
function of NPVR), then the existing entries in the database will
remain. The programme will also delete such entries for programmes that
are no longer existant in the NPVR-database.

The utility is intended to be run after NPVR's built-in EPG update
procedure has finished. This can be done automatically by calling
XmltvExtras from the
[PostUpdateEPG-batch](Manual.BatchFiles?action=edit) file. A suitable
PostUpdateEPG.bat file is included in the above download.

<div class="vspace">

</div>

## Requirements

NPVR and the [TVListings](Plugin.TVListings) Plugin. Your EPG-source
must be a xmltv-EPG-source. The following xmltv elements are currently
used by the utility and the [TVListings](Plugin.TVListings) plugin:

</div>

<div class="vspace">

</div>

``` escaped
<programme>
  <icon src="..." />
</programme>
```

<div class="vspace">

</div>

<div style="font-size: small;">

<div class="vspace">

</div>

## Support

This utility is discussed here:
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
<td style="text-align: center;">2014-01-22</td>
<td style="text-align: center;">v3.3.0</td>
<td style="text-align: left;">- upgraded to .NET 4.0 for NPVR 3.0<br />
- corrected access to date-time database parameters</td>
</tr>
<tr class="even">
<td style="text-align: center;">2012-03-19</td>
<td style="text-align: center;">v3.2.0</td>
<td style="text-align: left;">- stripped down functionality to only import "icon" attributes of programmes</td>
</tr>
<tr class="odd">
<td style="text-align: center;">2011-04-03</td>
<td style="text-align: center;">v3.1.2</td>
<td style="text-align: left;">- fixed an issue where outdated category mappings where not removed during incremental update</td>
</tr>
<tr class="even">
<td style="text-align: center;">2011-02-21</td>
<td style="text-align: center;">v3.1.1</td>
<td style="text-align: left;">- added support for updated tvlistings database format</td>
</tr>
<tr class="odd">
<td style="text-align: center;">2011-02-11</td>
<td style="text-align: center;">v3.1.0</td>
<td style="text-align: left;">- added automatic detection of used xmltv files from database (no commandline parameter needed anymore)<br />
- added support for xmltv categories (genres)</td>
</tr>
<tr class="even">
<td style="text-align: center;">2010-11-11</td>
<td style="text-align: center;">v3.0.1</td>
<td style="text-align: left;">- fixed an issue where a non-existing dtd prevented further processing</td>
</tr>
<tr class="odd">
<td style="text-align: center;">2010-11-09</td>
<td style="text-align: center;">v3.0.0</td>
<td style="text-align: left;">- initial version for NPVR</td>
</tr>
</tbody>
</table>

Categories:[Utility](Category.Utility) Compatibility:
[NPVR\_v3\_0](Category.NPVRV30)

<div class="vspace">

</div>

</div>

</div>

<span style="font-size:69%">*Page last modified on February 08, 2014, at
04:23 AM*</span>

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

[Wiki Login](Utility.XmltvExtras?action=login)

[Page History](Utility.XmltvExtras?action=diff)  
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
