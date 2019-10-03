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

# Digital Device Setup Dialog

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

[![](Configuration.DigitalDeviceSetupDialog?action=download&upname=ConfigurationDigitalRecorderSettingsDialog.png)](Configuration.DigitalDeviceSetupDialog?action=imagelink&i=ConfigurationDigitalRecorderSettingsDialog.png)[![](Configuration.DigitalDeviceSetupDialog?action=download&upname=ConfigurationDigitalRecorderSettingsDialog2.gif)](Configuration.DigitalDeviceSetupDialog?action=imagelink&i=ConfigurationDigitalRecorderSettingsDialog2.gif)

</div>

This dialog allows you to configure a digital tuner card for use in
NextPVR.

<div class="vspace">

</div>

<div class="toc">

<span id="toc"></span>**On this page...**
([hide](javascript:toggle\('tocid'\);))

  - [Device Identification](#toc1)
      - [Device](#toc2)
      - [Number](#toc3)
      - [Type](#toc4)
      - [Enabled](#toc5)
  - [Common Interface](#toc6)
      - [CI/CAM](#toc7)
      - [Instances](#toc8)
  - [Type Specific Settings](#toc9)
  - [Device Channels](#toc10)
      - [Scan](#toc11)
      - [Delete](#toc12)
      - [Edit a Channel](#toc13)

</div>

<div class="vspace">

</div>

## <span id="toc1"></span> Device Identification

This section allows you to identify the type

<div class="vspace">

</div>

### <span id="toc2"></span> Device

The name of the device as identified by Windows.

<div class="vspace">

</div>

### <span id="toc3"></span> Number

In systems with more than one device of the same type, this number is
used to identify the individual card.

<div class="vspace">

</div>

### <span id="toc4"></span> Type

Identifies the type of device.

<div class="vspace">

</div>

### <span id="toc5"></span> Enabled

Set whether this device is enabled and available for use within NextPVR.

<div class="vspace">

</div>

## <span id="toc6"></span> Common Interface

In order to watch encrypted channels with your DVB-S/T/C digital device,
there is a need to configure NextPVR to either use a Common Interface
H/W module or Multidec. This section allows you to choose which method
to use and to set up the configuration.

<div class="vspace">

</div>

### <span id="toc7"></span> CI/CAM

Choose either Common Interface H/W or Multidec depending on H/W and
chosen method.

<div class="vspace">

</div>

#### Common Interface H/W

The following CI H/W devices are supported by NextPVR:

<div class="vspace">

</div>

  - [Hauppauge WinTV-CI device
    WinTV-CI](http://hauppauge.co.uk/site/products/data_ci.html)
  - FireDTV devices with built-in CI module
  - TechnoTrend devices with built-in CI module
  - Twinhan devices with built-in CI module

Besides installing the CI H/W device according to the specific vendors
instructions no additional configuration is needed in NextPVR.

**Note:** there is a limitation using the Hauppauge WinTV-CI device for
DVB-S2 (and proably also DVB-T2) HD channels as the device is based on
USB2 there seems to be a problem with the data transfer rate. [See this
support thread for more
information](http://forums.gbpvr.com/showthread.php?47790-Bad-HD-recordings-distorted-picture)

<div class="vspace">

</div>

#### Multidec

The set-up and configuration of Multidec is slightly more complex than
using a CI module and requires an installation of a separate card
reader, setting up a card server and configuration of card clients in
NextPVR. However, the Multidec option allows you to multirecord on the
same device. See Instances below for more information on multirecord.

[Multidec Configuration and
setup](Configuration.DigitalDeviceSetupDialogMultidec)

<div class="vspace">

</div>

### <span id="toc8"></span> Instances

If Multidec is used, here is where the number of Instances are
configured. Setting up more than one instance allows NextPVR to
multirecord two or more shows simultaneously. However, NextPVR can only
multirecord channels on the same frequency.

**Note:** there is a need to configure a card client for each instance
created in NextPVR.

There is no limit on the number of instances for Multidec, but in
reality you probably wouldn't want more than 2 or 3 instances.

<div class="vspace">

</div>

## <span id="toc9"></span> Type Specific Settings

This area will show the configuration options available for the selected
device type. In this example, the settings for a Hauppauge DVB-T device
is shown.

<div class="vspace">

</div>

## <span id="toc10"></span> Device Channels

The scan results are listed here. Existing channels are shown 'greyed
out' for reference.

<div class="vspace">

</div>

### <span id="toc11"></span> Scan

Shows the [Digital Channels Setup
dialog](Configuration.DigitalChannelsSetupDialog) and starts scanning
for channels using the configured settings. Once the scan is complete,
untick any channels you don't want and click OK.

<div class="vspace">

</div>

<div>

[![](Configuration.DigitalDeviceSetupDialog?action=download&upname=DigitalChannelSetup.png)](Configuration.DigitalDeviceSetupDialog?action=imagelink&i=DigitalChannelSetup.png)

</div>

<div class="vspace">

</div>

### <span id="toc12"></span> Delete

Deletes the selected channel.

<div class="vspace">

</div>

### <span id="toc13"></span> Edit a Channel

You can double click on a channel to edit tuning information such as
frequency, SID, service type and so on. This can be useful for advanced
users wanting to make tweaks when broadcasters move stuff around.

</div>

<span style="font-size:69%">*Page last modified on September 25, 2012,
at 12:48 PM*</span>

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

[Wiki Login](Configuration.DigitalDeviceSetupDialog?action=login)

[Page History](Configuration.DigitalDeviceSetupDialog?action=diff)  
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
