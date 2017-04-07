Pithos offers useful Command Line Arguments for the purpose of debugging. Pithos uses the python logging module, and provided your system uses the systemd init system, journald to log events. Systemd logging can be controlled via the Journald Logging plugin. When reporting an issue logs are of great value. If you post logs please remember to remove your Pandora credentials if they appear in the log. 

Command Line Arguments
-----------

```--verbose``` Show info level and higher logging messages. (the default level of the Journald Logging plugin)

```--debug``` Show all logging messages.

```--test``` Use a mock service instead of connecting to the real Pandora server.

```--version``` Show the Pithos version number.

```--last-logs``` Show the logs for Pithos since the last reboot as reported by the Journald Logging plugin.