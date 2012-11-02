# Setting up a pybit client
## Using subversion and Debian

Build the pybit Debian packages (see debian/README.source) and upload pybit-client and pybit-common packages to the prospective client. Install the two packages (use `apt-get -f install` to fix dependencies, if necessary).
## Configure the build tools
### Tools to be configured per client:

* sbuild/schroot
* dput
* pybit-client

### Tools to be configured per setup:

* repository management, e.g. reprepro.
* pybit-web
