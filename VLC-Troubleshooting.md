If you are using Ubuntu or a similar Linux distribution and video playback doesn't work or crashes when you start then it is likely caused by a faulty plugin cache. To refresh the cache, type the following at the shell:
```
$ sudo /usr/lib/vlc/vlc-cache-gen -f /usr/lib/vlc/plugins/
```

For v3.5 Linux AppImage builds you need to install vlc, current builds use **version 2.2.2**, and set the VLC_PLUGIN_PATH environment variable accordingly, s.t.:
```
export VLC_PLUGIN_PATH=/usr/lib/vlc/plugins/

```

___Note:___ GC v3.6 AppImage includes vlc 3.0.8 to avoid this issues.