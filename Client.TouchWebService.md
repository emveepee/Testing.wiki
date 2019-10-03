<div id="outer-wrap">

<div id="wrapper">

<div id="inner-wrap">

<div id="logo">

</div>

<div id="header-links">

<div class="navbar navbar-inverse navbar-fixed-top" role="navigation">

<div class="container">

<div class="navbar-header">

[NextPVR](http://nextpvr.com)

</div>

<div class="collapse navbar-collapse">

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

# Touch Web Service

<div id="alt-donate-float">

Please support ![NextPVR](pub/skins/npvr/images/logo_small_dark.png
"NextPVR") [![Please support
NextPVR](pub/skins/npvr/images/donate_small.png
"Please support NextPVR")](http://www.nextpvr.com/donate/ "Please support NextPVR")

</div>

</div>

<div id="content" class="wiki-page" role="main">

<div id="wikitext">

Introduced in NextPVR v2.3.6, the 'touch' web service is an experimental
feature to allow 'remoting' of the NextPVR user interface using a
standard HTTP connection.

This page is to explain a little about how it works and is aimed mainly
at those who want to create their own clients for smartphones, tablets
and other remote devices.

The details here are fairly basic at the moment but if you understand
how to work with HTML, Javascript and jQuery you shouldn't have a
problem. I understood little about this stuff a few weeks ago and
somehow 'volunteered' myself to rework Sub's initial version (learning a
great deal along the way). :D

**Using the service**

Access to the service is through NextPVR's built-in web service using a
URL in the following format...

<div class="vspace">

</div>

<div class="indent">

[http://\<server-ip\>:\<port-number\>/touch/client.html](http://%3Cserver-ip%3E:%3Cport-number%3E/touch/client.html)

</div>

**Files**

The relevant files are found in the NextPVR 'data' folder under
\\web\\touch

<div class="vspace">

</div>

<div class="indent">

**The following files can be left as they are:**

<div class="vspace">

</div>

<div class="indent">

client.html - General purpose 'main' entry point for all types of
browser clent

<div class="vspace">

</div>

</div>

<div class="indent">

jquery-1.7.1.min.js - The official distribution of the minified jQuery v
1.7.1 file

<div class="vspace">

</div>

</div>

<div class="indent">

jquery.wipetouch-1.1.0-mod.js - Modified version of the WipeTouch
Javascript plugin

</div>

<div class="vspace">

</div>

</div>

<div class="indent">

**Files most likely to be modified:**

<div class="vspace">

</div>

<div class="indent">

nextpvr.touch.wipetouch.js - Helper functions for client.html to
interface with the jQuery WipeTouch plugin

<div class="vspace">

</div>

</div>

<div class="indent">

nextpvr.touch.common.js - Common functions for all client browser types

<div class="vspace">

</div>

</div>

<div class="indent">

nextpvr.touch.generic.js - Functions used by generic browsers (see
Client Types below)

<div class="vspace">

</div>

</div>

<div class="indent">

nextpvr.touch.android.js - The same functions as above but which act in
an Android specific way (see Client Types below)

</div>

</div>

**How it works**

The 'touch' client is served by an instance of NextPVR.exe in the same
way as MVPs / NMTs are served. The key part is an HTML \<img /\> element
which is updated at each key-press, mouse-click or touch-screen action.
The first image is retrieved in client.html as follows...

<div class="vspace">

</div>

<div class="indent">

\<div id="BasicDemo" \>

<div class="indent">

\<img id="nscreen" /\>

</div>

</div>

<div class="indent">

\</div\>

</div>

<div class="indent">

\<script type="text/javascript"\>setImageSource()\</script\>

</div>

The setImageSource() function is part of nextpvr.touch.common.js which
in turn calls the relevant function in the 'client type' javascript
file.

The code for subsequent image updates can be found in the different
Javascript 'client type' files and also the nextpvr.touch.wipetouch.js
file.

**Touch-screen fundamentals**

The service uses a jQuery plugin called
[WipeTouch](http://wipetouch.codeplex.com/). The NextPVR \\web\\touch
distribution includes a version which I modified to provide customisable
click / double-click functionality (nextpvr.wipetouch-1.1.0-mod.js).

To change the click / double-click parameters, modify the
**nextpvr.touch.wipetouch.js plugin** with the parameters used to
initialise the WipeTouch plugin (values in milliseconds)...

<div class="vspace">

</div>

<div class="indent">

$("\#BasicDemo").wipetouch( {

<div class="indent">

...

</div>

<div class="indent">

maxClickDuration: 400,

</div>

<div class="indent">

minDblClickDuration: 1000,

</div>

<div class="indent">

maxDblClickDuration: 2250,

</div>

<div class="indent">

...

</div>

</div>

<div class="indent">

});

</div>

**Playing media and watching Live TV**

After each 'click' or 'double-click' or Enter key-press, the Javascript
needs to use the following URL to see if there is any further action to
take with respect to streaming media or playing Live TV...

<div class="vspace">

</div>

<div class="indent">

[http://\<server-ip\>:\<port-number\>/activity](http://%3Cserver-ip%3E:%3Cport-number%3E/activity)

</div>

The response string will either be empty (CR/LF only) or will provide a
URL stub to append to the server/port as an HTTP GET request in order to
stream. The responses are commented in the 'client type' Javascript
files and will be one of the following.

<div class="vspace">

</div>

<div class="indent">

/transcode...

</div>

or

<div class="vspace">

</div>

<div class="indent">

/stream...

</div>

These will also need to be appended to the server/port URL and passed to
a media player. The 'transcode' is for Live TV and 'stream' is for
Music, Recordings and Videos.

**Client types**

In order to separate platform specific behaviour, I opted to create
individual Javascript files with a naming convention as follows...

nextpvr.touch.\<client-type\>.js

Each of these platform specific files should implement the same
functions (even if they do nothing).

At the time of the release of NextPVR v2.3.6, files are included for
'generic' and 'android' platforms.

In order to support other platforms, the current mechanism is to examine
the User-agent part of the first HTTP request to try to identify a
unique string.

The 'generic' version should work with standard PC browsers for
demonstration purposes although streaming and Live TV will NOT work.

For an Android app to use for testing, search the Android Market for
***ntouch nextpvr***. Please note it is experimental and provided for
demo purposes only. To play audio/video you will need suitable 3rd party
apps installed on your device. I'll be providing source code as an
example for any other Android developers to use freely ASAP.

**Skin**

As the clients may be 'small screen', there is an option in the NextPVR
config.xml file to provide a separate skin to allow customising the UI.

<div class="vspace">

</div>

<div class="indent">

\<WebClientSkin\>Touch\</WebClientSkin\>

</div>

I've made a copy of the default skin with a few modifications for small
screens.
[Download:Touch.zip](Client.TouchWebService?action=downloadman&upname=Touch.zip)

</div>

<span style="font-size:69%">*Page last modified on January 23, 2012, at
06:53 PM*</span>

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

  - [NMT](Client.NMT)
  - [MVP](Client.MVP)
  - [PC](Client.PC)
  - [Linux-PC](Client.Linux-PC)
  - [Web](Client.Web)
  - [Touch Web Service](Client.TouchWebService)
  - [XBMC](Client.XBMC)

<div class="vspace">

</div>

-----

[Glossary](Glossary.Glossary)

-----

[Wiki Login](Client.TouchWebService?action=login)

[Page History](Client.TouchWebService?action=diff)  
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
