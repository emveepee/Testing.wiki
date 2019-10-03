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

# Advanced Remote Config

<div id="alt-donate-float">

Please support ![NextPVR](pub/skins/npvr/images/logo_small_dark.png
"NextPVR") [![Please support
NextPVR](pub/skins/npvr/images/donate_small.png
"Please support NextPVR")](http://www.nextpvr.com/donate/ "Please support NextPVR")

</div>

</div>

<div id="content" class="wiki-page" role="main">

<div id="wikitext">

## Advanced Remote Configuration

### Using Remotes without NPVR in focus, through Hauppauge IR software or IR Server Suite

Needing NPVR to have focus in order to use your remote can be a major
nuisance. It is possible to have your remote commands sent directly to
NPVR whether or not it is the program in focus. This is particularly
useful with dual display setups; I can browse the web on the monitor
attached to my NPVR server while someone else continues to use the
remote to operate NPVR, running on a secondary display. This can be done
using �window messages� targeting NPVR. We just need to know the message
codes that correspond to various commands, and how to implement them in
either the Hauppauge IR software, or IR server suite.

<div class="vspace">

</div>

### Hauppauge IR Software

As standard this software sends commands to the window in focus. To send
the commands direct to NPVR, we can target it using its window
class<sup>1</sup>. (There are other options, but this works
best)<sup>2</sup> This is done with the �findwnd� command, combined with
the appropriate message code for the commands you want to send. Details
of the message codes are shown here: [Command
List](Hardware.32775MessagesCommandList)

For example, the lines specifying the �arrow-up� and 'arrow down'
commands looks like this:

<div id="sourceblock1" class="sourceblock">

<div class="sourceblocktext">

<div class="ini">

<span class="re1">NAVUP</span><span class="sy0">=</span><span class="re2"><span class="br0">{</span>findwnd<span class="br0">(</span>WindowsForms10.Window.8.app.0.33c0d
9d,,<span class="br0">)</span><span class="br0">}</span><span class="br0">{</span>SendMsg<span class="br0">(</span>32775,38,0<span class="br0">)</span><span class="br0">}</span>
\\\\</span>  
<span class="re1">NAVDOWN</span><span class="sy0">=</span><span class="re2"><span class="br0">{</span>findwnd<span class="br0">(</span>WindowsForms10.Window.8.app.0.33c0d9d,,<span class="br0">)</span><span class="br0">}</span><span class="br0">{</span>SendMsg<span class="br0">(</span>32775,40,0<span class="br0">)</span><span class="br0">}</span></span>

</div>

</div>

<div class="sourceblocklink">

</div>

</div>

'WindowsForms10.Window.8.app.0.33c0d9d' is the 'window class' of NPVR.
32775 specifies the type of message to be sent, so this will stay the
same for all the commands. 38 and 40 are the codes for the 'arrow up'
and 'arrow down' keystrokes respectively.

You can use this attached irremote.ini file to control NPVR exclusively
with a Hauppauge 45 button remote:
[Irremote.zip](Hardware.AdvancedRemoteConfig?action=downloadman&upname=Irremote.zip)
(381 downloads)

<div class="vspace">

</div>

<div>

![](Hardware.Hauppauge45ButtonRemote?action=download&upname=Hauppauge45ButtonRemote.jpg)

</div>

Just drop the file into the C:\\Windows folder (be sure to take a backup
of your old one first), and restart the IR utility.

The green power button will start NPVR. (Change C:\\Progra\~1\\�. To
C:\\Progra\~2\\... in 64 bit Windows versions.)

You can change the functions of buttons as you wish to add extra
functionality. For example, in the attached file the �text� and �subcc�
keys have no commands associated with them, so these could be set to
other keystrokes, or to trigger .bat files (i.e. to close NPVR, or tell
the PC to sleep).

For example, the following line would use the 'text' button to trigger a
file named closenpvr.bat, in the root of the C: drive:

TEXT={run(C:\\closenpvr.bat)}

Additional info on using this software can be found
[here:](http://www.hazeveld.demon.nl/Docs/irremote-ini%20usage%20v22180.txt)  
  
  

### <span style="font-size:144%">IR Server Suite</span> \[IRSS\]

IR Server Suite is a powerful and easy to use program that, with a
supported receiver, will allow you to use almost any remote control with
your PC. (It can also be set up to change channels on your STB, and run
command when your PC goes in and out of standby.)

It can be downloaded
[here:](http://forum.team-mediaportal.com/threads/ir-server-suite-aka-irss-releases.75092/)
Once installed and configured with your receiver, setup for NPVR will be
done in the �Translator� component. Guide
[here:](http://wiki.team-mediaportal.com/1_MEDIAPORTAL_1/17_Extensions/3_Plugins/IRSS_%28IR_Server_Suite%29/Apps/Translator)

To set this up for NPVR you will need to add each key and assign
commands to it. These should be set up as �system wide� commands.

For each key you will need to follow these steps:

  - Click the �New� button and teach Translator the command by pressing
    the button on your remote.
  - Select the �Window Message� tab
  - Under �Target� select �Class� and paste in the Window Class of NPVR:
    WindowsForms10.Window.8.app.0.33c0d9d
  - Enter 32,775 in the �Message� box.
  - Enter the appropriate message code from the [command
    list](Hardware.32775MessagesCommandList) in the �Word Param� box.
    'Long Param' should be left at 0
  - Press �Set�.

The configuration can be exported to an xml file. I�ve attached a sample
XML configuration which should work with a Hauppauge 45 button remote if
imported:
[IRServerSuite.zip](Hardware.AdvancedRemoteConfig?action=downloadman&upname=IRServerSuite.zip)
(184 downloads)  
Again, the volume keys alter the system wide volume, and the �text� and
�subcc� keys are unassigned.

<sup>1</sup> *Window class is currently
�WindowsForms10.Window.8.app.0.33c0d9d� It is possible that this could
change with a future release, but you can check what it is with Spy++.
It is also the same in PVRX2, so the attached configurations can be used
to control GBPVR too.*

<sup>2</sup> *You can target the window name, but the window name can
change, as it does when you start watching something. Also, other
windows can have �NPVR� in their title (i.e. a browser when looking at
the support forum) and can receive commands by mistake. Similarly, IR
Server Suite can target �NextPVR.exe�, but this will stop working if you
enable a second instance of NextPVR.exe for an NMT or MPV.*

</div>

<span style="font-size:69%">*Page last modified on November 22, 2016, at
02:09 PM*</span>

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

  - [Channel Changers](Hardware.ChannelChangers)
  - [Remote Controls](Hardware.RemoteControls)
  - [Tuner Cards](Hardware.TunerCards)

[Clients/Extenders](Client.Client)

<div class="vspace">

</div>

-----

[Glossary](Glossary.Glossary)

-----

[Wiki Login](Hardware.AdvancedRemoteConfig?action=login)

[Page History](Hardware.AdvancedRemoteConfig?action=diff)  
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
