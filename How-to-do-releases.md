##To build, see:
* [Building pybit ](https://github.com/nicholasdavidson/pybit/wiki/Building-pybit)

##To release:

* edit version in setup.py
* python setup.py sdist
* git tag -a pybit-[version number] -m "[your description here]"
* git push
* git push --tags

Then upload the tarball from /dist to the downloads section.