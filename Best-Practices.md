# Best Practices

## Configuration files

Foomuuri reads configuration files from `/etc/foomuuri/*.conf` in alphabetical
order, including all sub directories. Configuration can be written to single
or multiple files. Following is just a recommendation, not a rule:

* Simple configuration (less than 200 lines) in single
  `/etc/foomuuri/foomuuri.conf` file.
* Large configuration should be split to `/etc/foomuuri/foomuuri.conf`,
  `/etc/foomuuri/localhost.conf` , `/etc/foomuuri/public.conf` etc. files.
  * `foomuuri.conf` contains everything but zone-zone sections.
  * `localhost.conf` contains all xxx-localhost sections (or localhost-xxx).
  * `public.conf` contains all xxx-public sections (or public-xxx).
* Subdirectories can be used, for example
  `/etc/foomuuri/zones.d/localhost.conf`.
* Very large configuration could be split to multiple `localhost-public.conf`
  etc. files, containing only single zone-zone section per file.


## Zone names

Following zones names are recommended, but you can use whatever you want to.

### localhost

`localhost` is the zone name for the computer running Foomuuri, similar to
"localhost" in hostnames. If you decide to use some other name then you must
configure it in [[foomuuri { localhost_zone }|Configuration#foomuuri]] section.

### public

`public` is the default external network zone, similar to "internet". Basic
host firewall has only `localhost` and `public` zones. If you decide to use
some other name then you should also configure it in
[[foomuuri { dbus_zone }|Configuration#foomuuri]] section.

`public` is for use in public areas. You do not trust the other computers on
networks to not harm your computer.

### home

Similar to `public`, but for use in home areas. You mostly trust the other
computers on networks to not harm your computer.

### work

Similar to `public`, but for use in work areas. You mostly trust the other
computers on networks to not harm your computer.

### internal

`internal` is your internal network ("intranet") zone for router firewall
configurations. Remote connections from `public` should not be allowed to
`internal`.

### dmz

Demilitarized zone is publicly-accessible part of your internal network.
Only selected incoming connections should be accepted from `public` to `dmz`,
for example `https`.

### vpn

IPsec and similar VPN traffic.


## Proxy ARP

See [[discussions|https://github.com/FoobarOy/foomuuri/discussions/2]]
how to configure proxy ARP with Foomuuri using [[hooks|Configuration#hooks]].
