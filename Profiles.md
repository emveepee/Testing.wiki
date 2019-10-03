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

# Steeb Sandbox

<div id="alt-donate-float">

Please support ![NextPVR](pub/skins/npvr/images/logo_small_dark.png
"NextPVR") [![Please support
NextPVR](pub/skins/npvr/images/donate_small.png
"Please support NextPVR")](http://www.nextpvr.com/donate/ "Please support NextPVR")

</div>

</div>

<div id="content" class="wiki-page" role="main">

<div id="wikitext">

The following example creates a folder for the MC2XML EPG data in the
root folder of a C: drive. The MC2XML EPG data folder does not have to
be in this location but the **UpdateEPG.bat** file must point to the
location of the MC2XML EPG folder. It also presumes that **mc2xml.exe**
has been downloaded to a "temp" folder on the root of the C: drive.

1\. Create a folder for the EPG data in the C: drive and put the
**mc2xml.exe** binary in that folder (use a GUI file manager, Windows
Explorer or a command line).

To create the EPG folder and copy **mc2xml.exe** into it from the
command line:

<div class="vspace">

</div>

<div id="sourceblock1" class="sourceblock">

<div class="sourceblocktext">

<div>

md C:\\EPG\\  

</div>

</div>

<div class="sourceblocklink">

</div>

</div>

<div class="vspace">

</div>

<div id="sourceblock2" class="sourceblock">

<div class="sourceblocktext">

<div>

copy C:\\temp\\mc2xml.exe C:\\EPG\\  

</div>

</div>

<div class="sourceblocklink">

</div>

</div>

2\. Optionally create an **mc2xml.chl** file (make sure that notepad
doesn't append a ".txt" extension to this filename) listing the channels
you want included in your EPG (see **General Information** above for
file format). If you do not specify which channels to grab all available
channels and programme data for them will be downloaded resulting in a
much larger **xmltv.xml** file size.

<div class="vspace">

</div>

<div id="sourceblock3" class="sourceblock">

<div class="sourceblocktext">

<div>

notepad C:\\EPG\\mc2xml.chl  

</div>

</div>

<div class="sourceblocklink">

</div>

</div>

When prompted agree to create a new file. Include any specific channel
information (see above) in the **mc2xml.chl** file and save it.

3\. Create a file called **UpdateEPG.bat** and save it in the **scripts
folder** of the **NextPVR data directory** and edit it with a text
editor (notepad). Add any optional command line parameters to MC2XML
that you might want. (see **mc2xml options** above) (make sure that
notepad doesn't append a ".txt" extension to this filename).

To create **UpdateEPG.bat** from the command line:

(a) Windows XP, Server 2003:

<div class="vspace">

</div>

<div id="sourceblock4" class="sourceblock">

<div class="sourceblocktext">

<div>

notepad C:\\Documents and Settings\\All Users\\Application
Data\\NPVR\\Scripts\\UpdateEPG.bat  

</div>

</div>

<div class="sourceblocklink">

</div>

</div>

When prompted agree to create a new file. Enter relevant content in the
file and save it. Simple example contents of **UpdateEPG.bat**:

<div class="vspace">

</div>

<div id="sourceblock5" class="sourceblock">

<div class="sourceblocktext">

<div>

cd C:\\EPG  
mc2xml  

</div>

</div>

<div class="sourceblocklink">

</div>

</div>

(b) Windows Vista, 7, Server 2008:

<div class="vspace">

</div>

<div id="sourceblock6" class="sourceblock">

<div class="sourceblocktext">

<div>

notepad C:\\Users\\Public\\NPVR\\Scripts\\UpdateEPG.bat  

</div>

</div>

<div class="sourceblocklink">

</div>

</div>

When prompted agree to create a new file. Enter the relevant content to
the file and save it. Simple example contents of **UpdateEPG.bat**:

<div class="vspace">

</div>

<div id="sourceblock7" class="sourceblock">

<div class="sourceblocktext">

<div>

cd C:\\EPG  
mc2xml  

</div>

</div>

<div class="sourceblocklink">

</div>

</div>

4\. Navigate to the newly created .bat and run it (double click on
**UpdateEPG.bat**) and MC2XML will ask you to input your Postal/Zip code
(ie: "10000"), Country Code (ie: "us"), and will allow you to toggle any
options (check "-a" and/or "-A" if you want \*'s in your listings to
indicate new programmes).

It will then ask you to select a lineup number. MC2XML will save this
selection to **mc2xml.dat** and create an **xmltv.xml file** in the
**C:\\EPG folder**. (If you selected the wrong lineup delete
**mc2xml.dat** and try again).

Now you can set up NextPVR to use the programme data downloaded by
MC2XML.

5\. Depending on the type of capture cards you have installed on your
system use the following:

(a) For Analog only devices

If there are only analog devices installed on your system select the
analog device in the "Devices" section of the NextPVR "Settings" screen.
Select "Device Setup" and use the "Import" option and browse to the
location of the newly created **xmltv.xml** file. All available channels
will be loaded, if you have not specified only the channels you wish to
use in the **mc2xml.chl** file use the "Delete" option to remove
channels you do not wish to view. "OK" all settings. Then select the
"UpdateEPG" button in the "Channels" section of the "Settings" screen
which will populate the EPG with programme data.

(b) For Digital only devices

For digital devices make sure to have run a **channel scan** on each
device you wish to map the XML EPG data to in the "Devices" section of
the NextPVR "Settings" screen and choose "Channels". Select a channel
that you wish to use the MC2XML EPG source for, from the drop down list
select XMLTV and browse to locate the newly created **xmltv.xml** file.
If NextPVR does not automatically match the channel name to the name in
the XMLTV file use the dropdown list to choose the channel. "OK" this
setting. If mapping multiple channels to your MC2XML **xmltv.xml** file
choose the "Bulk Map" option to easily edit the rest of the channels.
Once finished editing use the "UpdateEPG" button to populate the EPG
with programme data.

(c) For Analog **and** Digital devices on the same system use a
combination of the above.

6\. Set the "EPG Update Hour" in the "Misc" section of the "Settings"
screen and NextPVR will automatically run **UpdateEPG.bat** at the set
time before it imports the programme data from the **xmltv.xml** file
and updates the EPG.

</div>

<span style="font-size:69%">*Page last modified on February 03, 2011, at
02:00 PM*</span>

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

[Media](Media.Media)

[Community](Community.Community)

[Hardware](Hardware.Hardware)

[Clients/Extenders](Client.Client)

<div class="vspace">

</div>

-----

[Glossary](Glossary.Glossary)

-----

[Wiki Login](Profiles.SteebSandbox?action=login)

[Page History](Profiles.SteebSandbox?action=diff)  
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
