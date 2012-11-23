Pybit-watcher provides a watcher daemon to monitor a nominated directory for for Debian package uploads (*.changes), then runs the appropriate incoming rule on the configured reprepro repository. This allows pybit clients to upload without waiting for the packages to be processed by the archive.

The watcher does depend on python.

The JSON configuration file needs to be configured before it will process uploads. See the manpage for further instructions.