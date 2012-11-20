# Package installation
Build the pybit Debian packages (see debian/README.source) and upload pybit-client and pybit-common packages to the prospective client. Install the two packages (use apt-get -f install to fix dependencies, if necessary). For Debian Squeeze, pybit-client needs python-requests which is available from squeeze-backports, so add backports to the apt sources of the client.

Current packages use debconf to ask about specific strings and set some Debian-based defaults.

debconf asks the user for details of:

* The clientid string for this client (must not be empty and needs to be unique for each client using any one RabbitMQ server).
* The location of the rabbitMQ server to receive build messages (can be omitted if not configured at this point but needs to be specified in `/etc/pybit/client/client.conf` and the client restarted or no builds will be started).
* The codename of the location to upload the built packages (must not be empty as the default for dput is typically to upload to ftp-master.debian.org). 

The maintainer scripts calculate default values for:

* The native architecture of this client (`dpkg-architecture -qDEB_BUILD_ARCH`) **e.g. i386**
* The distribution in use. (`dpkg-vendor --query vendor`) **e.g. Debian**

debconf also has some low priority questions, accessible using `dpkg-reconfigure pybit-client` to set:

* Whether lvm snapshots are in use.
* Whether to change the default buildd location of `/home/buildd/pybit`

Finally, there are also configuration settings in `/etc/pybit/client/client.conf` which provide more options. (Changes to this file will update the corresponding debconf values when `dpkg-reconfigure pybit-client` is run.)

```json
{
 "pkg_format": "deb",
 "port": "5672",
 "userid": "guest",
 "password": "guest",
 "vhost": "/",
 "dput": "-U",
}
```

**pkg_format** - used by each build client to screen out unsupported binary formats, e.g. Debian clients will check for _deb_ and RPM clients would check for _rpm_.

**port** - If your RabbitMQ server is configured to use a non-standard port, specify that here.

**userid** - If the RabbitMQ server uses authentication, specify the username here.

**password** - If the RabbitMQ server uses authentication, specify the password here.

**vhost** - If the RabbitMQ server uses a specific VHost, specify that here.

**dput** - options passed down to ```dput``` - see dput (1). The default is to stop dput writing .upload files.

## Configure the build tools
### Tools to be configured per client:

* sbuild/schroot
* dput

There is a test script (which needs some more work, [#7](https://github.com/nicholasdavidson/pybit/issues/7)) which can be used alongside a test schroot to run through the buildd commands and then do the upload. (What happens to that upload is dependent on the next step, it just sits in an `incoming` directory initially.)

Set up schroot to have a build chroot suitable for your test package and configure schroot to use the name specified to the buildd-test (by default: `pybit`). Check with `$ schroot -l`

Set up dput by editing `/etc/pybit/client/dput.cf` to provide a usable upload configuration.

