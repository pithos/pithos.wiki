Pithos has several Plugins that can be used to enable the following optional features.
- Journald Logging
- Last.fm intergration
- Mediakey Binding
- Full MPRIS version 2.2 support
- Tray/indicator icon
- Desktop Notifications
- Screensaver Pause
- 10 Band Equalizer
- Auto Volume Normalization
- Inhibit Screensaver 

<i>Please note that some plugin require external dependencies to function.</i> 

## Journald Logging
- <b>Dependencies:</b> systemd and the systemd python bindings.
- <b>Default:</b> Enabled, verbose logging level.

The Journald Logging plugin allows you to set the systemd logging level of Pithos from warning, the lowest level to debug, the highest level or optionally disable systemd logging all together.

## Lastfm
- <b>Dependencies:</b> pylast(python3 version).
- <b>Default:</b> disabled.

The Lastfm plugin allows you to scrobble songs and update the Now Playing on your Last.fm account. It must be activated with Last.fm.

 ## Mediakeys
- <b>Dependencies:</b> None on desktops that support DBus mediakey binding, otherwise keybinder3.
- <b>Default:</b> enabled.

The Mediakeys plugin allows Pithos to bind to the mediakeys.

 ## Mpris
- <b>Dependencies:</b> None, although it's of no use if your Desktop Environment does not have some form of MPRIS support.
- <b>Default:</b> enabled.

Pithos implements the full MPRIS version 2.2 specification it can be used to externally control Pithos.

see [DBus Interfaces](https://github.com/pithos/pithos/wiki/DBus-Interfaces)

 ## Notification Icon
- <b>Dependencies:</b> None, or optionally appindicator3 for appindicator support.
- <b>Default:</b> disabled.

A tray icon useful for hiding Pithos and controlling it in the absence of MPRIS support.

 ## Notify
- <b>Dependencies:</b> A desktop notification system.
- <b>Default:</b> disabled.

Native desktop notifications with player controls on notification systems that support them on song changes.

 ## Screensaver Pause
- <b>Dependencies:</b> None.
- <b>Default:</b> enabled.

Pauses playback when the screensaver is enabled and resumes it when the screensaver is disabled.

 ## 10 Band Equalizer
- <b>Dependencies:</b> None.
- <b>Default:</b> disbled.

A 10 band graphic audio equalizer.

 ## Auto Volume Normalization
- <b>Dependencies:</b> None.
- <b>Default:</b> disbled.

ReplayGain like volume normalization that evens out the apparent volume between songs.

 ## Inhibit Screensaver
- <b>Dependencies:</b> None.
- <b>Default:</b> disbled.

Inhibits the session from going idle while Pithos is playing.

## For developers 
TODO: Plugin API

Plugins are very easy to write for Pithos.

Below is a very simple example:
```python
from pithos.plugin import PithosPlugin

class MyPlugin(PithosPlugin):
    preference = 'enable_myplugin'
    description = 'Does things'

    def on_prepare(self):
        if test_some_functionality():
            self.prepare_complete()
        else:
            self.prepare_complete(error='Functionality not found')

    def on_enable(self):
        print('loaded')
        
    def on_disable(self):
        print('unloaded')
```

<i>Please note that plugins that would allow users to download songs or store songs on disk for any reason will be rejected.</i>