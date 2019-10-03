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

# Analogue Device Setup Dialog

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

![](Configuration.AnalogueDeviceSetupDialog?action=download&upname=ConfigurationAnalogRecorderSettingsDialog.jpg)

</div>

This dialog allows you to configure an analog tuner card for use in
NextPVR.

<div class="vspace">

</div>

<div class="toc">

<span id="toc"></span>**On this page...**
([hide](javascript:toggle\('tocid'\);))

  - [Device Identification](#toc1)
      - [Device](#toc2)
      - [Number](#toc3)
      - [Enabled](#toc4)
  - [Channel Changer](#toc5)
      - [Executable](#toc6)
      - [Arguments](#toc7)
  - [Channels](#toc8)
      - [Add](#toc9)
      - [Add FM](#toc10)
      - [Delete](#toc11)
      - [Import](#toc12)
  - [Add Channel Dialog](#toc13)
      - [Number](#toc14)
      - [Name](#toc15)
      - [Input Source](#toc16)
      - [Country](#toc17)
      - [Tuning](#toc18)

</div>

<div class="vspace">

</div>

## <span id="toc1"></span> Device Identification

Shows the details of the device being edited.

<div class="vspace">

</div>

### <span id="toc2"></span> Device

Shows the name of the device being edited.

<div class="vspace">

</div>

### <span id="toc3"></span> Number

Shows the number of the device being edited. This is useful for those
you have a dual tuner card, or multiple single tuner cards of the same
type.

<div class="vspace">

</div>

### <span id="toc4"></span> Enabled

Set whether NextPVR should use this device. This option can be used to
hide a particular tuner in a multi-tuner device (for example, to disable
the unused satellite tuner part of a card with DVB-T, DVB-C and DVB-S
tuners).

<div class="vspace">

</div>

## <span id="toc5"></span> Channel Changer

Configuration section for [Channel Changers](Hardware.ChannelChangers).

<div class="vspace">

</div>

### <span id="toc6"></span> Executable

The path to the [Channel Changer's](Hardware.ChannelChangers) program
file (.exe).

<div class="vspace">

</div>

### <span id="toc7"></span> Arguments

The command line arguments required by your chosen required [Channel
Changer](Hardware.ChannelChangers) in order to transmit the correct
code.

add = here you can add fm = this one is for oldschool fm radio delete =
here you can delete the currently selected channel import = you can
import channels from an epg like xml or schedules direct format

<div class="vspace">

</div>

## <span id="toc8"></span> Channels

A list of channels configured for this device.

<div class="vspace">

</div>

### <span id="toc9"></span> Add

Adds a channel to the list.

<div class="vspace">

</div>

### <span id="toc10"></span> Add FM

Adds an FM radio channel to the list.

<div class="vspace">

</div>

### <span id="toc11"></span> Delete

Deletes the currently selected channel from the list.

<div class="vspace">

</div>

### <span id="toc12"></span> Import

Imports a list of channels from an XMLTV based EPG or Schedules Direct.

<div class="vspace">

</div>

## <span id="toc13"></span> Add Channel Dialog

This dialog allows you to configure an analogue channel for a device.

<div class="vspace">

</div>

<div>

![](Configuration.AnalogueDeviceSetupDialog?action=download&upname=ConfigurationAnalogDeviceAddChannelDialog.jpg)

</div>

<div class="vspace">

</div>

### <span id="toc14"></span> Number

The number of the channel. Note that this is not the same as the
[channel sorting order](Configuration.Channels).

<div class="vspace">

</div>

### <span id="toc15"></span> Name

Set the name of the channel. Any name is OK, but if using an [XMLTV
EPG](Configuration.EPG) it is recommended to use the same name.

<div class="vspace">

</div>

### <span id="toc16"></span> Input Source

Set the video input source type.

<div class="vspace">

</div>

#### Tuner

For the TV reception.

<div class="vspace">

</div>

#### S-Video / S-Video2

External video input through an S-Video connection.

<div class="vspace">

</div>

#### composite / composite 2

External video input through a composite connection.

<div class="vspace">

</div>

#### Fixed-channel

Set if using a fixed channel input. For example, an STB which outputs on
channel 39 and channel changes are made with a 'blaster' or another type
of [channel changer](Hardware.ChannelChangers).

<div class="vspace">

</div>

### <span id="toc17"></span> Country

Set the region where you live, NextPVR will use frequencies used in that
region.

<div class="vspace">

</div>

### <span id="toc18"></span> Tuning

Set the tuning type.

<div class="vspace">

</div>

#### Cable

For those who receive TV through analog cable.

<div class="vspace">

</div>

#### Antenna

For those who receive analog terrestrial TV through an aerial. Also for
those if you need other tuning spaces to receive some special stations,
an apartment block wide broadcast or VHF CCTV system for example.

<div class="vspace">

</div>

#### Fixed CH

For those using an external STB. Set the channel number the STB is
broadcasting on.

</div>

<span style="font-size:69%">*Page last modified on January 16, 2012, at
02:02 PM*</span>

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

[Wiki Login](Configuration.AnalogueDeviceSetupDialog?action=login)

[Page History](Configuration.AnalogueDeviceSetupDialog?action=diff)  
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
