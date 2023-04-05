# Configuration

## Configuration files

Foomuuri reads configuration files from `/etc/foomuuri/*.conf` in alphabetical
order, including all sub directories. Foomuuri also reads static configuration
from `/usr/share/foomuuri/*.conf` which can be overwritten in `/etc/foomuuri`.

Raw `nftables` rules can be written to `/etc/foomuuri/*.nft` and they will be
included to generated ruleset.

See [[best practices|Best-Practices]] for recommendations how to split
different sections to multiple configuration files.


## foomuuri

```
foomuuri {
  log_rate "1/second burst 3 packets"
  log_input yes
  log_output yes
  log_forward yes
  log_rpfilter yes
  log_invalid no
  log_smurfs no
  log_level "level info"
  default_zone public
  set_size 65535
  rpfilter yes
  counter no
  dbus_firewalld no
  recursion_limit 65535
  nft_bin nft
}
```


## zone

```
zone {
  fw
  public
}
```


## macro

```
macro {
  https       tcp 443; udp 443
  googlemeet  udp 3478 19302-19309; https
  ssh_rate    saddr_rate "5/minute"
  good_hosts  10.0.0.1 fd00:f00::1
  good_hosts  + 10.0.0.2 fd00:f00::2
}
```

All known macros can be listed with `foomuuri list macro` command.


## resolve

```
resolve {
  @foobar_fi  foobar.fi
}
```


## zone-zone

```
public-fw {
  dhcp-client
  ping
  ssh
  drop log
}
```


## template

```
template outgoing_services {
  dhcp-server
  domain
  https
  ntp
  ping
  ssh
}

fw-public {
  template outgoing_services
  reject log
}
```


## zonemap

```
zonemap {
  dipsec dzone public new_dzone vpn
  sipsec szone public new_szone vpn
}
```


## snat

```
snat {
  saddr 10.0.0.0/8 oifname eth0 masquerade
}
```


## dnat

```
dnat {
  daddr 10.0.0.1 http dnat to 10.0.0.2:8080
}
```
