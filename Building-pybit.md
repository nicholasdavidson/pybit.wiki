# Local test builds

To prepare local test builds directly from git (without using an existing tag or creating a new tag), use the setuptools.py to create a tarball.

    $ python setup.py sdist
## Builing local Debian packages

The sdist target is folded into a debian/rules command (to help pybit build itself) and a few sanity checks and clean operations. Replace the command to `setup.py` with a call to debian/rules (as described in debian/README.source):

    $ fakeroot debian/rules sdist-orig
    $ debuild -uc -us

You may also want to see "How to do releases" 
* [How to do releases ](https://github.com/nicholasdavidson/pybit/wiki/How-to-do-releases)