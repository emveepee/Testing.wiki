#Linux manual installation

**Requirements**

The latest version can be downloaded from: http://nextpvr.com/stable/linux/NPVR.zip

NextPVR needs a current .NET Core 3.1 runtime installation: https://dotnet.microsoft.com/download/dotnet-core/3.1

The *ASP.NET Core Runtime* and *.NET Core Runtime* are both required. See the [overview](https://docs.microsoft.com/en-us/dotnet/core/install/linux) for listed distributions or use the [manual install](https://docs.microsoft.com/en-us/dotnet/core/install/linux-alpine#manual-install).

Other required packages may include:

* dtv-scan-tables
    * [linuxtv.org:](https://linuxtv.org/wiki/index.php/Dtv-scan-tables)
    * [Arch Linux AUR:](https://aur.archlinux.org/packages/dtv-scan-tables-git/)
* libc6 / libc6-dev / glibc
* libgdiplus
* mediainfo
* ffmpeg

These may also help for general device and media testing:

* dvb-tools / v4l-utils
* libdvbv5-0

**Manual Installation Process**

Extract NPVR.zip to a directory like */home/user/NPVR* where *user* is the desired local account.

Go into the install directory and fix ownership of NPVR's *DeviceHostLinux* files:

```
> cd NPVR; find . -name DeviceHostLinux -exec chmod 755 {} \;
```

**Start the NextPVR server** (this assumes the dotnet exports were done)

```
> cd ~/NPVR; dotnet ./NextPVRServer.dll

```

***Where is the User Data folder***

```
/home/user/.NPVR-data
```


**Run NPVR from an alias** (in this example, the dotnet export is only done per session)

With NPVR and dotnet installed under the user account, use this alias (e.g. in ~/.bashrc):

```
alias NPVR='cd ~/NPVR;DOTNET_ROOT=~/dotnet ~/dotnet/dotnet ./NextPVRServer.dll;cd `echo $OLDPWD`'
```

### Known Issues

* To use an older legacy HDHomeRun on Linux, [hdhomerun-config](https://info.hdhomerun.com/info/hdhomerun_config) is also needed.  E.g. `sudo apt install hdhomerun-config`
* dtv-scan-tables is needed for scanning; also ensure NextPVRServer is being invoked from inside the NPVR directory
