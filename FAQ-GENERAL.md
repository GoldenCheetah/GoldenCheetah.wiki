## GENERAL

### What is GoldenCheetah?

GoldenCheetah is primarily a program for cyclists that own a power meter. It allows them to
record, track and review their performance against recorded data. It also allows you to ride
your turbo and collect data as you ride.

If you do not have a power meter then some of the functionality will not be of use to you
as a cyclist. But you can still record and track progress. We support HR based TRIMP metrics
for a HR based PMC for example.

### How can I get help about GoldenCheetah usage?

Available Help resources are explained in [Help Menu](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Menu-Bar_Help)


### How to search the wiki and source code?

Simple search on the GoldenCheetah GitHub repository is as easy as: write the search terms in search box at the top, hit Enter and select the section you are interested in:

![GitHub Repository Search](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/300960f2349cb321ad27746a56c5acf8d9f3331c/doc/wiki/GitHubRepositorySearch.png)

* Wikis (selected above) is useful when you are looking for documentation and FAQs
* Issues is useful when you think you found an unreported issue or you want to check a new feature or pending issue status
* Code is useful if you like to search the source code to see how some feature was implemented, etc.
* Commits is more technical and refers to changes in code
* Discussions are threads like Users forum, but in GitHub
* Packages are not being used in GC.

If you want to use advanced search facilities you can check the GitHub documentation ([https://docs.github.com/en/search-github](https://docs.github.com/en/search-github)).

Last but not least: please do a little search before asking in the forums, discussions, issues, etc.


### What is a good book or resource on training with power?

Unquestionably the bible for working with a power meter is Training and Racing with a Power
Meter by Hunter Allan and Andy Coggan. Make sure you look at the 2nd edition since it is
revised quite dramatically. Whilst it is heavily  biased towards WKO+ as a software package
most of the functions of note are also available in GoldenCheetah.


### Where can I download the installer for GoldenCheetah ?

Stable releases are available from <http://www.goldencheetah.org> whilst the latest and greatest
code build is available from <https://github.com/GoldenCheetah/GoldenCheetah/releases>. Development builds are for the
brave, since they may contain bugs. In reality the development builds are a changing feast
and often contain latest fixes too.

___Note for Linux users:___ you may find GoldenCheetah in the application center of your Linux distribution, even when it may be convenient to install those versions please beware they may be outdated or lack some features s.t. the ability to connect to online services like Strava or Withings. If you want to use a feature complete updated GoldenCheetah on x64/amd64 machines, please download one of our official builds from the sites above. See below for supported distributions.


### For which operating systems are binary distributions available?

We generate binary distributions for Windows, macOS and Linux on x64/amd64 architectures and macOS binaries on Apple Silicon (ARM64).

* Release v3.8 and latest Windows binaries are targeted for Windows 10 64bit, they also run on Windows 11 64bit.
* Release v3.8 and latest x64 macOS binaries are generated on macOS 12.7 and intended to be used in that version and newer ones, macOS arm64 binaries are generated on macOS 26.6.2 and intended to be used in Apple Silicon Macs.
* Release v3.8 and latest Linux builds are generated on Ubuntu 22.04 in a distribution neutral binary format (see [https://appimage.org/](https://appimage.org/)) which works in most modern Linux distributions, and it is currently being used on Ubuntu 22.04 or newer and derivatives s.t. pOP!_os and Mint, Debian Buster and Sid, Arch Linux and Manjaro derivatives, Gentoo, OpenSUSE and Fedora.

___Note for ARM users:___ if you want a native version for an ARM based computer using any of the above Operating Systems, you can build from source as explained in the INSTALL documents on the GitHub repository, currently we don't have the resources to build and distribute them.

### How do I install the binary distribution on my system?

**Windows installation notes:**
1. Run the installer, but do not install to the same folder as an existing install
1. install the vc++ redistributable
1. reboot before running
All 3 steps are required.

**MacOS installation notes:**
1. Open the DMG and drag-n-drop where you would like to install, likely Applications folder
1. [Authorize GoldenCheetah to run](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unidentified-developer-mh40616/mac)
1. Don't run directly from the DMG.

**Linux installation notes:**
1. Make it executable: `$ chmod a+x GoldenCheetah_v3.6_x64.AppImage`
1. and run: `$ ./GoldenCheetah_v3.6_x64.AppImage`
1. Don't use the version from your distro applications store, it is likely outdated or incomplete.

Note: you need libfuse2 or libfuse3 in your system for the above method to work, otherwise you can self-extract to the current directory: `$ ./GoldenCheetah_v3.6_x64.AppImage --appimage-extract` and run from there: `$ squashfs-root/AppRun`

### Where can I get the source code?

The GoldenCheetah source code is hosted on github and can be cloned using the following url;
        git://github.com/GoldenCheetah/GoldenCheetah.git

### I am a triathlete. Is GoldenCheetah appropriate for me?

While the majority of features in GoldenCheetah are cycling-related, since v3.2, the application has support for tracking running and swimming performance: Pace Zones, aerobic decoupling, GOVSS, SwimScore, xPace, etc. See the [FAQ on Running & Swimming](https://github.com/GoldenCheetah/GoldenCheetah/wiki/FAQ-RUNNING-&-SWIMMING)


### Is there a mailing list?

The mailing list for GoldenCheetah users is maintained via Google Groups at
<http://groups.google.com/forum/?fromgroups=#forum/golden-cheetah-users> the first post you
make is moderated and may take a while to appear. Once your first post is made you can
make future posts without moderation.


### How do I report a bug or request a new feature?

We use Github issues to record confirmed bugs and previously discussed feature requests. You will need to create an
account on github and then post a new request or bug at
<http://www.github.com/GoldenCheetah/GoldenCheetah/issues>.

We have a [users forum](https://groups.google.com/g/golden-cheetah-users) and a [developers forum](https://groups.google.com/g/golden-cheetah-developers) on Google Groups for technical support, feedback and questions. If a feature doesn’t seem to work according to your expectations, or you have problems specific to your system, devices or configuration, please be sure you are using the latest build, read the documentation and discuss in the corresponding forum, a GitHub issue can be created later, when/if bugs are confirmed.


### How can I contribute?

Patches are most welcome via the mailing list or a pull request in github. Of equal
importance is the timely reporting of bugs and help in testing fixes. We also desperately
need volunteers to translate into non-English languages and help with writing documentation
including the maintenance of this FAQ.

If you want to help, please see the [contributing guidelines](https://github.com/GoldenCheetah/GoldenCheetah/blob/master/CONTRIBUTING.md).



### Can I donate to the project?

We are a free software project. Free as in freedom. Our software is developed by a community.
We do not have any facility to collect funding or spend it! We would rather you spread the word if you
think our software is good, and maybe help out with documentation, tutorials or
translations if you can.

### Can I use GoldenCheetah Train on a Raspberry-Pi?

There are no official binaries for it and no core team developer is working on this platform, notwithstanding enthusiastic users have successfully build GoldenCheetah on some versions for dedicated trainer user, and contributed their experiences in [Building GoldenCheetah on Raspberry-Pi](https://github.com/GoldenCheetah/GoldenCheetah/wiki/Building-Golden-Cheetah-on-Raspberry-Pi), feel free to use that document, discuss at the forum, and contribute to keep it updated.