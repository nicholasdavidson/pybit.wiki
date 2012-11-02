# Setting up a pybit client
## Using subversion and Debian

Build the pybit Debian packages (see debian/README.source) and upload pybit-client and pybit-common packages to the prospective client. Install the two packages (use `apt-get -f install` to fix dependencies, if necessary).
## Configure the build tools
### Tools to be configured per client:

* sbuild/schroot
* dput
* pybit-client

There is a test script (which needs some more work, [#7](https://github.com/nicholasdavidson/pybit/issues/7)) which can be used alongside a test schroot to run through the buildd commands and then do the upload. (What happens to that upload is dependent on the next step, it just sits in an `incoming` directory initially.)

Set up schroot to have a build chroot suitable for your test package and configure schroot to use the name specified to the buildd-test (by default: `pybit`). Check with `$ schroot -l`

### Tools to be configured per setup:

* repository management, e.g. reprepro.
* pybit-web
