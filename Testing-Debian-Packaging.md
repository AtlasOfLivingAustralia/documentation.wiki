This page is a describing the testing of Debian packages in ALA.

## ALA Debianizer

We are using this template system for genetate Debian Living Atlases software packages:

- https://github.com/living-atlases/living-atlases-debianizer

## Testing branchs

- https://github.com/living-atlases/ala-collectory/tree/debian-package/debian
- https://github.com/living-atlases/image-service/tree/debian-package/debian

## Using demo repository

```
$ echo "deb https://demo.gbif.es/repo bionic main" > /etc/apt/sources.list.d/ala.list
$ apt-key adv --keyserver keyserver.ubuntu.com --recv-keys F697D8D2ADB9E24A
$ apt update
```

## Testing ala-collectory service

After configuring the demo repository you can:

```
apt install ala-collectory
# You can test this in xenial (using same bionic ala.list for now) and
# in bionic adding xenial repos as ala-install does (for tomcat7 dependency).
dpkg -L ala-collectory # to see the package contents.
# You should tune /etc/default/tomcat7 memory opts as ansible does
```

## Testing ala-image service

```
# Add postgresql repos
echo "deb http://apt.postgresql.org/pub/repos/apt/ xenial-pgdg main" /etc/apt/sources.list.d/postgresql.list 
apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 7FCC7D46ACCC4CF8
apt install ala-image
# You can check the service with:
service ala-image status
```