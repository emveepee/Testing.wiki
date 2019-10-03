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

# Recordings Advanced Rules

<div id="alt-donate-float">

Please support ![NextPVR](pub/skins/npvr/images/logo_small_dark.png
"NextPVR") [![Please support
NextPVR](pub/skins/npvr/images/donate_small.png
"Please support NextPVR")](http://www.nextpvr.com/donate/ "Please support NextPVR")

</div>

</div>

<div id="content" class="wiki-page" role="main">

<div id="wikitext">

Advanced rules are [SQL statements](http://en.wikipedia.org/wiki/SQL)
that that can be fairly complex but are also very powerful. Via the
[Manual Record popup](Manual.Recordings#manualrecord) they allow you to
configure NextPVR to record all shows that match set condition(s).
Define a daily recording and channel and set the advanced rules like one
of the examples below.

<div class="vspace">

</div>

## Examples

  - Record all shows with 'news' in the title.

<div class="vspace">

</div>

<div id="sourceblock1" class="sourceblock">

<div class="sourceblocktext">

<div class="sql">

title <span class="kw1">LIKE</span> <span class="st0">'%news%'</span>

</div>

</div>

<div class="sourceblocklink">

</div>

</div>

<div class="vspace">

</div>

  - Record all shows with 'news' in the title which fall within a set
    time period (hh:mm:ss represents a time).

<div class="vspace">

</div>

<div id="sourceblock2" class="sourceblock">

<div class="sourceblocktext">

<div class="sql">

title <span class="kw1">LIKE</span> <span class="st0">'%news%'</span>
<span class="kw1">AND</span>
time<span class="br0">(</span>start\_time<span class="sy0">,</span><span class="st0">'localtime'</span><span class="br0">)</span>
<span class="sy0">\></span>
time<span class="br0">(</span><span class="st0">'hh:mm:ss'</span><span class="br0">)</span>
<span class="kw1">AND</span>
time<span class="br0">(</span>start\_time<span class="sy0">,</span><span class="st0">'localtime'</span><span class="br0">)</span>
<span class="sy0">\<</span>
time<span class="br0">(</span><span class="st0">'hh:mm:ss'</span><span class="br0">)</span>

</div>

</div>

<div class="sourceblocklink">

</div>

</div>

<div class="vspace">

</div>

</div>

<span style="font-size:69%">*Page last modified on January 12, 2011, at
02:09 PM*</span>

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

[Wiki Login](Configuration.RecordingsAdvancedRules?action=login)

[Page History](Configuration.RecordingsAdvancedRules?action=diff)  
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
