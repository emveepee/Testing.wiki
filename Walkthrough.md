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

# Adding an Analog Device

<div id="alt-donate-float">

Please support ![NextPVR](pub/skins/npvr/images/logo_small_dark.png
"NextPVR") [![Please support
NextPVR](pub/skins/npvr/images/donate_small.png
"Please support NextPVR")](http://www.nextpvr.com/donate/ "Please support NextPVR")

</div>

</div>

<div id="content" class="wiki-page" role="main">

<div id="wikitext">

<span style="font-size:120%">If you can't see your analog device in the
[devices list](Configuration.Devices) after installing
[SoftPVR](Utility.HauppaugeSoftPVR) then you need to add an entry for it
in the configuration file.</span>

<div class="vspace">

</div>

<div class="toc">

<span id="toc"></span>**On this page...**
([hide](javascript:toggle\('tocid'\);))

  - [1. Run FilterCheck](#toc1)
  - [2. Identify your tuner card](#toc2)
  - [3. Determine the type of tuner card](#toc3)
  - [4. Add your tuner to the analog devices configuration file](#toc4)
  - [5. Restart NextPVR](#toc5)

</div>

<div class="vspace">

</div>

## <span id="toc1"></span> 1. Run FilterCheck

Run the [FilterCheck utility](Utility.FilterCheck).

<div class="vspace">

</div>

## <span id="toc2"></span> 2. Identify your tuner card

Open the FilterCheck log file and look for your tuner device in the
*AM\_KSCATEGORY\_CAPTURE* section. Often a device entry is easily
recognisable, however sometimes manufacturers use a more cryptic name.
For example a 'BlackGold BT3595' is reported as '7231 BDA analog
Capture'.

The *AM\_KSCATEGORY\_CAPTURE* section lists all devices which can be
used for analog input and output (sound cards as well as tuner cards
should be expected to be here). \[If your card is not listed in the
FilterCheck log file then it is not supported by NextPVR.\]

<div class="vspace">

</div>

## <span id="toc3"></span> 3. Determine the type of tuner card

Look for the *AM\_KSCATEGORY\_ENCODER* and *AM\_KSCATEGORY\_MULTIPLEXER*
sections in the FilterCheck log file. If they are empty then you have a
software encoding based device, if not then you have a tuner which
supports hardware encoding.

**Software encoding example FilterCheck.log file**

<div>

[![](Walkthrough.AddingAnAnalogDevice?action=download&upname=ExampleSoftwareEncodingFilterCheckOutputEncoderMultiplexerSection.png)](Walkthrough.AddingAnAnalogDevice?action=imagelink&i=ExampleSoftwareEncodingFilterCheckOutputEncoderMultiplexerSection.png)

</div>

**Hardware encoding example FilterCheck.log file**

<div>

[![](Walkthrough.AddingAnAnalogDevice?action=download&upname=ExampleHardwareEncodingFilterCheckOutputEncoderMultiplexerSection.png)](Walkthrough.AddingAnAnalogDevice?action=imagelink&i=ExampleHardwareEncodingFilterCheckOutputEncoderMultiplexerSection.png)

</div>

<div class="vspace">

</div>

## <span id="toc4"></span> 4. Add your tuner to the analog devices configuration file

The final step is to add an entry to the AnalogDevice.xml configuration
file with the information you have found in the previous steps. This
file can be found in the [data directory](QuickStart.InstalledParts) and
should be opened with Notepad.

Each device entry is made of 3 or 4 parts, depending on the type of
tuner.

<div class="vspace">

</div>

1.  Filter - the name of the analog Tuner as it is shown in the
    FilterCheck log file.
2.  Name - A friendly name for the device (this can be anything you
    want).
3.  Type - The encoding type (SOFT\_ENCODE or HARD\_ENCODE).
4.  FilterEncoder - The name of the hardware encoder as it is shown in
    the FilterCheck log file.

**Examples**

<div class="vspace">

</div>

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr class="odd">
<td><pre><code> &lt;Device filter=&quot;7231 BDA Analog Capture&quot;&gt;
  &lt;Name&gt;BlackGold BT3595&lt;/Name&gt;
  &lt;Type&gt;SOFT_ENCODE&lt;/Type&gt;
 &lt;/Device&gt;</code></pre></td>
<td><a href="Walkthrough.AddingAnAnalogDevice?action=imagelink&amp;i=ExampleSoftwareEncodingFilterCheckOutput.png" class="wikilink"><img src="Walkthrough.AddingAnAnalogDevice?action=download&amp;upname=ExampleSoftwareEncodingFilterCheckOutput.png" width="200" /></a></td>
</tr>
<tr class="even">
<td><pre><code> &lt;Device filter=&quot;ATI AVStream Analog Capture&quot;&gt;
  &lt;Name&gt;ATI 650 Pro&lt;/Name&gt;
  &lt;Type&gt;HARD_ENCODE&lt;/Type&gt;
  &lt;FilterEncoder&gt;ATI AVStream MPEG2 Multiplexer&lt;/FilterEncoder&gt;
 &lt;/Device&gt;</code></pre></td>
<td><a href="Walkthrough.AddingAnAnalogDevice?action=imagelink&amp;i=ExampleHardwareEncodingFilterCheckOutput.png" class="wikilink"><img src="Walkthrough.AddingAnAnalogDevice?action=download&amp;upname=ExampleHardwareEncodingFilterCheckOutput.png" width="200" /></a></td>
</tr>
</tbody>
</table>

**AnalogDevices.xml file with both of the examples above added**

<div>

[![](Walkthrough.AddingAnAnalogDevice?action=download&upname=ExampleAnalogDevicesXmlFile.png)](Walkthrough.AddingAnAnalogDevice?action=imagelink&i=ExampleAnalogDevicesXmlFile.png)

</div>

<div class="vspace">

</div>

## <span id="toc5"></span> 5. Restart NextPVR

Save the AnalogDevice.xml and restart NextPVR. You should now see your
analog device in the [devices list](Configuration.Devices).

<div class="vspace">

</div>

-----

Category:[DeviceSetupWalkthrough](Category.DeviceSetupWalkthrough)

</div>

<span style="font-size:69%">*Page last modified on January 24, 2011, at
01:44 PM*</span>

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

[Wiki Login](Walkthrough.AddingAnAnalogDevice?action=login)

[Page History](Walkthrough.AddingAnAnalogDevice?action=diff)  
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
