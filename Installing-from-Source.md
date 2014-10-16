Getting Source
==============

The latest source can be downloaded by either git or by downloading an archive:

```sh
git clone https://github.com/pithos/pithos.git
# Or
curl -O https://github.com/pithos/pithos/archive/master.tar.gz
tar -xf master.tar.gz
```

Getting Dependencies
====================

Package names vary by distro and Debian specifically breaks projects down into
multiple packages and often renames them.

Debian (Ubuntu)
---------------

TODO

Fedora
------

```sh
sudo yum install python3-setuptools python3-dbus python3-gobject python3-pylast \
  gstreamer1 gstreamer1-plugins-good gstreamer1-plugins-bad gtk3 \
  libnotify keybinder3 # These two are optional
```

Installing
==========

By default pithos installs into */usr*. Custom prefixes require modifications.  
**Note**: Remove any copies installed by a package manager before installing from source.

```sh
sudo ./setup.py install
```