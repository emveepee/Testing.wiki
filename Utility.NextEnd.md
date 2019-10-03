<div id="outer-wrap">

<div id="wrapper">

<div id="inner-wrap">

<div id="header-links">

<div class="navbar navbar-inverse navbar-fixed-top" role="navigation">

<div class="container">

<div class="navbar-header"><button type="button" class="navbar-toggle collapsed" data-toggle="collapse" data-target="#navbar" aria-expanded="false" aria-controls="navbar"><span class="sr-only">Toggle navigation</span> <span class="icon-bar"></span><span class="icon-bar"></span><span class="icon-bar"></span></button>[NextPVR](http://nextpvr.com)</div>

<div id="navbar" class="collapse navbar-collapse">

*   [Forums](http://forums.nextpvr.com/)
*   [Wiki](/)
*   [Download](http://forums.nextpvr.com/showthread.php?57587-3-6-6-available-(5th-Dec))
*   [About](http://nextpvr.com/about.html)
*   [Donate](http://nextpvr.com/donate.html)
*   [Contact](http://nextpvr.com/contact.php)

</div>

</div>

</div>

</div>

<div id="main">

<div id="container">

<div id="ad_global_below_navbar">

<center>

<table bgcolor="#EEEEEE">

<tbody>

<tr>

<td><script type="text/javascript"><!-- google_ad_client = "ca-pub-9418569294368106"; /* below_navigation_ad */ google_ad_slot = "9354890527"; google_ad_width = 728; google_ad_height = 90; //--></script></td>

</tr>

</tbody>

</table>

</center>

</div>

<div id="alt-donate">

# Next End

<div id="alt-donate-float">Please support ![NextPVR](pub/skins/npvr/images/logo_small_dark.png "NextPVR") [![Please support NextPVR](pub/skins/npvr/images/donate_small.png "Please support NextPVR")](http://www.nextpvr.com/donate/ "Please support NextPVR")</div>

</div>

<div id="content" role="main" class="wiki-page">

<div id="wikitext">

NextEnd - sports time extender and more.

NextEnd is a command line tool designed to monitor sports recordings and extend the recording time until the games is over. Additionally it can extend the time of shows that follow sports events.

## Downloading and Installing

The latest version of the NextEnd utility is v1.0.5392.36447

[Download:NextEndSetup.7z](Utility.NextEnd?action=downloadman&upname=NextEndSetup.7z) (58 downloads)

Uncompress the file and run NextEndSetup.exe; it will automatically install to the NextPVR Program Directory.

## Un-Installing

To uninstall as administrator remove the following files from the program files directory

NextEnd.exe JsonExSerializer.dll LivePvrData.dll

## Usage

To use NextEnd add the follow to your ParallelProcessing.bat file

start /b "" "%PROGRAMFILES%\NPVR\NextEnd.exe" --oid %3

This option will extend sports and the shows that follow sport.

To extend shows on Sunday nights in primetime add the following to your PostUpdateEPG.bat

start /b "" "%PROGRAMFILES%\NPVR\NextEnd.exe" --sunday

Note if you stop the recording service on Sunday this process will stop.

## Other Options

--cancel cancel recording when sports stop (stop padding)

--early cancel recording sports when sports stop early

--postgame time to add on for postgame chat (Default 10 minutes)

--preempt if sports overrun end of next show skip it

--resume ad a resume point to the actual game stop time

## Support

This plugin is supported in the [3rd Party Plugins Utilities & Skin support forum](http://forums.gbpvr.com/forumdisplay.php?51-Add-ons-3rd-party-plugins-utilities-and-skins)

Background Histroy [http://forums.gbpvr.com/showthread.php?50653-Annoyances-caused-by-sporting-events](http://forums.gbpvr.com/showthread.php?50653-Annoyances-caused-by-sporting-events)

## Author(s)

Developed by [mvallevand](http://forums.gbpvr.com/member.php?8683-mvallevand).

Thanks to [greg_in_kansas](http://forums.gbpvr.com/member.php?12606-greg-in-kansas) for his help testing

## History

v1.0.5633.10942 (3 Jun 2015) - use Slugger's new monitor - update for FIFA WWC

v1.0.5509.22035(31 Jan 2015) - update for "Super Bowl XLIX"

v1.0.5409.33325(23 Oct 2014)

*   store .stop files in Plugins\NextEnd
*   cleans up old .stop files
*   support for CFL Football

v1.0.5406.41430(20 Oct 2014)

*   better handling of one-off recordings
*   fixed four hour limit on monitoring
*   added new sports, NBA, 2014 World Series, NASCAR Racing, Formula One Racing
*   better resume handling

v1.0.5392.36447 (13 Oct 2014) Released to wiki

* * *

Category:[Utility](Category.Utility)

</div>

<span style="font-size:69%">_Page last modified on June 04, 2015, at 06:12 AM_</span>

</div>

</div>

<div id="side">

<form class="wikisearch" action="Utility.NextEnd" method="get"><input type="hidden" name="n" value="Utility.NextEnd"><input type="hidden" name="action" value="search"><input type="text" name="q" value="" class="inputbox searchbox" size="15"><input type="submit" class="inputbutton searchbutton" value="Search this wiki"></form>

[About this Wiki](Main.HomePage)

* * *

[Quick Start](QuickStart.QuickStart)

[Using NextPVR](Manual.Manual)

[Configuration](Configuration.Configuration)

[FAQ](FAQ.FAQ)

[Walkthroughs](Walkthrough.Walkthrough)

[Plugins](Plugin.Plugin)

[Skins](Skin.Skin)

[Utilities](Utility.Utility)

<div class="fpltemplate">

*   [Comskip](Utility.ComSkip)
*   [CutChunk](Utility.CutChunk)
*   [FilterCheck](Utility.FilterCheck)
*   [GuidePlus](Utility.GuidePlus)
*   [Hauppauge SoftPVR™](Utility.HauppaugeSoftPVR)
*   [ImageGrabLite](Utility.ImageGrabLite)
*   [nDroid](Utility.NDroid)
*   [nDroid (TE)](Utility.NDroidTE)
*   [NEWA Auto-Search CLI](Utility.NEWAAuto-SearchCLI)
*   [NextEnd](Utility.NextEnd)
*   [UltraXMLTV](Utility.UltraXMLTV)
*   [VidImport](Utility.VidImport)
*   [Windows Desktop Gadget](Utility.WindowsDesktopGadget)
*   [XmltvExtras](Utility.XmltvExtras)

</div>

[Media](Media.Media)

[Community](Community.Community)

[Hardware](Hardware.Hardware)

[Clients/Extenders](Client.Client)

* * *

[Glossary](Glossary.Glossary)

* * *

[Wiki Login](Utility.NextEnd?action=login)

[Page History](Utility.NextEnd?action=diff)  
[Site History](Site.AllRecentChanges)

* * *

<div>[![Donate](http://www.gbpvr.com/donate.png "Donate")](http://www.nextpvr.com/donate/)</div>

<span style="font-size:83%">_Help pay the bills, and keep the project alive!_</span>

<span style="font-size:69%">Support NextPVR by viewing this ad</span>

<script type="text/javascript"><!-- google_ad_client = 'pub-9418569294368106'; /* 160x600, created 3/27/11 */ google_ad_slot = '9500114672'; google_ad_width = 160; google_ad_height = 600; //--></script>

</div>

</div>

</div>

</div>

<div class="container">

* * *

<footer>

[Back to top](#)

© 2015 NextPVR Technologies

</footer>

</div>

</div>