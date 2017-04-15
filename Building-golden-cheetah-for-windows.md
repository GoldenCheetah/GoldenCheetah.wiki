See:

https://github.com/GoldenCheetah/GoldenCheetah/blob/master/INSTALL-WIN32

---

Those instructions are pretty old, and don't really work anymore... 

Here are some scrappy notes from getting a build together on Windows 10, with VS2015 already installed - cribbed from the appveyor configuration:

[Joern](https://github.com/Joern-R) has pulled together dependencies that make building on windows a lot easier...

To build with Microsoft Visual Studio 2015 Community Edition, you need:

  * [MS VS2015 Community Edition](https://www.visualstudio.com/vs/community/) - make sure you install the *C++* components...

  * [`QT 5.8.0 MSVC2015`](http://www.google.com/url?q=http%3A%2F%2Fdownload.qt.io%2Fofficial_releases%2Fqt%2F5.8%2F5.8.0%2Fqt-opensource-windows-x86-msvc2015_64-5.8.0.exe&sa=D&sntz=1&usg=AFQjCNHhBdD4TV2O12_66FQoEl6x3oA2iQ) (this is a 1GB download)
  * [Joern's compiled dependency bundle](https://github.com/Joern-R/gc-ci-libs/releases/) - extract this to `C:\libs` (or edit the paths in `gcconfig64-Release.appveyor.pri` if you know what you're doing)
  * you probably want some kind of Git Client - Visual Studio can do; git comes in a Windows flavour; and there's plenty of GUIs for git too 
  * clone your fork into a path with no spaces (I used `C:\development\github\goldencheetah`)

Once you've got all this setup (you will have time to do at least a 60 minute workout whilst everything's downloading and installing), open a command prompt, and change to the directory where you cloned GC to...

Run the following commands:

  * `copy qwt\qwtconfig.pri.in qwt\qwtconfig.pri`
  * `copy c:\libs\gcconfig64-Release.appveyor.pri src\gcconfig.pri` (you will need to change the path if you extracted Joern's dependencies somewhere else)

In the folder where you installed `QT`, there's a folder called `5.8` with a subfolder called `msvc2015_64`. If you're sane, this will be something like `C:\qt\5.8\msvc2015_64`. If not, find the path and copy it to the clipboard, and use that in the instruction below:

  * `set QTDIR=C:\Qt\5.8\msvc2015_64`
  * `set PATH=%QTDIR%\bin;%PATH%`
  * `CALL "C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\vcvarsall.bat" amd64`

Then you're ready to start the build...

  * `qmake.exe build.pro -r -spec win32-msvc2015`
  * `nmake`

The build will take a *long* time (it took nearly an hour on my i7 with SSD), so jump on the turbo and do a ride...

Most of the required DLLs are in the dependency file (search is your friend), but, at the time of writing libvlc.dll 2.2.1 and libvlccore.dll 2.2.1 need to be downloaded from the vlc site as part of the [vlc 2.2.1 binary download](http://mirror.lchost.net/videolan/vlc/2.2.1/win64/vlc-2.2.1-win64.zip)

Qt comes with a tool for Windows which can do the dll search&copy work (http://doc.qt.io/qt-5/windows-deployment.html). 

For a development (and maybe debugging?) [QTCreator seems to work best](https://groups.google.com/forum/#!topic/golden-cheetah-developers/m97IfBQR-8o) (it's part of the QT download), and the JOM tool makes compilation a lot quicker too.