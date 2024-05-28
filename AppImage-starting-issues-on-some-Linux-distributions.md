AppImage binary format is intended to be distribution neutral and to work on a wide range of versions, for that purpose GoldenCheetah AppImages are generated on the oldest still supported Ubuntu version at the time of development and release (16.04 for v3.5, 18.04 for v3.6 and 20.04 for v3.7).

You need libfuse2 in your system to use AppImages, otherwise you can self-extract to the current directory, and run from there:
```
$ ./GoldenCheetah_v3.6_x64.AppImage --appimage-extract
$ squashfs-root/AppRun
```

Additionally you can experiment library issues on the newest versions, especially in rolling-release distributions like Arch and its derivatives. These are currently known issues and their fixes:

### Error 1
`$ ./GoldenCheetah_v3.6_x64.AppImage qt.qpa.plugin: Could not find the Qt platform plugin "wayland" in "" This application failed to start because no Qt platform plugin could be initialized. Reinstalling the application may fix this problem. Available platform plugins are: xcb.`

**Fix**
```
$ export QT_QPA_PLATFORM="wayland;xcb"
$ ./GoldenCheetah_v3.6_x64.AppImage
```

### Error 2
`$ ./GoldenCheetah_v3.7-DEV_x64.AppImage /tmp/.mount_GoldenTqPLAR/GoldenCheetah: symbol lookup error: /usr/lib/libtiff.so.6: undefined symbol: jpeg12_write_raw_data, version LIBJPEG_8.0`

**Fix**
```
$ LD_PRELOAD=/usr/lib/libjpeg.so.8
$ ./GoldenCheetah_v3.7-DEV_x64.AppImage
```

Other issues usually can be diagnosed and fixed by experienced Linux users extracting the AppImage to the squash-root folder on a local file system running it with `—AppImage-extract` parameter. Search the users forum and ask there if you need help but, please, don’t open GitHub issues for this.