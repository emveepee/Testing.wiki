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

# Installing mvpmc2

<div id="alt-donate-float">

Please support ![NextPVR](pub/skins/npvr/images/logo_small_dark.png
"NextPVR") [![Please support
NextPVR](pub/skins/npvr/images/donate_small.png
"Please support NextPVR")](http://www.nextpvr.com/donate/ "Please support NextPVR")

</div>

</div>

<div id="content" class="wiki-page" role="main">

<div id="wikitext">

This walkthrough is a 'dummies guide' to installing and configuring the
NextPVR NMT client, mvpmcx2.

<div class="vspace">

</div>

<div class="toc">

<span id="toc"></span>**On this page...**
([hide](javascript:toggle\('tocid'\);))

  - [1. Configure a Guest share on the server](#toc1)
  - [2. NMT Configuration](#toc2)
      - [2.1 Adding Network Share](#toc3)
      - [2.2 Set NMT Video Output](#toc4)
  - [3. Testing the Connection](#toc5)
  - [4. Install mvpmcx2 using NMTInstall tool](#toc6)
      - [4.1. Installation Options](#toc7)
      - [4.2. Installation Folder](#toc8)
      - [4.3. Setup Options](#toc9)
      - [4.4. NextPVR Installation Options (if selected to install
        NextPVR)](#toc10)
      - [4.5. Installer Details / Summary Screen](#toc11)
  - [5 Start NPVR](#toc12)
  - [6. Further Reading](#toc13)

</div>

<div class="vspace">

</div>

# <span id="toc1"></span> 1. Configure a Guest share on the server

A guest share should be created on the server for the NMT to use for
configuration and startup files. The default install folder for mvpmcx2
is C:\\mvpmc. The exact steps to follow depend on the Windows version
which is running on the server.

**Windows 2000/XP** Simple File Sharing is enabled. See
[support.microsoft.com](http://support.microsoft.com/default.aspx?scid=kb;en-us;304040).

**Windows Vista and Windows 7** See the [networkedmediatank.com
wiki](http://www.networkedmediatank.com/wiki/index.php/Network_Share)
for a great guide. Remember that Password Protected Sharing should be
disabled.

<div class="vspace">

</div>

# <span id="toc2"></span> 2. NMT Configuration

Mounting the network share and setting a video output.

<div class="vspace">

</div>

## <span id="toc3"></span> 2.1 Adding Network Share

The network share needs to be set using the NMT interface. NMT Interface
-\> Settings -\> Network Share -\> Add.

  - Share Name: Leave Blank
  - URL: smb://Machine-Hostname/mvpmc
  - Username: Leave Blank
  - Password: Leave Blank

The machine name is case sensitive.

<div class="vspace">

</div>

## <span id="toc4"></span> 2.2 Set NMT Video Output

The video output is set under NMT Interface -\> Settings -\> Audio/Video
-\> Video Output. The output must be specified and not set to Auto.
Match the output to your TV setup.

<div class="vspace">

</div>

# <span id="toc5"></span> 3. Testing the Connection

Before continuing, it is recommended to perform a simple test to check
the connection between the server and NMT. This can be as simple as
playing a audio or video file from the default NMT interface from the
share.

<div class="vspace">

</div>

# <span id="toc6"></span> 4. Install mvpmcx2 using NMTInstall tool

The NMTInstall program has been designed to require a minimum user
input, and you are strongly recommended to accept all defaults.

<div class="vspace">

</div>

## <span id="toc7"></span> 4.1. Installation Options

<div>

![](Client.Client?action=download&upname=NMTInstall1.png)

</div>

Select your installation options. Existing NextPVR users could remove
all the choices in the first option except for installing mvpmcx2 and
can decide whether they want to try the new skins and plugins in the
third. Installing the Next-PVR updates is still recommended.

<div class="vspace">

</div>

## <span id="toc8"></span> 4.2. Installation Folder

<div>

![](Client.Client?action=download&upname=NMTInstall2.png)

</div>

Select the location for your client files (default recommended). If you
want to use a USB drive on the NMT, insert the USB drive and chose it as
the destination. This is not important for CSI hard disk installations,
but it is a good idea to keep the folder so NextPVR updates are only
downloaded once.

<div class="vspace">

</div>

## <span id="toc9"></span> 4.3. Setup Options

<div>

![](Client.Client?action=download&upname=NMTInstall3.png)

</div>

Enter the MAC address, mode (PCH2 recommended) and desired menu
resolution. The MAC address and screen settings are only used when you
select to update the NextPVR PCH settings. They really are only needed
when adding devices for the first time and can be left as is at other
times.

When you select installation of mvpmcx2 the latest versions of the
original or current versions will be downloaded from mvpmc.org.
Selecting the original PCH version is not recommended.

The menu resolution should be left at 720p even if you use a 1080i/p
monitor. Videos will play at the higher resolution but the menu screens
will be a lot faster.

<div class="vspace">

</div>

## <span id="toc10"></span> 4.4. NextPVR Installation Options (if selected to install NextPVR)

Accept all defaults on the NextPVR install until you click on Finish.

<div class="vspace">

</div>

## <span id="toc11"></span> 4.5. Installer Details / Summary Screen

Review the Details for errors and click Close.

<div class="vspace">

</div>

# <span id="toc12"></span> 5 Start NPVR

To start NextPVR from the selection screen on the NMT (if using the
default N-PVR.html to load), you can use the shortcut of:

<div class="indent">

\# Blue Enter Enter <span style="font-size:83%">(where \# is the menu
number of the mvpmc share)</span>

</div>

<div class="vspace">

</div>

# <span id="toc13"></span> 6. Further Reading

[Tips & Tricks Page](Client.NMTUsefulTips) - Advanced Options

[NMT Client Page](Client.NMT) - NMT Client Information.

</div>

<span style="font-size:69%">*Page last modified on December 31, 2011, at
03:49 AM*</span>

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

[Wiki Login](Walkthrough.Installingmvpmc2?action=login)

[Page History](Walkthrough.Installingmvpmc2?action=diff)  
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
