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

# NMT Useful Tips

<div id="alt-donate-float">

Please support ![NextPVR](pub/skins/npvr/images/logo_small_dark.png
"NextPVR") [![Please support
NextPVR](pub/skins/npvr/images/donate_small.png
"Please support NextPVR")](http://www.nextpvr.com/donate/ "Please support NextPVR")

</div>

</div>

<div id="content" class="wiki-page" role="main">

<div id="wikitext">

<div class="toc">

<span id="toc"></span>**On this page...**
([hide](javascript:toggle\('tocid'\);))

  - [How do I start NextPVR quickly?](#toc1)
  - [How do I automatically load NextPVR?](#toc2)
  - [How can I use the Hauppauge or MCE remote with an NMT?](#toc3)
  - [How can I use more than one server?](#toc4)

</div>

<div class="vspace">

</div>

### <span id="toc1"></span> How do I start NextPVR quickly?

To quickly start NextPVR from the selection screen on the NMT (if using
the default N-PVR.html to load), you can use the shortcut of:

<div class="indent">

\# Blue Enter Enter <span style="font-size:83%">(where \# is the menu
number of the mvpmc share)</span>

</div>

If you are using auto load index.htm and/or index\_sd.htm to load, the
shortcut is:

<div class="indent">

\# wait 3 seconds <span style="font-size:83%">(where \# is the menu
number of the mvpmc share)</span>

</div>

<div class="vspace">

</div>

### <span id="toc2"></span> How do I automatically load NextPVR?

**Using 'Auto Load' index.htm and/or index\_sd.htm to load NextPVR
automatically**

<div class="indent">

*<span style="font-size:83%">Original script by goofygrin major
modifications by Jaggy</span>*

</div>

On a cold boot up of your NMT it will automatically select the last used
share from the source screen after 20/30 seconds & then run index.htm
(or index\_sd.htm) which (using the attached) will automatically load
NextPVR after 3 seconds if you don't press "enter" at the prompt.

<div class="indent">

<span style="font-size:83%">(to speed up loading you can select your
share at the source screen & press enter or press the number of</span>

</div>

<div class="indent">

<span style="font-size:83%">the share & it will then instantly run
index.htm or index\_sd.htm)</span>

</div>

From standby: To exit, hit 'Power' on the remote and then hit it again
as soon as you see the NMT 'clapper-board' image to put the PCH into
standby.

To re-start, turn on the TV then press 'Power' on the NMT remote, almost
immediately you will see the NMT Home screen followed immediately by the
box showing "Press ENTER to STOP NextPVR loading". After 3 seconds the
screen will go black and then perhaps 4-5 seconds later it will show the
NextPVR MainMenu.

The images on the right are what you see if you don't press "enter" the
images on the left are after pressing "enter"

``` 
 (they look different on the TV screen & have a green hi-light bar & no underlines)
```

<div class="vspace">

</div>

<div>

![](Client.Client?action=download&upname=NMT_Autoload.jpg)

</div>

The images at the top are for the two option menu (NMT-index-2.zip) the
images at the bottom are for the four option menu (NMT-index-4.zip)

<div class="vspace">

</div>

``` 
 Download:Client./NMT-index-2.zip (269 downloads) Download:Client./NMT-index-4.zip  (219 downloads)
```

**Installation:**

Download NMT-index-x.zip & unzip into your share folder (C:\\mvpmc as
default)

<div class="vspace">

</div>

``` 
 I have recently discovered that you can have both HD & SD index's in your share at the same time & it
 will use whichever is appropriate for the TV it is trying to load.
 I would recommend that you should just edit both the index scripts in the .zip and leave them in your share .
 This also means if you have more than one NMT & a mix of HD & SD TV's you can still use these scripts
```

Open your N-PVR.html (found in your share folder) in a linux editor &
find this line

<div class="vspace">

</div>

<div id="sourceblock1" class="sourceblock">

<div class="sourceblocktext">

<div class="xml">

<span class="sc3"><span class="re1">\<a</span>
<span class="re0">href</span>=<span class="st0">"http://localhost.drives:8883/NETWORK\_SHARE/PVR-SERVER:mvpmc/npvr.cgi"</span><span class="re2">\></span></span>N-PVR<span class="sc3"><span class="re1">\</a<span class="re2">\></span></span></span>

</div>

</div>

<div class="sourceblocklink">

</div>

</div>

take a note of the share name.... in this case
<span style="color: red;">PVR-SERVER:mvpmc</span> ....(NOTE: it is case
sensitive) open index.htm & index\_sd.htm in your editor & edit the
references to the share (there are three of them, don't miss the one
down near the bottom of the script) to be
<span style="color: red;">EXACTLY</span> the same as it is in your
N-PVR.html.

Cold boot your NMT & manually select your share for the first time at
the network browser (source) screen as it needs to be your last used
option for it to work automatically, it should them jump to the loading
screen & after 3 seconds load NextPVR. On the next boot of your NMT it
should automatically load if you don't press "enter" at the prompt.

*<span style="color: blue;">NOTE:</span> If you remove index.htm and
index\_sd.htm from your share folder your install will be back to the
way it was, so there is no real danger of breaking a good working setup
when trying this out.*

<div class="vspace">

</div>

-----

More than one server? Here are some multi-server index(sd).htm scripts
that will work with the standard setup for multi-servers as outlined
below in the section **<span style="font-size:83%">"More than one
server?" "Selecting which server to use from the NMT menu"</span>**

<div class="indent">

<span style="font-size:83%">(For the three server setup you will need to
create npvr1.cgi & npvr2.cgi along with startmeup1 & startmeup2
scripts)</span>

</div>

This will load your NextPVR (Main Server) automatically if not
interrupted by pressing "enter" at the prompt. (don't forget to edit the
references to the share (for two servers there are four of them, for
three servers there are five of them)

<div class="vspace">

</div>

``` 
 Download:Client./NMT-index-2servers.zip (196 downloads) Download:Client./NMT-index-3servers.zip (205 downloads)
```

<div class="vspace">

</div>

### <span id="toc3"></span> How can I use the Hauppauge or MCE remote with an NMT?

**If you have the newer Hauppauge remote or an MCE remote and wished it
worked with your NMT, well now it can.**

<div class="indent">

*<span style="font-size:83%">Originally Posted by mvallevand (edited by
Jaggy)</span>*

</div>

[Download:lircd1.zip](Client.NMTUsefulTips?action=downloadman&upname=lircd1.zip)
(71 downloads)

**Installation**

<div class="indent">

Place the extracted lircd1 file in your mvpmc share and modify the
initialisation area of npvr.cgi to include these commands

</div>

<div class="vspace">

</div>

``` 
 cp /etc/mvpmc/lircd1 /bin
 killall lircd
 lircd1 &
```

{here is an example of my npvr.cgi}

<div class="vspace">

</div>

<div style="color: blue;">

``` 
 #!/bin/sh

 echo "Content-Length: 29";
 echo "Content-type: text/html";
 echo "";

 cd ~
 if [ -f /etc/mvpmc/mvpmcx2 ]
 then
    echo "mvmcx2 is loaded";
 else
    mkdir /etc/mvpmc
    mount -t cifs //192.168.0.150/mvpmc /etc/mvpmc -o username=root,rw
    cp /etc/mvpmc/utelnetd /usr/bin
```

</div>

<div style="color: red;">

``` 
    cp /etc/mvpmc/lircd1 /bin
    killall lircd
    lircd1 &
```

</div>

<div style="color: blue;">

``` 
    ln -s /lib/librmjpeg.so /lib/libjpeg.so.62
    ln -s /lib/librmzlib.so /lib/libz.so
    ln -s /lib/librmzlib.so /lib/libz.so.1
    ln -s /lib/librmzlib.so /lib/libz.so.123
    utelnetd -l /bin/sh -p 23 &
    echo "Telnetd started on port 23............";
 fi
 killall gaya
 sh -c /etc/mvpmc/startmeup 2>/dev/null >/dev/null &
 exit 0;
```

</div>

**NMT Keys**  
If you need your NMT remote it will still work however the
Hauppauge/MCE, remote will work for most NMT functions as well.

Here is some NMT mappings.

<div class="vspace">

</div>

``` 
 Zoom = #
 Time Seek = *
 Angle = Record
 Title = Video
 USB Eject = Go
 Source = Menu
```

<span style="color: red;">**NOTE:**</span> You will still have to use
your NMT remote to navigate the menus on powering up your NMT until it
has loaded mvpmcx2

**Problems with your remotes range?**

<div class="indent">

*<span style="font-size:83%">Originally Posted by roy</span>*

</div>

Check out this thread
<http://www.networkedmediatank.com/showthread.php?tid=7173>

<div class="vspace">

</div>

<div class="indent">

*<span style="font-size:83%">Originally Posted by Jaggy</span>*

</div>

And/or this thread
<http://forums.nextpvr.com/showthread.php?46351-Remote-sensitivity......fixed-%29>

<div class="vspace">

</div>

### <span id="toc4"></span> How can I use more than one server?

**More than one server? Want to be able to swap back & forward between
them quickly & easily?**

<div class="indent">

*<span style="font-size:83%">Originally Posted by mvallevand</span>*

</div>

First, I would place the mvpmc share on an always-on share so you don't
have to worry about the un-mounting.

Then I would add a third entry in N-PVR.html pointing to npvr1.cgi, and
create npvr1.cgi pointing to startmemup1. In each startmeup add the ip
of the NextPVR server you want to talk to on the command line with
--emulate xx.xx.xx.xx

**What I did & how I did it:**

<div class="indent">

*<span style="font-size:83%">Originally Posted by Jaggy</span>*

</div>

Modified "N-PVR.html" to add another selectable option that loads
"npvr1.cgi" instead of "npvr.cgi" (you can edit the displayed name to
whatever suits you) I also changed the background colour & made the gaps
between selections bigger for easier viewing while I was at it.

<div class="vspace">

</div>

<div>

![](Client.Client?action=download&upname=N-PVRhtml.jpg)

</div>

<div class="vspace">

</div>

<div class="indent">

Here is a copy of My N-PVR.html
[Download:Client./N-PVRhtml.zip](Client.Client?action=downloadman&upname=N-PVRhtml.zip)
(205 downloads)

</div>

<div class="vspace">

</div>

<div id="sourceblock2" class="sourceblock">

<div class="sourceblocktext">

<div class="xml">

<span class="sc3"><span class="re1">\<a</span>
<span class="re0">href</span>=<span class="st0">"http://localhost.drives:8883/NETWORK\_SHARE/PVR-SERVER:mvpmc/npvr.cgi"</span><span class="re2">\></span></span>NextPVR
(Main
Server)<span class="sc3"><span class="re1">\</a<span class="re2">\></span></span></span>  
<span class="sc3"><span class="re1">\<BR<span class="re2">\></span></span></span>  
<span class="sc3"><span class="re1">\<BR<span class="re2">\></span></span></span>  
<span class="sc3"><span class="re1">\<a</span>
<span class="re0">href</span>=<span class="st0">"http://localhost.drives:8883/NETWORK\_SHARE/PVR-SERVER:mvpmc/npvr1.cgi"</span><span class="re2">\></span></span>NextPVR
(Second
Server)<span class="sc3"><span class="re1">\</a<span class="re2">\></span></span></span>

</div>

</div>

<div class="sourceblocklink">

</div>

</div>

(If you decide to use my N-PVR.html you will need to edit the share
<span style="color: red;">PVR-SERVER:mvpmc</span> to exactly match what
is in your original N-PVR.html (highlighted in red) NOTE: it is case
sensitive)

Made a copy of "npvr.cgi" with the name "npvr1.cgi" & edited it so it
loads "startmeup1" instead of "startmeup"

<div class="vspace">

</div>

``` 
 sh -c /etc/mvpmc/startmeup1 2>/dev/null >/dev/null &
```

Edited "startmeup" to add "--emulate 192.168.0.150" to the mvpmcx2
command (this is the network address of my main NextPVR server you will
need to edit it to yours)

<div class="vspace">

</div>

``` 
 /etc/mvpmc/mvpmcx2 --emulate 192.168.0.150 &
```

Made a copy of "startmeup" with the name "startmeup1" & changed
"--emulate 192.168.0.150" to "--emulate 192.168.0.160" (this is the
network address of my second NextPVR server you will need to edit it to
yours)

In config on my second server under the "MVP & NMT" tab told it to
autostart a server & copied the MAC address section in config.xml from
my main server & pasted it into config.xml on my second server so
NextPVR displayed correctly on my TV.

</div>

<span style="font-size:69%">*Page last modified on October 17, 2015, at
10:31 PM*</span>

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

[Wiki Login](Client.NMTUsefulTips?action=login)

[Page History](Client.NMTUsefulTips?action=diff)  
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
