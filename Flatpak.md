# Installing

```sh
# For the stable version:
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
flatpak install flathub io.github.Pithos

# For the development version:
flatpak install --from https://dl.tingping.se/flatpak/pithos.flatpakref

# You can then run it from the CLI:
flatpak run io.github.Pithos
# Update it with:
flatpak update io.github.Pithos

# Or you can run it graphically through your normal launcher (First use requires restart)
# and you can update it through Gnome Software.
```

## Known issues

- Proxy support needs to be tested and pacparser needs to be built.