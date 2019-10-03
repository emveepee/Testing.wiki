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

# Sub Menu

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

![](Plugin.SubMenu?action=download&upname=SubMenu.jpg)

</div>

SubMenu is a main menu replacement plugin. It provides most of the
functionality from the original NPVR menu system, and adds:

<div class="vspace">

</div>

  - the ability to group items into sub menus
  - the ability to give any menu item a custom name
  - the ability to use custom background images for each menu entry

Please note that it currently only supports the horizontal menu type.

<div class="vspace">

</div>

## Downloading and Installing

Download:
[SubMenu.zip](Plugin.SubMenu?action=downloadman&upname=SubMenu.zip) (35
KB, 1368 downloads)

To install, simply extract the zip's contents into NextPVR's [Data
Directory](QuickStart.InstalledParts#datadirectory).

(For NPVR 2.6, you must use
[SubMenu-NPVR2.zip](Plugin.SubMenu?action=downloadman&upname=SubMenu-NPVR2.zip)
instead)

<div class="vspace">

</div>

### Activation

To become the active menu, SubMenu attempts to perform the following
operations when you enable it. Firstly, it renames Horizontal.xml and
Vertical.xml (both found in Skin\\\<SkinName\>\\Menu\\) to
Horizonal.submenu and Vertical.submenu. It then adds
\<MenuType\>SubMenu\</MenuType\> to Skin\\\<SkinName\>\\Global.xml.

<div class="vspace">

</div>

## Configuration

<div>

![](Plugin.SubMenu?action=download&upname=SubMenu-Configuration.png)

</div>

### Menu Entries

Upon first run the plugin will duplicate your existing main menu
settings from **config.xml**, writing them to
\<PluginSettings\>\<SubMenu\> (in its own style). You can then edit to
get the menu structure you want. For example:

<div class="vspace">

</div>

``` 
  <SubMenu>
    <MenuLayout>
      <MenuItem enabled="true" displayName="EPG">TV Guide</MenuItem>
      <MenuItem enabled="true" displayName="Live TV">Live TV</MenuItem>
      <Menu name="Other">
        <MenuItem enabled="true" displayName="Music">Music</MenuItem>
        <MenuItem enabled="true" displayName="Videos">Videos</MenuItem>
        <Menu name="More">
          <MenuItem enabled="true" displayName="DVD">DVD</MenuItem>
        </Menu>
        <MenuItem enabled="true" displayName="Pictures">Pictures</MenuItem>
      </Menu>
      <MenuItem enabled="true" displayName="Custom" exe="C:\runme.exe" args="-args">Custom</MenuItem>
    </MenuLayout>
  </SubMenu>
```

Rename a plugin using the "displayName" attribute, but make sure the
element text itself has the correct name (as in the TV Guide example
above).

If you want to include a "Back" menu item to allow you to select/click a
button to move up a menu level, then simply include the following type
of entry:

<div class="vspace">

</div>

``` 
  <Menu name="MySubMenu">
    <MenuItem enabled="true" displayName="Back">Back</MenuItem>
  </Menu>
```

Newly installed plugins will be detected and added to the root menu
automatically. You can then edit the config file to rename, move, or
disable their entry.

<div class="vspace">

</div>

### Custom Images

<div>

![](Plugin.SubMenu?action=download&upname=SubMenu-Custom1.jpg)
![](Plugin.SubMenu?action=download&upname=SubMenu-Custom2.jpg)

</div>

SubMenu will look for background JPEG images in its SubMenu skin folder
(eg Skin\\Default\\SubMenu). Any images must be given the same name as
the actual MenuItem entries rather than their custom names. For example,
"Live TV.jpg" or "Videos.jpg".

You can download a set of background images created by
[Mattyb3806](http://forums.gbpvr.com/member.php?16958-Mattyb3806):
[SubMenu-Backgrounds1.zip](Plugin.SubMenu?action=downloadman&upname=SubMenu-Backgrounds1.zip)
(4.98 MB, 242 downloads)

<div class="vspace">

</div>

## Un-installation

To uninstall the plugin, first disable it by using NPVR Settings. You
can then remove the Plugins\\SubMenu and Skin\\Default\\SubMenu folders.
If you want to fully remove all traces of the plugin, then you can also
delete the entries it will have added to **config.xml**, under the
section \<PluginSettings\>\<SubMenu\>.

<div class="vspace">

</div>

## Support

For help, discussion, or reporting any issues with this plugin, please
use the [3rd Party
Plugins](http://forums.gbpvr.com/forumdisplay.php?51-Add-ons-3rd-party-plugins-utilities-and-skins)
area of the NextPVR forum.

<div class="vspace">

</div>

## Source Code

SubMenu was developed from the code in **AeonLike.cs**, originally
released by [sub](http://forums.gbpvr.com//member.php?1-sub) in [this
thread](http://forums.gbpvr.com//showthread.php?47501-Main-menu-plugin-how).
The source code for SubMenu is available on request by sending a PM to
[imilne](http://forums.gbpvr.com//member.php?17405-imilne).

<div class="vspace">

</div>

## Author(s)

Developed by [imilne](http://forums.gbpvr.com//member.php?17405-imilne),
from code originally made available by
[sub](http://forums.gbpvr.com//member.php?1-sub)

<div class="vspace">

</div>

## History

2013-10-11 : v3.13.10.11

  - Updated for NextPVR 3 (and .NET 4) compatibility

2012-01-23 : v2.12.01.23

  - Added support for automatically adding new plugins to the menu
  - Menu entries can now be disabled by setting their 'enabled'
    attribute to false
  - The log level can now be set using the Settings dialog

2012-01-14 : v2.12.01.14

  - The plugin now shows a popup message when running a custom task

2011-08-27 : v2.11.08.27

  - Added support for the new CutAway element if defined in the skin
    file(s)

2011-08-17 : v2.11.08.17

  - Made some changes to the activation process so it doesn't fail after
    an NPVR upgrade

2011-03-20 : v2.11.03.20

  - Various changes to make the plugin compatible with NPVR 2.0.3
  - The plugin can now be enabled or disabled using NPVR Settings
  - Added support for custom background images

2010-12-05 : v0.10.12.05

  - Added the ability to include "Back" menu items to aid navigation

2010-11-29 : v0.10.11.29

  - Initial public release

<div class="vspace">

</div>

-----

Category:[Plugin](Category.Plugin)

</div>

<span style="font-size:69%">*Page last modified on October 11, 2013, at
08:43 AM*</span>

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

<div class="fpltemplate">

  - [AudioAdjust](Plugin.AudioAdjust)
  - [AutoRefresh](Plugin.AutoRefresh)
  - [BlurayPlayer](Plugin.BlurayPlayer)
  - [Files](Plugin.Files)
  - [Movies](Plugin.Movies)
  - [MovieTrailers](Plugin.MovieTrailers)
  - [MusicBox4](Plugin.MusicBox4)
  - [MusicMonkey](Plugin.MusicMonkey)
  - [NetworkRecorder](Plugin.NetworkRecorder)
  - [PhotoFilter](Plugin.PhotoFilter)
  - [Programs](Plugin.Programs)
  - [ReClockOrNot](Plugin.ReClockOrNot)
  - [RSSReader](Plugin.RSSReader)
  - [SearchLite](Plugin.SearchLite)
  - [SSPlus](Plugin.SSPlus)
  - [SubMenu](Plugin.SubMenu)
  - [System](Plugin.System)
  - [TVListings](Plugin.TVListings)
  - [Universe](Plugin.Universe)
  - [VolumeOSD](Plugin.VolumeOSD)
  - [Weather](Plugin.Weather)
  - [WebRadio](Plugin.WebRadio)
  - [YouTube](Plugin.YouTube)

</div>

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

[Wiki Login](Plugin.SubMenu?action=login)

[Page History](Plugin.SubMenu?action=diff)  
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
