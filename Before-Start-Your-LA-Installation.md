## Domain or subdomains to use

You have to choose which domain and/or subdomain will use your LA platform, `like https://my-living-atlas.org`, etc, and how will look like your URLs. This depends on if you want to use subdomains:

- `https://collections.my-living-atlas.org`
- `https://records.my-living-atlas.org`
- `https://species.my-living-atlas.org`
- etc

or `/paths` like:

- `https://my-living-atlas.org/collections`
- `https://my-living-atlas.org/records`
- `https://my-living-atlas.org/species`
- etc

To take into account when configuring each module.

We have some test domain (`https://l-a.site`) to testing, demos, etc. If you need to use it for your demo,  just ask. The idea is to use a small subdomain for each national portal demo (`https://es.l-a.site`, `https://tz.l-a.site`).

## DNS

Configure your DNS for your domain and subdomains and your new servers IPS or:

## Not using a real or definitive domain?

If for some reason, you are not yet using your definitive domain, or the DNS it's not configured well, you can configure you [Host file](https://en.wikipedia.org/wiki/Hosts_(file)) instead. For instance, add entries in `/etc/hosts` on your computer for your servers:

```
123.123.123.123	spatial.livingatlas.org
123.123.123.124	demo.livingatlas.org
123.123.123.124	collectory.livingatlas.org
```

You should add this entries also in your`/etc/hosts` of your virtual servers so they can see each other, `demo` resolves `spatial` and vice-versa.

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

