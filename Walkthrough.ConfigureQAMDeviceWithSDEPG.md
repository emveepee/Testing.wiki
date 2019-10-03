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

# Setting up a clear QAM device

<div id="alt-donate-float">

Please support ![NextPVR](pub/skins/npvr/images/logo_small_dark.png
"NextPVR") [![Please support
NextPVR](pub/skins/npvr/images/donate_small.png
"Please support NextPVR")](http://www.nextpvr.com/donate/ "Please support NextPVR")

</div>

</div>

<div id="content" class="wiki-page" role="main">

<div id="wikitext">

<span style="font-size:120%">This walkthrough covers clear QAM device
configuration, scanning for channels, understanding the results of the
scan, and setting up the EPG. It uses a Happauge HVR-1600 tuner card, a
US cable service, and SchedulesDirect EPG as a specific example but will
be useful for most clear QAM devices and TV services.</span>

<div class="vspace">

</div>

<div class="toc">

<span id="toc"></span>**On this page...**
([hide](javascript:toggle\('tocid'\);))

  - [1. Configure Your Device](#toc1)
  - [2. Scan for channels](#toc2)
  - [3. Identify your channels.](#toc3)
  - [4. Setup the EPG](#toc4)

</div>

<div class="vspace">

</div>

## <span id="toc1"></span> 1. Configure Your Device

On the [Devices tab](Configuration.Devices) of the settings dialog
select your QAM device and click the *Device Setup* button.

<div class="vspace">

</div>

<div>

![](Walkthrough.ConfigureQAMDeviceWithSDEPG?action=download&upname=SelectQAMDevice.png)

</div>

This will show the Digital Recorder Settings dialog. Scan with the
Default Cable Frequencies initially.

<div class="vspace">

</div>

<div>

![](Walkthrough.ConfigureQAMDeviceWithSDEPG?action=download&upname=QAMDeviceSetup.png)

</div>

<div class="vspace">

</div>

## <span id="toc2"></span> 2. Scan for channels

Click *Scan* to show the [Digital Channels Setup
Dialog](Configuration.DigitalChannelsSetupDialog) and start the channel
scanning process. When the scan is complete, most if not all clear QAM
channels will be selected. In the example given, 327 channels were
found, of which 23 were unencrypted clear QAM channels. You may manually
select/unselect from this list. Check your local cable listings at
Silicon Dust <http://www.silicondust.com/support/channels/> You may be
able to identify your unknown channels. Click *OK* when finished.

<div class="vspace">

</div>

<div>

![](Walkthrough.ConfigureQAMDeviceWithSDEPG?action=download&upname=QAMscanSiDust3.png)

</div>

In this example (below), the selection has been limited to the 11 HD
channels. Note that these channels were shown as "MPEG2 SD" in the scan
results. At this stage, some channels remain unknown. When you are
satisfied with your channel selection, click *OK*. Select the channel
list from the [channels tab](Configuration.Channels).

<div class="vspace">

</div>

<div>

![](Walkthrough.ConfigureQAMDeviceWithSDEPG?action=download&upname=SelectedQAMChannels.png)

</div>

<div class="vspace">

</div>

## <span id="toc3"></span> 3. Identify your channels.

Select a channel and click *Details* to edit the name/number as desired.
If unknown channels remain, you may view those channels in
[LiveTV](Manual.LiveTV) to identify them, then right-click the screen,
select *Settings/Channels* and edit the channel name & number.

<div class="vspace">

</div>

<div>

![](Walkthrough.ConfigureQAMDeviceWithSDEPG?action=download&upname=MapChannelstoList2.png)

</div>

<div class="vspace">

</div>

## <span id="toc4"></span> 4. Setup the EPG

Map a Schedules Direct [EPG](Configuration.EPG) to the channels.
Schedules Direct currently provides listings through a JSON service. You
need to have setup an account at [Schedules
Direct](Configuration.EPGSchedulesDirect). Select a channel to map and
click *Details*. Select Schedules Direct as the Source, enter your
Username and Password and click *Download*. After a bit your lineup(s)
will appear. Select your Lineup, then, from the Mapping pulldown, select
the appropriate listing. Edit the General setting if you wish to change
the channel number or name.

<div class="vspace">

</div>

<div>

![](Walkthrough.ConfigureQAMDeviceWithSDEPG?action=download&upname=ChannelDetail.png)

</div>

Click *OK* when finished. You will return to the list of all channels;
click *Bulk Map* to finish mapping. You may edit the *Details* for any
channels that fail to map automatically. When you have mapped all
channels to the Schedules Direct listing and renamed/renumbered channels
as needed, you are finished.

<div class="vspace">

</div>

<div>

![](Walkthrough.ConfigureQAMDeviceWithSDEPG?action=download&upname=FinalListing.png)

</div>

Click *Update EPG* to load your listings. In the future, the EPG will be
updated every day as per the *EPG Update Hour* setting on the [General
tab](Configuration.General). Once the EPG is updated you can click *OK*
on Settings dialog to save your configuration. You should now see a list
of channels in the [TV Guide](Manual.TVGuide).

</div>

<span style="font-size:69%">*Page last modified on August 21, 2015, at
08:33 PM*</span>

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

<div class="fpltemplate">

</div>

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

[Wiki Login](Walkthrough.ConfigureQAMDeviceWithSDEPG?action=login)

[Page History](Walkthrough.ConfigureQAMDeviceWithSDEPG?action=diff)  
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
