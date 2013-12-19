Pithos comes with two dbus interfaces. The MPRIS one is not Pithos specific and does have most commonly used functionality. The Pithos specific one exists for legacy reason but also has some functionality not implemented by MPRIS yet such as Love/Ban songs.

## MPRIS

Interface: ```org.mpris.MediaPlayer2.pithos```

Official spec: http://specifications.freedesktop.org/mpris-spec/latest/

I suggest the [pympris](https://github.com/wistful/pympris) module for easily using mpris: http://pympris.readthedocs.org/

## Pithos

Interface: ```net.kevinmehall.Pithos```

### Methods

- BanCurrentSong()
- GetCurrentSong() -> Dict of {String, Variant}
- IsPlaying() -> Boolean
- LoveCurrentSong()
- PlayPause()
- Preset()
- SkipSong()
- TiredCurrentSong()

### Signals

- PlayStateChanged (Boolean)
- SongChanged (Dict of {String, Variant})