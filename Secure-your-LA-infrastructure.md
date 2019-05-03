*Draft*

## Basic mesures

### Firewall

Allow basic input traffic 22/80/443 (tcp) from the outside. Restrict external access to `solr` web interface.

If you want to add restring the internal traffic is more complex. Initially you can open all ports between your VMs and internal IP address as a start while you discover which ports use each services and adapt it to your infrastructure.

### ufw

If you don't need a complicated firewall configuration you can use this [ansible ufw role](https://galaxy.ansible.com/weareinteractive/ufw) to fast configure the `iptables` in your machines.

## Other recommendations

Use `fail2ban` for prevent brute force in those services (http/s and ssh authentication). If you use wordpress in your node, also there is a good [fail2ban wordpress plugin](https://es.wordpress.org/plugins/wp-fail2ban/) that integrates well with `fail2ban`.

## Other resources

- [Basic Auth in your LA node without CAS](https://github.com/AtlasOfLivingAustralia/documentation/wiki/Basic-Auth-in-your-LA-node-without-CAS)
- [this ansell comment](https://github.com/AtlasOfLivingAustralia/biocache-store/issues/240#issuecomment-477782380) about a solr6 security issue