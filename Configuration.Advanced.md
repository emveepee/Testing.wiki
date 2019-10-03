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

# Advanced Configuration (config.xml)

<div id="alt-donate-float">

Please support ![NextPVR](pub/skins/npvr/images/logo_small_dark.png
"NextPVR") [![Please support
NextPVR](pub/skins/npvr/images/donate_small.png
"Please support NextPVR")](http://www.nextpvr.com/donate/ "Please support NextPVR")

</div>

</div>

<div id="content" class="wiki-page" role="main">

<div id="wikitext">

NextPVR stores most of its configuration settings in a config.xml file
which can be found in the [data directory](QuickStart.InstalledParts).
Advanced users can open the file in notepad to tweak the configuration,
and to access settings that aren't available from the [Settings
dialog](Configuration.Configuration).

**Incorrectly editing the config.xml file could cause NextPVR to crash
or not even start. Make a backup first, and ensure any changes are made
while NextPVR is not running.**

Below are a number of values that may be useful for some users,
especially those with \* next to their title as these are not
configurable using the [Settings dialog](Configuration.Configuration).

<div class="vspace">

</div>

<div class="tocfloat">

<span id="toc"></span>**On this page...**
([hide](javascript:toggle\('tocid'\);))

  - [Skin](#toc1)
      - [Skin](#toc2)
  - [Version](#toc3)
      - [OnlineVersionCheck](#toc4)
      - [CurrentVersion\*](#toc5)
      - [OnlineVersionCheckURL\*](#toc6)
      - [LastNotifiedVersion\*](#toc7)
      - [LastChecked\*](#toc8)
      - [DaysBetweenChecks\*](#toc9)
  - [General](#toc10)
      - [PvrMode](#toc11)
      - [Language](#toc12)
      - [StartFullscreen](#toc13)
      - [StartOnSecondMonitor](#toc14)
      - [UiResolution](#toc15)
      - [EnableAnimation](#toc16)
      - [ContextMenuOnRightMouseButton](#toc17)
      - [LastXmltvFile\*](#toc18)
      - [SchedulesDirectDays\*](#toc19)
      - [SchedulesDirectUsername](#toc20)
      - [SchedulesDirectPassword](#toc21)
      - [VisibleGuideMinutes](#toc22)
      - [DeleteAdditionalExtensions\*](#toc23)
      - [Zoom](#toc24)
      - [OffsetX](#toc25)
      - [OffsetY](#toc26)
      - [ScanCollectionMS\*](#toc27)
      - [ScheduleWakeups\*](#toc28)
      - [WakeupPreRecordingSeconds\*](#toc29)
      - [LastChannel\*](#toc30)
      - [WaitForVSync](#toc31)
      - [AutoCombineChannels\*](#toc32)
      - [EPGUpdateHour](#toc33)
      - [OldStyleTimeLine\*](#toc34)
      - [AutoShufflePlaylist\*](#toc35)
      - [HDPVRBufferLonger\*](#toc36)
      - [AutoSkip\*](#toc37)
      - [HideRadioInTVGuide](#toc38)
      - [Culture\*](#toc39)
      - [SlideshowDelay\*](#toc40)
      - [ForceMpgGraph\*](#toc41)
      - [LanguagePreference1\*](#toc42)
      - [LanguagePreference2\*](#toc43)
      - [EPGScanSeconds\*](#toc44)
      - [EPGLiveTVUpdates](#toc45)
      - [PreResumeDelay\*](#toc46)
      - [AutoQueueAudioTracks](#toc47)
      - [QueueAudioTracksInsteadOfReplace](#toc48)
      - [LogTranslations\*](#toc49)
      - [ResumeStartupDelay\*](#toc50)
      - [ChannelSelectorPinned\*](#toc51)
      - [ChannelSelectorPos\*](#toc52)
      - [StartupActivity](#toc53)
      - [DumpSchedulesDirectData\*](#toc54)
      - [PreferredMenuStyle](#toc55)
      - [ComskipStartOffset\*](#toc56)
      - [ComskipEndOffset\*](#toc57)
      - [PromptForResumeVideoLibrary](#toc58)
      - [PromptForResumeDVD](#toc59)
      - [ReversePriorityForLiveTV](#toc60)
      - [OSDTimeoutInfo\*](#toc61)
      - [OSDTimeoutInfoOnPause\*](#toc62)
      - [OSDTimeoutStatus\*](#toc63)
      - [OSDTimeoutTimeline\*](#toc64)
      - [HandleMCERemoteEvents](#toc65)
      - [AlwaysShowNowNextDetails\*](#toc66)
  - [ScreenSaver](#toc67)
      - [ActiveScreenSaver](#toc68)
      - [InactivityMinutes](#toc69)
  - [AspectRatio](#toc70)
      - [TVShape](#toc71)
      - [DefaultBehaviour](#toc72)
      - [AspectRatioModes\*](#toc73)
  - [Recording](#toc74)
      - [AllowInProcessRecording\*](#toc75)
      - [ForceRecordingServiceUse\*](#toc76)
      - [ClientMode](#toc77)
      - [ServerName](#toc78)
      - [ServerPort\*](#toc79)
      - [DatabaseShare](#toc80)
      - [AutoCreateFolders\*](#toc81)
      - [NewStyle\*](#toc82)
      - [WhatsNewDays](#toc83)
      - [DefaultView](#toc84)
      - [UseHigherPriority\*](#toc85)
      - [UseRecordingService\*](#toc86)
      - [PrePadding](#toc87)
      - [PostPadding](#toc88)
      - [RecordingDirectory](#toc89)
      - [LiveTVBufferDirectory](#toc90)
      - [AutoRemoveMissingRecordings\*](#toc91)
      - [CheckForRenamedRecordings\*](#toc92)
      - [NoRemoveWhenTreeMissing\*](#toc93)
      - [TimeSlotMinutes\*](#toc94)
      - [ConfirmOnDelete\*](#toc95)
      - [KeepDigitalGraphsContructed](#toc96)
      - [StoreSeparateMetadataXml\*](#toc97)
      - [RecurringMatch](#toc98)
  - [WebServer](#toc99)
      - [Enabled](#toc100)
      - [Port](#toc101)
      - [Username](#toc102)
      - [Password](#toc103)
      - [AllowRemoteTranscode\*](#toc104)
  - [Playback](#toc105)
      - [VolumeControl\*](#toc106)
      - [SkipForwardSeconds\*](#toc107)
      - [SkipBackSeconds\*](#toc108)
      - [SkipFFSeconds\*](#toc109)
      - [SkipRWSeconds\*](#toc110)
      - [PrePlayDelay\*](#toc111)
      - [DVDDrive](#toc112)
      - [DaemonToolsExe](#toc113)
      - [DaemonToolsDrive](#toc114)
      - [DaemonToolsDelay\*](#toc115)
  - [Subtitles](#toc116)
      - [PreferredLanguage\*](#toc117)
  - [MVP](#toc118)
      - [Dongle\*](#toc119)
      - [AutostartServers\*](#toc120)
      - [ShowServerUI\*](#toc121)
      - [TranscodeTsForMVP\*](#toc122)
      - [EnableOSDGraphics](#toc123)
      - [ExtendedLogging\*](#toc124)
      - [StartPortControl\*](#toc125)
      - [StartPortMedia\*](#toc126)
      - [AllowedMediaExtensions\*](#toc127)
      - [MVPSpecificSettings\*](#toc128)
  - [Renderers](#toc129)
      - [VideoRenderer](#toc130)
      - [AudioRenderer](#toc131)
      - [DVDVideoRenderer](#toc132)
      - [DVDAudioRenderer](#toc133)
      - [AlternateOSDForMissingVideo](#toc134)
  - [Decoders](#toc135)
      - [DecoderH264](#toc136)
      - [DecoderMPEG2](#toc137)
      - [OnlyIncludeMappedAudioDecodersForTS](#toc138)
      - [DecoderAC3](#toc139)
      - [DecoderEAC3](#toc140)
      - [DecoderAAC](#toc141)
      - [DecoderHEAAC](#toc142)
      - [DecoderMPEG1Layer2](#toc143)
      - [DVDDecoderMPEG2](#toc144)
      - [DVDDecoderAC3](#toc145)
      - [DVDDecoderMPEG1Layer2\*](#toc146)
  - [MenuLayout](#toc147)
      - [MenuItem\*](#toc148)
  - [PluginSettings](#toc149)
      - [DefaultTVGuide\*](#toc150)
      - [DefaultVideo\*](#toc151)
      - [DefaultMusic\*](#toc152)
      - [DefaultPictures\*](#toc153)
      - [DefaultRadio\*](#toc154)
      - [DefaultRecordings\*](#toc155)
  - [HDPVR](#toc156)
      - [ForceSPDIF\*](#toc157)
      - [HDPVR\*](#toc158)
  - [Analog](#toc159)
      - [Bitrate\*](#toc160)
      - [BitratePeak\*](#toc161)
      - [BitrateMode\*](#toc162)
  - [LibraryDirectories](#toc163)
      - [HideFileExtensions\*](#toc164)
      - [HideDotDot\*](#toc165)
      - [AllowVideoDelete\*](#toc166)
      - [MusicLibrary\*](#toc167)
      - [VideoLibrary\*](#toc168)
      - [PictureLibrary\*](#toc169)

</div>

<div class="vspace">

</div>

## <span id="toc1"></span> Skin

### <span id="toc2"></span> Skin

Refers to the **Active Skin** setting from the [General
Settings](Configuration.General) tab.

<div class="vspace">

</div>

## <span id="toc3"></span> Version

### <span id="toc4"></span> OnlineVersionCheck

Refers to the **Check online for new versions at startup** setting from
the About tab.

<div class="vspace">

</div>

### <span id="toc5"></span> CurrentVersion\*

Stores the current version number of NextPVR. Some plugins may read and
use this value and it should never be changed manually.

Default value (text): `<depends on installed version>`

<div class="vspace">

</div>

### <span id="toc6"></span> OnlineVersionCheckURL\*

Stores the URI of the file holding information that can be used to
determine if a new version is available or not.

Default value (text, uri): `http://www.gbpvr.com/version.xml`

<div class="vspace">

</div>

### <span id="toc7"></span> LastNotifiedVersion\*

TODO:

<div class="vspace">

</div>

### <span id="toc8"></span> LastChecked\*

TBC: *Stores the number of days that have passed since the last check
for an updated version was carried out.*

Default value (integer, number of days): 0

<div class="vspace">

</div>

### <span id="toc9"></span> DaysBetweenChecks\*

Stores the number of days that must pass before another check for an
updated version will be made. TBC: *If set to 0, then a check will be
made every time NextPVR is launched.*

Default value (integer, number of days): 0

<div class="vspace">

</div>

## <span id="toc10"></span> General

### <span id="toc11"></span> PvrMode

Refers to the **UI Mode** setting from the [General
Settings](Configuration.General) tab.

<div class="vspace">

</div>

### <span id="toc12"></span> Language

Refers to the **Language** setting from the [General
Settings](Configuration.General) tab.

<div class="vspace">

</div>

### <span id="toc13"></span> StartFullscreen

Refers to the **Start in fullscreen mode** setting from the [General
Settings](Configuration.General) tab.

<div class="vspace">

</div>

### <span id="toc14"></span> StartOnSecondMonitor

Refers to the **Start on secondary monitor** setting from the [General
Settings](Configuration.General) tab.

<div class="vspace">

</div>

### <span id="toc15"></span> UiResolution

Refers to the **UI Resolution** setting from the [General
Settings](Configuration.General) tab.

<div class="vspace">

</div>

### <span id="toc16"></span> EnableAnimation

Refers to the **Enable Animation** setting from the [General
Settings](Configuration.General) tab.

<div class="vspace">

</div>

### <span id="toc17"></span> ContextMenuOnRightMouseButton

Refers to the **Context Menu on right mouse button** setting from the
[General Settings](Configuration.General) tab.

<div class="vspace">

</div>

### <span id="toc18"></span> LastXmltvFile\*

Stores the path to the last xmltv file that was accessed via the
Settings dialog.

Default value (text, file path): `C:\Temp\TVGUIDE.xml`

<div class="vspace">

</div>

### <span id="toc19"></span> SchedulesDirectDays\*

Stores the number of days worth of guide data that will be retrieved
from the Schedules Direct service.

Default value (integer, number of days): `8`

<div class="vspace">

</div>

### <span id="toc20"></span> SchedulesDirectUsername

Refers to the **Schedules Direct Username** setting visible on the
channel mapping screen.

<div class="vspace">

</div>

### <span id="toc21"></span> SchedulesDirectPassword

Refers to the **Schedules Direct Password** setting visible on the
channel mapping screen.

<div class="vspace">

</div>

### <span id="toc22"></span> VisibleGuideMinutes

Refers to the **TV Guide Minutes** setting from the [General
Settings](Configuration.General) tab.

<div class="vspace">

</div>

### <span id="toc23"></span> DeleteAdditionalExtensions\*

TBC: *Stores a list of file extensions that will be used to determine
what additional files (if any) will be deleted whenever a recording is
removed from disk.*

Default value (text, comma-separated list of extensions):
`srt,txt,log,d2a,edl,csv,bat,wme,vprj,logo.txt,dvbsub,sm`

<div class="vspace">

</div>

### <span id="toc24"></span> Zoom

Refers to the **UI Zoom Percent** setting from the [General
Settings](Configuration.General) tab.

<div class="vspace">

</div>

### <span id="toc25"></span> OffsetX

Refers to the **Offset X** setting from the [General
Settings](Configuration.General) tab.

<div class="vspace">

</div>

### <span id="toc26"></span> OffsetY

Refers to the **Offset Y** setting from the [General
Settings](Configuration.General) tab.

<div class="vspace">

</div>

### <span id="toc27"></span> ScanCollectionMS\*

TODO:

Default value (integer, time in milliseconds): `5000`

<div class="vspace">

</div>

### <span id="toc28"></span> ScheduleWakeups\*

TBC: *If true, NextPVR will request Windows to wake from sleep or
hibernate power states in order to record scheduled EPG events.*

Default value (boolean): `true`

<div class="vspace">

</div>

### <span id="toc29"></span> WakeupPreRecordingSeconds\*

The number of seconds that the system would wake before a recording
happens.

Default value (integer, time in seconds): `90`

<div class="vspace">

</div>

### <span id="toc30"></span> LastChannel\*

Stores the channel number of the last channel viewed using Live TV.

Default value (integer, channel number): 0

<div class="vspace">

</div>

### <span id="toc31"></span> WaitForVSync

Refers to the **Animations wait for VSync** setting from the [General
Settings](Configuration.General) tab.

<div class="vspace">

</div>

### <span id="toc32"></span> AutoCombineChannels\*

TODO:

<div class="vspace">

</div>

### <span id="toc33"></span> EPGUpdateHour

Refers to the **EPG Update Hour** setting from the [General
Settings](Configuration.General) tab.

<div class="vspace">

</div>

### <span id="toc34"></span> OldStyleTimeLine\*

TODO: *Some details in [this
thread](http://forums.gbpvr.com//showthread.php?48212-My-little-list-of-bugs&highlight=OldStyleTimeLine).*

Default value (boolean): `false`

<div class="vspace">

</div>

### <span id="toc35"></span> AutoShufflePlaylist\*

TODO:

<div class="vspace">

</div>

### <span id="toc36"></span> HDPVRBufferLonger\*

TODO:

<div class="vspace">

</div>

### <span id="toc37"></span> AutoSkip\*

TODO:

<div class="vspace">

</div>

### <span id="toc38"></span> HideRadioInTVGuide

Refers to the **Hide DVB/ATSC radio channels in TV Guide** setting from
the [General Settings](Configuration.General) tab.

<div class="vspace">

</div>

### <span id="toc39"></span> Culture\*

TODO:

<div class="vspace">

</div>

### <span id="toc40"></span> SlideshowDelay\*

Stores the time (in milliseconds) that a picture will remain on screen
for before moving on to the next image when viewing an image slideshow.

Default value (integer, time in milliseconds): `5000`

<div class="vspace">

</div>

### <span id="toc41"></span> ForceMpgGraph\*

TBC: *If true, specifies that DirectShow will be used to give a default
graph for .mpg files.*

Default value (boolean): `true`

<div class="vspace">

</div>

### <span id="toc42"></span> LanguagePreference1\*

TODO:

<div class="vspace">

</div>

### <span id="toc43"></span> LanguagePreference2\*

TODO:

<div class="vspace">

</div>

### <span id="toc44"></span> EPGScanSeconds\*

TODO:

<div class="vspace">

</div>

### <span id="toc45"></span> EPGLiveTVUpdates

Refers to the **Update DVB EPG during live tv** setting from the [Misc
Settings](Configuration.Misc) tab.

<div class="vspace">

</div>

### <span id="toc46"></span> PreResumeDelay\*

TODO:

<div class="vspace">

</div>

### <span id="toc47"></span> AutoQueueAudioTracks

Refers to the **Music Library, auto queue all remaining directory
files** setting from the [Misc Settings](Configuration.Misc) tab.

<div class="vspace">

</div>

### <span id="toc48"></span> QueueAudioTracksInsteadOfReplace

Refers to the **Music Library, queue new tracks instead of replace**
setting from the [Misc Settings](Configuration.Misc) tab.

<div class="vspace">

</div>

### <span id="toc49"></span> LogTranslations\*

TODO:

Default value (boolean): `false`

<div class="vspace">

</div>

### <span id="toc50"></span> ResumeStartupDelay\*

TODO:

Default value (integer, time in milliseconds): `0`

<div class="vspace">

</div>

### <span id="toc51"></span> ChannelSelectorPinned\*

TODO:

Default value (boolean): `true`

<div class="vspace">

</div>

### <span id="toc52"></span> ChannelSelectorPos\*

TODO:

<div class="vspace">

</div>

### <span id="toc53"></span> StartupActivity

Refers to the **Default Activity** setting from the [Misc
Settings](Configuration.Misc) tab.

<div class="vspace">

</div>

### <span id="toc54"></span> DumpSchedulesDirectData\*

TODO:

Default value (boolean): `false`

<div class="vspace">

</div>

### <span id="toc55"></span> PreferredMenuStyle

Refers to the **Preferred Style** setting from the [General
Settings](Configuration.General) tab.

<div class="vspace">

</div>

### <span id="toc56"></span> ComskipStartOffset\*

TODO:

<div class="vspace">

</div>

### <span id="toc57"></span> ComskipEndOffset\*

TODO:

<div class="vspace">

</div>

### <span id="toc58"></span> PromptForResumeVideoLibrary

Refers to the **Prompt for Resume in Video Library** setting from the
[Misc2 Settings](Configuration.Misc2) tab.

<div class="vspace">

</div>

### <span id="toc59"></span> PromptForResumeDVD

Refers to the **Prompt for Resume in DVD Playback** setting from the
[Misc2 Settings](Configuration.Misc2) tab.

<div class="vspace">

</div>

### <span id="toc60"></span> ReversePriorityForLiveTV

Refers to the **Use Reverse Priority for Live TV** setting from the
[Devices Settings](Configuration.Devices) tab.

<div class="vspace">

</div>

### <span id="toc61"></span> OSDTimeoutInfo\*

Stores the time (in milliseconds) that the on-screen information popup
will remain visible for.

Default value (integer, time in milliseconds): `4000`

<div class="vspace">

</div>

### <span id="toc62"></span> OSDTimeoutInfoOnPause\*

Stores the time (in milliseconds) that the on-screen information popup
will remain visible for when video playback is paused.

Default value (integer, time in milliseconds): `4000`

<div class="vspace">

</div>

### <span id="toc63"></span> OSDTimeoutStatus\*

TODO:

Default value (integer, time in milliseconds): `4000`

<div class="vspace">

</div>

### <span id="toc64"></span> OSDTimeoutTimeline\*

Stores the time (in milliseconds) that the on-screen timeline bar popup
will remain visible for.

Default value (integer, time in milliseconds): `4000`

<div class="vspace">

</div>

### <span id="toc65"></span> HandleMCERemoteEvents

Refers to the **Handle MCE Remote events** setting from the [Misc2
Settings](Configuration.Misc2) tab.

<div class="vspace">

</div>

### <span id="toc66"></span> AlwaysShowNowNextDetails\*

If true, causes the EPG details for the current programme to appear at
the top of the screen when you quick-browse channels in Live TV with
Up/Down. If false, then the details only appear after pressing Alt+B.

Default value (boolean): `false`

<div class="vspace">

</div>

## <span id="toc67"></span> ScreenSaver

### <span id="toc68"></span> ActiveScreenSaver

Refers to the **Screen Saver** setting from the [Misc
Settings](Configuration.Misc) tab.

<div class="vspace">

</div>

### <span id="toc69"></span> InactivityMinutes

Refers to the **Inactivity Minutes** setting from the [Misc
Settings](Configuration.Misc) tab.

<div class="vspace">

</div>

## <span id="toc70"></span> AspectRatio

### <span id="toc71"></span> TVShape

Refers to the **TV Shape** setting from the [General
Settings](Configuration.General) tab.

<div class="vspace">

</div>

### <span id="toc72"></span> DefaultBehaviour

Refers to the **Default Mode** setting from the [Misc
Settings](Configuration.Misc) tab.

<div class="vspace">

</div>

### <span id="toc73"></span> AspectRatioModes\*

TBC: *For each of the defined aspect ratios (4:3, 16:9, 16:10) there are
a set of modes that define how the image will be manipulated to fit on
screen. Each mode has a name, and a set of four values defined in the
order: top-left-x, top-left-y, bottom-right-x, bottom-right-y. The
values relate to the distance - either positivily or negativily - that
the video should be adjusted in relation to the screen (0=0%, 1=100%).
More needed...*

<div class="vspace">

</div>

## <span id="toc74"></span> Recording

### <span id="toc75"></span> AllowInProcessRecording\*

TODO:

Default value (boolean): `true`

<div class="vspace">

</div>

### <span id="toc76"></span> ForceRecordingServiceUse\*

TODO:

Default value (boolean): `true`

<div class="vspace">

</div>

### <span id="toc77"></span> ClientMode

Refers to the **Act as client PC** setting from the [Devices
Settings](Configuration.Devices) tab.

<div class="vspace">

</div>

### <span id="toc78"></span> ServerName

Refers to the **Server Name** setting from the [Devices
Settings](Configuration.Devices) tab.

<div class="vspace">

</div>

### <span id="toc79"></span> ServerPort\*

Stores the port number that will be used for communication with clients.
This port must be open and accessible and not blocked by any software
firewalls.

Default value (integer, port number): `7969`

<div class="vspace">

</div>

### <span id="toc80"></span> DatabaseShare

Refers to the **Database Share** setting from the [Devices
Settings](Configuration.Devices) tab.

<div class="vspace">

</div>

### <span id="toc81"></span> AutoCreateFolders\*

Determines whether NextPVR will create a folder for each recording group
under the recordings directory.

Default value (boolean): `true`

<div class="vspace">

</div>

### <span id="toc82"></span> NewStyle\*

TODO:

Default value (boolean): `true`

<div class="vspace">

</div>

### <span id="toc83"></span> WhatsNewDays

Refers to the **Whats New Days** setting from the [Recording
Settings](Configuration.Recording) tab.

<div class="vspace">

</div>

### <span id="toc84"></span> DefaultView

Refers to the **Initial Recording List** setting from the [Recording
Settings](Configuration.Recording) tab.

<div class="vspace">

</div>

### <span id="toc85"></span> UseHigherPriority\*

If true, specifies that the background recording service (NRecord.exe)
will run at "Above Normal" priority rather than "Normal".

Default value (boolean): `false`

<div class="vspace">

</div>

### <span id="toc86"></span> UseRecordingService\*

Set whether to use the external NextPVR Recording Service to manage
scheduled recordings and any configured clients. It is recommended to
leave this option ticked as without it, NextPVR will only record TV
shows while it is running. If you are not interested in recording TV
shows, then you might like to un-tick this and also disable the NextPVR
Recording Service to save PC resources.

Default value (boolean): `false`

<div class="vspace">

</div>

### <span id="toc87"></span> PrePadding

Refers to the **Pre-Padding Mins** setting from the [Recording
Settings](Configuration.Recording) tab.

<div class="vspace">

</div>

### <span id="toc88"></span> PostPadding

Refers to the **Post-Padding Mins** setting from the [Recording
Settings](Configuration.Recording) tab.

<div class="vspace">

</div>

### <span id="toc89"></span> RecordingDirectory

Refers to the **Recording Directory** setting from the [Recording
Settings](Configuration.Recording) tab.

<div class="vspace">

</div>

### <span id="toc90"></span> LiveTVBufferDirectory

Stores the path that will be used to buffer the Live TV stream to disk.
Note that NextPVR is always recording, even when just watching Live TV,
which allows for instant pausing or rewinding. Refers to the **Buffer
Directory** in the [Misc Settings](Configuration.Misc) tab.

Default value (text, file path): `C:\Temp\`

<div class="vspace">

</div>

### <span id="toc91"></span> AutoRemoveMissingRecordings\*

If true, specifies that information on recordings should be
automatically removed from the database if the source video files can no
longer be found.

Default value (boolean): `true`

<div class="vspace">

</div>

### <span id="toc92"></span> CheckForRenamedRecordings\*

TODO:

Default value (boolean): `true`

<div class="vspace">

</div>

### <span id="toc93"></span> NoRemoveWhenTreeMissing\*

TODO:

Default value (boolean): `true`

<div class="vspace">

</div>

### <span id="toc94"></span> TimeSlotMinutes\*

TBC: *Stores the timeslot size (in minutes) that the recording engine
uses to determine whether a programme is within allowed limits for a
recurring timeslotted recording. For example, if a recording was
scheduled to take place daily at 5pm, and the timeslot value was set at
90 minutes, then all matching programmes starting between 3.30pm and
6.30pm would be recorded.*

Default value (integer, time in minutes): `90`

<div class="vspace">

</div>

### <span id="toc95"></span> ConfirmOnDelete\*

TODO:

Default value (boolean): `true`

<div class="vspace">

</div>

### <span id="toc96"></span> KeepDigitalGraphsContructed

Refers to the **Keep digital graphs constructed** setting from the [Misc
Settings](Configuration.Misc) tab.

<div class="vspace">

</div>

### <span id="toc97"></span> StoreSeparateMetadataXml\*

If true, metadata about recordings will be stored in a separate file
(alongside the original recording) rather than as an alternative data
stream (ADS) associated with the file itself (which requires an NTFS
filesystem).

Default value (boolean): `false`

<div class="vspace">

</div>

### <span id="toc98"></span> RecurringMatch

Refers to the **Recurring Match** setting from the [Recording
Settings](Configuration.Recording) tab.

<div class="vspace">

</div>

## <span id="toc99"></span> WebServer

### <span id="toc100"></span> Enabled

Refers to the **Enable web server** setting from the [MVP & Web
Settings](Configuration.ClientAndWeb) tab.

<div class="vspace">

</div>

### <span id="toc101"></span> Port

Refers to the **Web server port** setting from the [MVP & Web
Settings](Configuration.ClientAndWeb) tab.

<div class="vspace">

</div>

### <span id="toc102"></span> Username

Refers to the **Username** setting from the [MVP & Web
Settings](Configuration.ClientAndWeb) tab.

<div class="vspace">

</div>

### <span id="toc103"></span> Password

Refers to the **Password** setting from the [MVP & Web
Settings](Configuration.ClientAndWeb) tab.

<div class="vspace">

</div>

### <span id="toc104"></span> AllowRemoteTranscode\*

TODO:

Default value (boolean): `false`

<div class="vspace">

</div>

## <span id="toc105"></span> Playback

### <span id="toc106"></span> VolumeControl\*

TODO:

<div class="vspace">

</div>

### <span id="toc107"></span> SkipForwardSeconds\*

Stores how long (in seconds) a skip forward event (Ctrl+Right Arrow)
will jump through a recording/video.

Default value (integer, time in seconds): `60`

<div class="vspace">

</div>

### <span id="toc108"></span> SkipBackSeconds\*

Stores how long (in seconds) a skip back event (Ctrl+Left Arrow) will
jump through a recording/video.

Default value (integer, time in seconds): `30`

<div class="vspace">

</div>

### <span id="toc109"></span> SkipFFSeconds\*

Stores how long (in seconds) a fast forward event (Ctrl+F) will jump
through a recording/video.

Default value (integer, time in seconds): `10`

<div class="vspace">

</div>

### <span id="toc110"></span> SkipRWSeconds\*

Stores how long (in seconds) a rewind event (Ctrl+F) will jump through a
recording/video.

Default value (integer, time in seconds): `10`

<div class="vspace">

</div>

### <span id="toc111"></span> PrePlayDelay\*

TODO:

Default value (integer, time in milliseonds): `500`

<div class="vspace">

</div>

### <span id="toc112"></span> DVDDrive

Refers to the **Drive** setting from the [DVD
Settings](Configuration.DVD) tab.

<div class="vspace">

</div>

### <span id="toc113"></span> DaemonToolsExe

Refers to the **Daemon Tools .exe** setting from the [DVD
Settings](Configuration.DVD) tab.

<div class="vspace">

</div>

### <span id="toc114"></span> DaemonToolsDrive

Refers to the **Daemon Tools Drive** setting from the [DVD
Settings](Configuration.DVD) tab.

<div class="vspace">

</div>

### <span id="toc115"></span> DaemonToolsDelay\*

Stores how long (in milliseconds) NextPVR will wait between asking
Daemon Tools to mount an ISO and then attempting playback from it.

Default value (integer, time in milliseconds): `3500`

<div class="vspace">

</div>

## <span id="toc116"></span> Subtitles

### <span id="toc117"></span> PreferredLanguage\*

Stores the preferred language to display subtitles in when more than one
locale is available.

Default value (text): `eng`

<div class="vspace">

</div>

## <span id="toc118"></span> MVP

### <span id="toc119"></span> Dongle\*

TODO:

Default value (type): `dongle.bin`

<div class="vspace">

</div>

### <span id="toc120"></span> AutostartServers\*

TODO:

Default value (type): `0`

<div class="vspace">

</div>

### <span id="toc121"></span> ShowServerUI\*

TODO:

Default value (boolean): `false`

<div class="vspace">

</div>

### <span id="toc122"></span> TranscodeTsForMVP\*

TODO:

Default value (boolean): `true`

<div class="vspace">

</div>

### <span id="toc123"></span> EnableOSDGraphics

Refers to the **Enable OSD Graphics** setting from the [MVP & Web
Settings](Configuration.ClientAndWeb) tab.

<div class="vspace">

</div>

### <span id="toc124"></span> ExtendedLogging\*

TODO:

Default value (boolean): `false`

<div class="vspace">

</div>

### <span id="toc125"></span> StartPortControl\*

TODO:

Default value (integer, port number): `5906`

<div class="vspace">

</div>

### <span id="toc126"></span> StartPortMedia\*

TODO:

Default value (integer, port number): `8337`

<div class="vspace">

</div>

### <span id="toc127"></span> AllowedMediaExtensions\*

TODO:

Default value (text, regex):
`^.+\.(mpeg|mpg|m2v|avi|mp4|mov|m2ts|wmv|iso|rm|dvr-ms|ts|mkv|vob|divx|flvm4v|wtv|mp3|ogg|m3u|wma|aac|wav|m4a|fla|flac)$`

<div class="vspace">

</div>

### <span id="toc128"></span> MVPSpecificSettings\*

TODO:

<div class="vspace">

</div>

## <span id="toc129"></span> Renderers

### <span id="toc130"></span> VideoRenderer

Refers to the **Video Renderer** setting from the [Decoders
Settings](Configuration.Decoders) tab.

<div class="vspace">

</div>

### <span id="toc131"></span> AudioRenderer

Refers to the **Audio Renderer** setting from the [Decoders
Settings](Configuration.Decoders) tab.

<div class="vspace">

</div>

### <span id="toc132"></span> DVDVideoRenderer

Refers to the **Video Renderer** setting from the [DVD
Settings](Configuration.DVD) tab.

<div class="vspace">

</div>

### <span id="toc133"></span> DVDAudioRenderer

Refers to the **Audio Renderer** setting from the [DVD
Settings](Configuration.DVD) tab.

<div class="vspace">

</div>

### <span id="toc134"></span> AlternateOSDForMissingVideo

Refers to the **Use alternate OSD with missing video** setting from the
[Misc2](Configuration.Misc2) tab.

<div class="vspace">

</div>

## <span id="toc135"></span> Decoders

### <span id="toc136"></span> DecoderH264

Refers to the **H.264 Video** setting from the [Decoders
Settings](Configuration.Decoders) tab.

<div class="vspace">

</div>

### <span id="toc137"></span> DecoderMPEG2

Refers to the **MPEG2 Video** setting from the [Decoders
Settings](Configuration.Decoders) tab.

<div class="vspace">

</div>

### <span id="toc138"></span> OnlyIncludeMappedAudioDecodersForTS

Refers to the **Only use mapped audio decoders during .ts playback**
setting from the [Decoders Settings](Configuration.Decoders) tab.

<div class="vspace">

</div>

### <span id="toc139"></span> DecoderAC3

Refers to the **AC3 Audio** setting from the [Decoders
Settings](Configuration.Decoders) tab.

<div class="vspace">

</div>

### <span id="toc140"></span> DecoderEAC3

Refers to the **E-AC3 Audio** setting from the [Decoders
Settings](Configuration.Decoders) tab.

<div class="vspace">

</div>

### <span id="toc141"></span> DecoderAAC

Refers to the **AAC Audio** setting from the [Decoders
Settings](Configuration.Decoders) tab.

<div class="vspace">

</div>

### <span id="toc142"></span> DecoderHEAAC

Refers to the **HE-AAC Audio** setting from the [Decoders
Settings](Configuration.Decoders) tab.

<div class="vspace">

</div>

### <span id="toc143"></span> DecoderMPEG1Layer2

Refers to the **MPEG1 Audio** setting from the [Decoders
Settings](Configuration.Decoders) tab.

<div class="vspace">

</div>

### <span id="toc144"></span> DVDDecoderMPEG2

Refers to the **MPEG2 Video** setting from the [DVD
Settings](Configuration.DVD) tab.

<div class="vspace">

</div>

### <span id="toc145"></span> DVDDecoderAC3

Refers to the **AC3 Audio** setting from the [DVD
Settings](Configuration.DVD) tab.

<div class="vspace">

</div>

### <span id="toc146"></span> DVDDecoderMPEG1Layer2\*

Stores the name of the DirectShow filter that will be used to process
MP2 audio on DVDs.

Default value (text, filter name): `Microsoft DTV-DVD Audio Decoder`

<span id="MenuLayout"></span>

## <span id="toc147"></span> MenuLayout

### <span id="toc148"></span> MenuItem\*

Stores the set of top-level menu options that will be displayed by
NextPVR . Each item is defined using an `MenuItem` element, with the
`enabled` attribute defining whether the item should be shown or not.
The order of the elements in config.xml dictates the order that the
items will appear once onscreen (either left-to-right or top-to-bottom,
depending on the active skin).

<div class="vspace">

</div>

## <span id="toc149"></span> PluginSettings

### <span id="toc150"></span> DefaultTVGuide\*

Stores the name of the plugin that should be activated when the keyboard
(or remote) shortcut is selected for "TV Guide" (F1 by default).

Default value (string, plugin name):

<div class="vspace">

</div>

### <span id="toc151"></span> DefaultVideo\*

Stores the name of the plugin that should be activated when the keyboard
(or remote) shortcut is selected for "Videos" (F3 by default).

Default value (string, plugin name):

<div class="vspace">

</div>

### <span id="toc152"></span> DefaultMusic\*

Stores the name of the plugin that should be activated when the keyboard
(or remote) shortcut is selected for "Music" (F4 by default).

Default value (string, plugin name):

<div class="vspace">

</div>

### <span id="toc153"></span> DefaultPictures\*

Stores the name of the plugin that should be activated when the keyboard
(or remote) shortcut is selected for "Pictures" (F5 by default).

Default value (string, plugin name):

<div class="vspace">

</div>

### <span id="toc154"></span> DefaultRadio\*

Stores the name of the plugin that should be activated when the keyboard
(or remote) shortcut is selected for "Radio" (F6 by default).

Default value (string, plugin name):

<div class="vspace">

</div>

### <span id="toc155"></span> DefaultRecordings\*

Stores the name of the plugin that should be activated when the keyboard
(or remote) shortcut is selected for "Recordings" (F8 by default).

Default value (string, plugin name):

<div class="vspace">

</div>

## <span id="toc156"></span> HDPVR

### <span id="toc157"></span> ForceSPDIF\*

TODO:

Default value (boolean): `false`

<div class="vspace">

</div>

### <span id="toc158"></span> HDPVR\*

Stores the encoder quality settings to be used when recording content
via a Hauppauge HD-PVR. For each resolution (SD, 720p, or 1080i), three
settings are available:

TODO:

<div class="vspace">

</div>

## <span id="toc159"></span> Analog

### <span id="toc160"></span> Bitrate\*

TODO:

<div class="vspace">

</div>

### <span id="toc161"></span> BitratePeak\*

TODO:

<div class="vspace">

</div>

### <span id="toc162"></span> BitrateMode\*

TODO:

<div class="vspace">

</div>

## <span id="toc163"></span> LibraryDirectories

### <span id="toc164"></span> HideFileExtensions\*

If true, specifies that the extensions on files should be hidden when
displaying file names in NextPVR .

Default value (boolean): `false`

<div class="vspace">

</div>

### <span id="toc165"></span> HideDotDot\*

If true, hides the up-one-level "\[..\]" entries in the library screens.

Default value (boolean): `false`

<div class="vspace">

</div>

### <span id="toc166"></span> AllowVideoDelete\*

If true, NextPVR will show the option in the Video Library's menu bar
that enables deletion of video files.

Default value (boolean): `true`

<div class="vspace">

</div>

### <span id="toc167"></span> MusicLibrary\*

Stores a list of file extensions that identify music files to NextPVR .
A file must have one of these extensions to be displayed while browsing
music directories. The **Directory** entry refers to the **Music
Folders** setting from the [Media Folders
Settings](Configuration.MediaFolders) tab.

Default value (text, regex):
`^.+\.(mp3|ogg|m3u|wma|aac|wav|m4a|fla|flac)$`

<div class="vspace">

</div>

### <span id="toc168"></span> VideoLibrary\*

Stores a list of file extensions that identify video files to NextPVR .
A file must have one of these extensions to be displayed while browsing
video directories. The **Directory** entry refers to the **Video
Folders** setting from the [Media Folders
Settings](Configuration.MediaFolders) tab.

Default value (text, regex):
`^.+\.(mpeg|mpg|m2v|avi|ty|avs|ogm|mp4|mov|m2ts|wmv|cdg|iso|rm|dvr-ms|ts|mkv|vob|divx|flv|ratDVD|m4v|3gp|rmvb|wtv)$`

<div class="vspace">

</div>

### <span id="toc169"></span> PictureLibrary\*

Stores a list of file extensions that identify picture/image files to
NextPVR . A file must have one of these extensions to be displayed while
browsing music directories. The **Directory** entry refers to the
**Picture Folders** setting from the [Media Folders
Settings](Configuration.MediaFolders) tab.

Default value (text, regex): `^.+\.(bmp|jpg|png|tiff|tif)$`

</div>

<span style="font-size:69%">*Page last modified on October 29, 2013, at
01:29 PM*</span>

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

[Wiki Login](Configuration.Advanced?action=login)

[Page History](Configuration.Advanced?action=diff)  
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
