# Setting up a pybit client
## Using subversion and Debian

Build the pybit Debian packages (see debian/README.source) and upload pybit-client and pybit-common packages to the prospective client. Install the two packages (use `apt-get -f install` to fix dependencies, if necessary). For Debian Squeeze, pybit-client needs python-requests which is available from squeeze-backports, so add backports to the apt sources of the client.
## Configure the build tools
### Tools to be configured per client:

* sbuild/schroot
* dput
* pybit-client

There is a test script (which needs some more work, [#7](https://github.com/nicholasdavidson/pybit/issues/7)) which can be used alongside a test schroot to run through the buildd commands and then do the upload. (What happens to that upload is dependent on the next step, it just sits in an `incoming` directory initially.)

Set up schroot to have a build chroot suitable for your test package and configure schroot to use the name specified to the buildd-test (by default: `pybit`). Check with `$ schroot -l`

Set up dput by editing `/etc/pybit/client/dput.cf` to provide a usable upload configuration.

Edit `/etc/pybit/client/client.conf` for this specific buildd client.

1. Specify the idstring for this client
1. Specify the **native** architecture of this client. (cross-build support is pending [#4](https://github.com/nicholasdavidson/pybit/issues/4))
1. Specify if lvm is in use
1. Specify the **role** (for each suite, there should normally be only one master)
 1. the **master** role allows this client to build `Architecture: all` packages and `Architecture: any`
 1. the **slave** role confines the client to binary-only builds of `Architecture: any` packages.
1. Specify if the client should run in simulation mode which prints the commands it would run instead of executing the commands.
1. Specify a user-writable location for the VCS to write the source, for the .dsc to be generated and for the buildlogs to be written.
1. Specify the location of your pybit-web RESTful API. (not needed for the initial tests)
1. Specify any dput options, e.g. -U to not generate .upload files.


### Tools to be configured per setup:

* repository management, e.g. reprepro.
* pybit-web
