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

*Please note that some plugin require external dependencies to function.*

## Journald Logging
- **Dependencies:** systemd and the systemd python bindings.
- **Default:** Enabled, verbose logging level.

The Journald Logging plugin allows you to set the systemd logging level of Pithos from warning, the lowest level to debug, the highest level or optionally disable systemd logging all together.

## Lastfm
- **Dependencies:** pylast (python3 version).
- **Default:*** disabled.

The Lastfm plugin allows you to scrobble songs and update the Now Playing on your Last.fm account. It must be activated with Last.fm.

## Mediakeys
- **Dependencies:** None on desktops that support DBus mediakey binding, otherwise keybinder3.
- **Default:** enabled.

The Mediakeys plugin allows Pithos to bind to the mediakeys.

## Mpris
- **Dependencies:** None, although it's of no use if your Desktop Environment does not have some form of MPRIS support.
- **Default:** enabled.

Pithos implements the full MPRIS version 2.2 specification it can be used to externally control Pithos.

see [DBus Interfaces](https://github.com/pithos/pithos/wiki/DBus-Interfaces)

## Notification Icon
- **Dependencies:** None, or optionally appindicator3 for appindicator support.
- **Default:** disabled.

A tray icon useful for hiding Pithos and controlling it in the absence of MPRIS support.

## Notify
- **Dependencies:** A desktop notification system.
- **Default:** disabled.

Native desktop notifications with player controls on notification systems that support them on song changes.

## Screensaver Pause
- **Dependencies:** None.
- **Default:** enabled.

Pauses playback when the screensaver is enabled and resumes it when the screensaver is disabled.

## 10 Band Equalizer
- **Dependencies:** None.
- **Default:** disabled.

A 10 band graphic audio equalizer.

## Auto Volume Normalization
- **Dependencies:** None.
- **Default:** disabled.

ReplayGain like volume normalization that evens out the apparent volume between songs.

## Inhibit Screensaver
- **Dependencies:** None.
- **Default:** disabled.

Inhibits the session from going idle while Pithos is playing.

## For developers 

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
        # At this point you will likely interact with self.window, which is a pithos.PithosWindow instance
        # which contains all of the state of the application. Arbitrary plugin data can be stored and
        # retrieved as a string in self.settings['data']. You'll have to read the source for more details.
        print('loaded')
        
    def on_disable(self):
        print('unloaded')
```

<i>Please note that plugins that would allow users to download songs or store songs on disk for any reason will be rejected.</i>