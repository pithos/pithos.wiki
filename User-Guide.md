Pithos is a native Pandora Radio client for Linux. With Pithos you can do most of the things you can do with the official Pandora clients like listen to your stations, rate songs, edit stations, create new stations, and more.

## Logging into your account

Pithos stores your Pandora password securely in your login keyring. If you set your account to auto login and you start Pithos without otherwise unlocking your login keyring you will see this or a similar dialog.

![unlock_keyring](https://github.com/pithos/pithos.github.io/blob/master/img/unlock_keyring.png) 

If you choose not to unlock your login keyring at that time Pithos will not have access to your stored password, will not be able to securely store your password and will proceed as though there is no password and will prompt you to re-sign into your account. Any passwords entered after which will not survive past that session.


The first time you run Pithos, or if you choose not to unlock your login keyring as explained above, the Preferences Dialog will open at which point you can enter the email account you used to sign up for your account and your password. You can also set the audio quality, proxies, or login with your Pandora One/Plus account and after you login enable or disable the Explicit Content Filter from this dialog. If you don't have a Pandora account you can click the "Create an account at pandora.com" link in the dialog to open pandora.com in your default browser and create an account. And then use your newly created account to login. 

![login](https://github.com/pithos/pithos.github.io/blob/master/img/login.png)

## Plugins

Pithos has several Plugins that can be used to enable optional features not available in the official clients.

![plugins](https://github.com/pithos/pithos.github.io/blob/master/img/plugins.png)

See the [Plugins](https://github.com/pithos/pithos/wiki/Plugins) wiki page for details on plugins.

## Main Menu

The main Pithos menu give you access to the Stations Dialog, Preferences Dialog, Keyboard Shortcuts, About Dialog and Quit.

![main_menu](https://github.com/pithos/pithos.github.io/blob/master/img/main_menu.png)

See the [Keybindings](https://github.com/pithos/pithos/wiki/Keybindings) wiki page for Keyboard Shortcuts. 

## Rating songs

You can rate or unrate songs in the playlist in the song's context menu.

![context_menu](https://github.com/pithos/pithos.github.io/blob/master/img/context_menu.png)

Ratings in Pithos work the same as they do in any other Pandora client.

- Love: (thumbs up rating) tells Pandora you like that song and to play it and songs like it more often on that particular station.

- Ban: (thumbs down rating) tells Pandora you dislike that song and not to play it ever again on that station.

- Tired: Don't play that song for a month on this or any other station.

Love, Unrated and Ban can be thought of as +1, 0, and -1. You can, for example, Ban a song and then Unrate or Love it to change the rating. Tired though is not really a rating. You can't "Un-tired" a song.

## Editing Stations

You can change the name of any station except the QuickMix or Thumbprint Radio stations (Not permitted by Pandora) by clicking it's name in the Stations Dialog and entering a new name or by selecting "Rename" in the station's context menu and again entering a new name. You can delete a station by selecting "Delete" in the station's context menu and "OK" in the confirmation dialog.

![stations_dialog](https://github.com/pithos/pithos.github.io/blob/master/img/stations_dialog.png)

## Creating Stations

Stations in Pandora start as based on a "seed" or "seeds". A seed is an artist, song or genre. Pandora does not allow more than one station with the same seed although a single station may have multiple seeds. So you can't have for example have two stations based on the same artist. That being said, you can create a new station in two ways.

You can either search for an artist, song or genre in the Station Search Dialog.

![station_search](https://github.com/pithos/pithos.github.io/blob/master/img/station_search.png)

Or you can create a new station from a song's context menu based on the song or the song's artist.

![new_station_context_menu](https://github.com/pithos/pithos.github.io/blob/master/img/new_station_context_menu.png)
  
## The FAQ's

Pithos is not affiliated with or endorsed by Pandora Media, Inc.  