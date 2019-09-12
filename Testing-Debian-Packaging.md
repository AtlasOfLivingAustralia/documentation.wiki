This page describes the testing of Debian packaging system of ALA modules.

## ALA Debianizer

We are using this template system for help in the generation of Debian Living Atlases debian packages:

- https://github.com/living-atlases/living-atlases-debianizer

## Testing branchs

We have published some work-in-progress ALA modules `debianized`:

- https://github.com/living-atlases/ala-collectory/tree/debian-package/debian
- https://github.com/living-atlases/image-service/tree/debian-package/debian

## Using demo repository

The above modules are build and tested via this demo repo (generated via `aptly`), and for now, dummy gpg key:

```
echo "deb https://demo.gbif.es/repo bionic main" > /etc/apt/sources.list.d/ala.list
apt-key adv --keyserver keyserver.ubuntu.com --recv-keys F697D8D2ADB9E24A
apt update
```

## Testing ala-collectory service

After configuring the previous demo repository you can in ubuntu xenial:

```
apt install ala-collectory
dpkg -L ala-collectory # to see the package contents.
# You should tune /etc/default/tomcat7 memory opts as ansible does
```

In bionic you should add xenial repositories as ala-install does (for install tomcat7 and similar dependencies).

## Testing ala-image service

For instance for ubuntu xenial:

```
# Add postgresql repos
echo "deb http://apt.postgresql.org/pub/repos/apt/ xenial-pgdg main" > /etc/apt/sources.list.d/postgresql.list 
apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 7FCC7D46ACCC4CF8
apt install ala-image
# You can check the service with:
service ala-image status
```

## Testing Removing
```
apt remove ala-image ala-collectory
```

## Usage in docker images

TODO: Add info of how to preseed db data, etc