## Default user (ubuntu)

You need some user that `ansible` will use to access to your server, by default `ubuntu`. It's recommended to use some passwordless `ssh` strategy (via `ssh-agent` or `ssh` keys without passwords).

### sudo

This user 'ubuntu' should have `sudo` passwordless permissions in your servers. Something like:

```
# cat /etc/sudoers.d/90-ubuntu
# User rules for ubuntu
ubuntu ALL=(ALL) NOPASSWD:ALL
```

### testing

You can check your access from your launch server with something like `ssh ubuntu@yourServer sudo ls /etc`.

### .ssh/config

You can configure `.ssh/config` to easy access to your server and subdomains. An example from "Wakanda" node:

```
Host bie.living-atlas.wk        biocache-ws.living-atlas.wk        biocache.living-atlas.wk   collectory.living-atlas.wk core.living-atlas.wk    images.living-atlas.wk     lists.living-atlas.wk      logger.living-atlas.wk     regions.living-atlas.wk    solr.living-atlas.wk
IdentityFile ~/.ssh/biodivatlas_nopass
user ubuntu

Host spatial.living-atlas.wk auth.living-atlas.wk
IdentityFile ~/.ssh/biodivatlas_nopass
user ubuntu

Host la-demo-1.gbif.wk 
HostName 10.20.20.117
#ProxyJump ubuntu@camaleon.gbif.wk:22
IdentityFile ~/.ssh/datos-gbif.pem
user ubuntu
```