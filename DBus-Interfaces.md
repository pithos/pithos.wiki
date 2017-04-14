Pithos implements the complete MPRIS version 2.2 specification. Providing the Player, TrackList and Playlists interfaces.

In addition Pithos also offers a Pithos specific ExtensionPithosRatings interface that can be used to Love, Ban, UnRate and set Tired songs. The ExtensionPithosRatings interface is closely tied to the TrackList interface. Any song present in the TrackList interface can be rated by passing the song's mpris:trackid obtained from the song's metadata to the desired rating method. The current song's mpris:trackid can also be obtained from the Player interface. For convenience the ExtensionPithosRatings interface has a HasPithosExtension property that will always returns True. Clients can use this property to make sure the interface actually exists, as older version of Pithos may not have this interface.

## Standard MPRIS

Interface: ```org.mpris.MediaPlayer2.pithos```

Official spec: http://specifications.freedesktop.org/mpris-spec/latest/

I suggest the [pympris](https://github.com/wistful/pympris) module for easily using mpris: http://pympris.readthedocs.org/

## Pithos Specific MPRIS Extension ExtensionPithosRatings

Interface: ```org.mpris.MediaPlayer2.ExtensionPithosRatings```

### Methods

- LoveSong(TrackId) (o) -> nothing
- BanSong(TrackId) (o) -> nothing
- TiredSong(TrackId) (o) -> nothing
- UnRateSong(TrackId) (o) -> nothing

### Properties

- HasPithosExtension() () -> Boolean