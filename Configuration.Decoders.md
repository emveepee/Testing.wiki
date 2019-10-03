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

# Decoders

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

[![](Configuration.Decoders?action=download&upname=ConfigurationDecoders1.png)](Configuration.Decoders?action=imagelink&i=ConfigurationDecoders1.png)

</div>

This tab contains configuration options related to the playback of your
audio and visual content.

<div class="vspace">

</div>

<div class="toc">

<span id="toc"></span>**On this page...**
([hide](javascript:toggle\('tocid'\);))

  - [Renderers](#toc1)
      - [Video Renderer](#toc2)
      - [Audio Renderer](#toc3)
  - [Decoders](#toc4)
      - [MPEG2 Video](#toc5)
      - [H.264 Video](#toc6)
      - [MPEG1 Audio](#toc7)
      - [AC3 Audio](#toc8)
      - [E-AC3 Audio](#toc9)
      - [ACC Audio](#toc10)
      - [HE-ACC Audio](#toc11)
      - [Only use mapped audio decoders during .ts playback](#toc12)

</div>

<div class="vspace">

</div>

## <span id="toc1"></span> Renderers

These options allow you to pick a renderer (software mechanism or
physical device) to use for video and audio. If the default option works
for you, it�s best to leave as is. If you get error messages or do not
see video or hear audio, work your way down the list, or try changing
the decoders.

<div class="vspace">

</div>

### <span id="toc2"></span> Video Renderer

These options allow you to set the rendering systems used by NextPVR to
play video. If the default option works for you, it�s best to leave as
is. If you get error messages or do not see video or hear audio, work
your way down the list, or try changing the decoders.

Supported renderers are:

**EVR**, a newer video renderer introduced in Windows Vista, with
slightly better colour and support for the next version of hardware
acceleration (DXVA2) for H.264 etc. It was also made available on
Windows XP with .NET 3.5+, but lacks the hardware acceleration features
on XP.

**VMR9** stands for Video Mixing Renderer uses Direct3D 9.x to control
the display hardware (graphics card). If you're running Windows XP this
may be a better choice than VMFR9 for some systems.

**VMR7** is an older version of VMR9.

<div class="vspace">

</div>

#### Overlay

The precursor to the newer DirectShow video renderers, Overlay uses less
system resources, and allows for slightly under powered machines to
still run a stable video playback. With Overlay you may speed things up,
but you may lose the ability to change the [Aspect
Ratio](Manual.AspectRatio) during video playback and transparency
effects used on the OSD.

<div class="vspace">

</div>

### <span id="toc3"></span> Audio Renderer

Set the audio renderer (device) to use from the list. It is recommended
to leave this as 'Default', which means it will use whatever the
Windows' default audio renderer is.

<div class="vspace">

</div>

## <span id="toc4"></span> Decoders

These options allow you to set the decoder
([codec](http://en.wikipedia.org/wiki/Codec)) used by NextPVR to play
audio visual content.

<div class="vspace">

</div>

### <span id="toc5"></span> MPEG2 Video

Set the decoder to use for MPEG2 Video playback.

<div class="vspace">

</div>

### <span id="toc6"></span> H.264 Video

Set the decoder to use for H.264 Video playback.

<div class="vspace">

</div>

### <span id="toc7"></span> MPEG1 Audio

Set the decoder to use for MPEG1 Audioplayback.

<div class="vspace">

</div>

### <span id="toc8"></span> AC3 Audio

Set the decoder to use for AC3 Audio playback.

<div class="vspace">

</div>

### <span id="toc9"></span> E-AC3 Audio

Set the decoder to use for E-AC3 Audio playback.

<div class="vspace">

</div>

### <span id="toc10"></span> ACC Audio

Set the decoder to use for ACC Audio playback.

<div class="vspace">

</div>

### <span id="toc11"></span> HE-ACC Audio

Set the decoder to use for HE-ACC Audio playback.

<div class="vspace">

</div>

### <span id="toc12"></span> Only use mapped audio decoders during .ts playback

Enabling this option may help stop stuttering audio caused by multiple
audio decoders/renderers when playing recordings.

<div class="vspace">

</div>

</div>

<span style="font-size:69%">*Page last modified on November 29, 2013, at
01:36 PM*</span>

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

[Wiki Login](Configuration.Decoders?action=login)

[Page History](Configuration.Decoders?action=diff)  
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
