## Access to your Servers

### Default user (ubuntu)

You need some user that `ansible` will use to access to your server, by default `ubuntu`. It's recommended to use some passwordless `ssh` strategy (`ssh` keys without passwords or better using `ssh-agent`).

#### sudo

This user 'ubuntu' should have `sudo` passwordless permissions in your servers. Something like:

```
# cat /etc/sudoers.d/90-ubuntu
# User rules for ubuntu
ubuntu ALL=(ALL) NOPASSWD:ALL
```

#### testing

You can check your access from your launch server with something like `ssh ubuntu@yourServer sudo ls /etc`.

#### .ssh/config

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

### hosts & hostsnames

If you using real DNS domains and/or subdomains check that your VMs has correct hostnames, and can are reachable between them.

If not, you will have to configure your [/etc/hosts](https://en.wikipedia.org/wiki/Hosts_(file)) in your local machine, and in your test VMs with the test hostname and address, like:

```
88.99.95.59   tanbif.or.tz collectory.tanbif.or.tz records.tanbif.or.tz biocache.tanbif.or.tz images.tanbif.or.tz lists.tanbif.or.tz regions.tanbif.or.tz spatial.tanbif.or.tz auth.tanbif.or.tz 
```

### Cassandra hostname

Verify that the cassandra VM hostname match the hostname you will selected for biocache-db in your ansible inventory to prevent [cassandra start failures](https://github.com/AtlasOfLivingAustralia/documentation/wiki/Troubleshooting#cassandra-does-not-start).

## Sorl limits

Edit your future solr server and set in `/etc/security/limits.conf` some correct limits like:
```
solr hard nofile 65535
solr soft nofile 65535
solr hard nproc 65535
solr soft nproc 65535
```

