# Installing

```sh
# If this is your first time and do not have the gnome repo:
flatpak --user remote-add gnome https://sdk.gnome.org/gnome.flatpakrepo

flatpak --user remote-add tingping https://dl.tingping.se/flatpak/tingping.flatpakrepo
flatpak --user install tingping io.github.Pithos

# You can then run it from the CLI:
flatpak run io.github.Pithos
# Update it with:
flatpak --user update io.github.Pithos

# Or you can run it graphically through your normal launcher (First use requires restart)
# and you can update it through Gnome Software.
```

## Known issues

- AppIndicator support. See [pithos/pithos#300](https://github.com/pithos/pithos/issues/300)
- MediaKeys on non-Gnome. See [pithos/pithos#299](https://github.com/pithos/pithos/issues/299)
- Doesn't use system theme. See [flatpak/flatpak#114](https://github.com/flatpak/flatpak/issues/114)
- lastfm plugin does not have dependencies. (Easy Fix, TODO)
- ~~Cannot open URLs. Gtk needs to implement a Portal for this.~~ Fixed in Gtk 3.22
- Proxy support needs to be tested and pacparser needs to be built.