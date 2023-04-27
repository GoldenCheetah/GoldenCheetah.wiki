This has been reported to happen on some Linux systems , likely on [cache refresh](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_General_UI-Layout-and-terminology#cache-refresh-progress-bar), if you are using the Gnome desktop environment a workaround is to set the timeout for mutter either to 0 or to a higher value (default is 5000ms):

`$ gsettings set org.gnome.mutter check-alive-timeout 0`

This is the description what that value is doing: 
Timeout for check-alive ping: Number of milliseconds a client has to respond to a ping request in 
order to not be detected as frozen. Using 0 will disable the alive check completely. 