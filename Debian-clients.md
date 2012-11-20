# Package installation
Build the pybit Debian packages (see debian/README.source) and upload pybit-client and pybit-common packages to the prospective client. Install the two packages (use apt-get -f install to fix dependencies, if necessary). For Debian Squeeze, pybit-client needs python-requests which is available from squeeze-backports, so add backports to the apt sources of the client.

Current packages use debconf to ask about specific strings and set some Debian-based defaults.

debconf handles the configuration of:
1. The clientid string for this client
1. The native architecture of this client
1. The location of the rabbitMQ server to receive build messages
1. The codename of the location to upload the built packages

## Configure the build tools
### Tools to be configured per client:

* sbuild/schroot
* dput

There is a test script (which needs some more work, [#7](https://github.com/nicholasdavidson/pybit/issues/7)) which can be used alongside a test schroot to run through the buildd commands and then do the upload. (What happens to that upload is dependent on the next step, it just sits in an `incoming` directory initially.)

Set up schroot to have a build chroot suitable for your test package and configure schroot to use the name specified to the buildd-test (by default: `pybit`). Check with `$ schroot -l`

Set up dput by editing `/etc/pybit/client/dput.cf` to provide a usable upload configuration.

