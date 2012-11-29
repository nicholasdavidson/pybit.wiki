When hacking on PyBit, you probably want to be able to run a local instance of everything (server,db,client) on your machine, straight out of a git checkout. In that case, you will need the following packages:

```shell
debhelper docbook-xsl xsltproc po-debconf python python2.6 python-setuptools python-jsonpickle python-requests python-amqplib sbuild dput dpkg-dev python-requests subversion pbuilder libcrypt-ssleay-perl libjson-perl python-psycopg2 dbconfig-common libjson-perl ucf libjs-jquery libjs-jquery-form postgresql-client python-amqplib python-debian python-jsonpickle python-daemon python-pyinotify python-daemon reprepro
````

Servers:
```shell
rabbitmq-server postgresql apache2 libapache2-mod-wsgi
````

And don't have the packaged version of pybit installed, if you are running the git version directly, or it will all go horribly wrong :)