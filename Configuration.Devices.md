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

# Devices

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

[![](Configuration.Devices?action=download&upname=ConfigurationDevices1.png)](Configuration.Devices?action=imagelink&i=ConfigurationDevices1.png)

</div>

This tab allows you to manage devices used to watch and record TV and
Radio.

<div class="vspace">

</div>

<div class="toc">

<span id="toc"></span>**On this page...**
([hide](javascript:toggle\('tocid'\);))

  - [Device List](#toc1)
  - [Device Setup](#toc2)
  - [Export Channels](#toc3)
  - [Import Channels](#toc4)
  - [Device Priority](#toc5)
      - [Up/Down](#toc6)
      - [Use Reverse Priority For Live TV](#toc7)
      - [Device Setup Walkthroughs](#toc8)
  - [Device Priority](#toc9)
  - [Client Server](#toc10)
      - [Act as Client PC](#toc11)
      - [Server name](#toc12)
      - [Database share](#toc13)

</div>

<div class="vspace">

</div>

## <span id="toc1"></span> Device List

NexPVR will automatically scan your system for supported devices, the
results of which will appear here. Right-click on a device to configure
or delete it.

**<span style="color: red;">Note</span>**: If you have an **analog**
device you **must** install some [additional
software](Utility.HauppaugeSoftPVR) before it will be listed.

<div class="vspace">

</div>

## <span id="toc2"></span> Device Setup

Display the Device Setup dialog for the selected device. The actual
dialog displayed will be different depending on the type of device:

<div class="vspace">

</div>

  - [Digital devices](Configuration.DigitalDeviceSetupDialog).
  - [Analog devices](Configuration.AnalogueDeviceSetupDialog).
  - [IPTV device](Configuration.IPTVDeviceSetupDialog).

<div class="vspace">

</div>

## <span id="toc3"></span> Export Channels

Exports the selected device's channel configuration to XML file.

<div class="vspace">

</div>

## <span id="toc4"></span> Import Channels

Imports the selected device's channel configuration from XML file.

<div class="vspace">

</div>

## <span id="toc5"></span> Device Priority

The devices are shown in the order they will be used for
[Recordings](Manual.Recordings) and [Live TV](Manual.LiveTV) (top to
bottom).

<div class="vspace">

</div>

### <span id="toc6"></span> Up/Down

Moves the selected device up or down in the priority list.

<div class="vspace">

</div>

### <span id="toc7"></span> Use Reverse Priority For Live TV

Set whether to use the listed devices in order from bottom to top for
[Live TV](Manual.LiveTV). Top to bottom priority order will still be
used for [Recordings](Manual.Recordings).

<div class="vspace">

</div>

### <span id="toc8"></span> Device Setup Walkthroughs

As device configuration can be complex, a number of walkthroughs are
available which cover specific common scenarios.

<div class="vspace">

</div>

<div class="fpltemplate">

  - [Adding an Analog Device](Walkthrough.AddingAnAnalogDevice)
  - [Setting up a DVB-T device with over the air
    EPG](Walkthrough.ConfigureDVBDeviceWithOTAEPG)

</div>

<div class="vspace">

</div>

## <span id="toc9"></span> Device Priority

If you have more than once device you can set the order in which they
will be used for watching and recording TV. The highest priority device
is shown at the top of the list.

<div class="vspace">

</div>

## <span id="toc10"></span> Client Server

Configuration options for the [PC client](Client.PC).

<div class="vspace">

</div>

### <span id="toc11"></span> Act as Client PC

Set whether NextPVR on this PC runs as a [client](Client.PC).

<div class="vspace">

</div>

### <span id="toc12"></span> Server name

Set the network name of the PC you would like to use as the server. This
is the name set within Windows Networking - access privileges and
visibility is dependant on your network configuration.

If the server has a static IP address, this can be used instead of the
name.

<div class="vspace">

</div>

### <span id="toc13"></span> Database share

Set the path to the NextPVR [data directory](QuickStart.InstalledParts)
on the server. An example might be that your server PC, named "PVR", has
a shared folder, "NEXTPVR". You would then enter \\\\PVR\\NEXTPVR as the
path for this option. If you are running Windows 7 and have homegroup
sharing enabled then it may be already shared as
\\\\PVR\\Users\\Public\\NPVR.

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

[Wiki Login](Configuration.Devices?action=login)

[Page History](Configuration.Devices?action=diff)  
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
