# Installing

```sh
# If this is your first time and do not have the gnome repo:
wget https://sdk.gnome.org/keys/gnome-sdk.gpg
flatpak --user remote-add --gpg-import=gnome-sdk.gpg gnome https://sdk.gnome.org/repo/
flatpak --user install gnome org.gnome.Platform 3.20

# Then add my repo and install Pithos:
wget https://dl.tingping.se/keys/tingping.gpg
flatpak --user remote-add --gpg-import=tingping.gpg tingping https://dl.tingping.se/flatpak/ 
flatpak --user install tingping io.github.Pithos
# The application should show up in your launcher, but you can also run:
flatpak run io.github.Pithos
# Update it with:
flatpak --user update io.github.Pithos
```

## Known issues

- AppIndicator support. Trivial but needs to be tested.
- Doesn't use system theme. See [flatpak/flatpak#114](https://github.com/flatpak/flatpak/issues/114)
- Path to tls certs is hardcoded, possibly an issue on some distros?
- lastfm plugin does not have dependencies. Builder seems pretty inflexible for non autotools projects. See [flatpak/flatpak#134](https://github.com/flatpak/flatpak/issues/134)
- Cannot open URLs; Gtk needs to implement a Portal for this.
- Proxy support needs to be tested and pacparser needs to be built.
 
# Building

```sh
git clone https://gist.github.com/7ad5dd5707fec8c166ff6cb0483a1ee7.git pithos-flatpak
cd pithos-flatpak
flatpak-builder --repo=./repo build io.github.Pithos.json
flatpak --user remote-add --no-gpg-verify pithos-local ./repo 
flatpak --user install pithos-local io.github.Pithos 
```