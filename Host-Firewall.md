# Host Firewall

Following examples apply for:

* Your personal laptop
* Your personal workstation
* Corporate server behind [[router firewall|Router-Firewall]]
* Corporate server on cloud
* Any other system with only one network connection


## Example configuration for incoming only

```
zone {
  fw
  public
}

public-fw {
  dhcp-client
  ping
  ssh
  drop log
}

fw-public {
  accept
}
```

Above example is the simplest possible firewall. It allows incoming
(`public-fw`) traffic:

* DHCP reply packets to obtain a lease from external DHCP server
* Ping packets (no ping-flood protection)
* SSH
* Everything else is dropped and logged

All outgoing (`fw-public`) traffic is accepted. This is usually safe, but
more specific bidirectional firewall is safer.

Normally NetworkManager assigns network interfaces to zones via D-Bus and
Foomuuri's FirewallD emulation. Alternative is to specify network interface(s)
in `zone` section:

```
zone {
  fw
  public eth0 wlan0
}
```


## Example configuration for bidirectional

```
zone {
  fw
  public
}

public-fw {
  dhcp-client
  ping saddr_rate "5/second burst 20 packets"
  ssh saddr_rate "5/minute"
  drop log
}

fw-public {
  dhcp-server
  domain
  http
  https
  imap
  ntp
  ping
  smtp
  ssh
  reject log
}
```

This configuration allows incoming:

* DHCP reply packets
* Ping packets, except ping-flood
* SSH, up to 5 connections per minute per source IP
* Everything else is dropped and logged

Following outgoing traffic is allowed:

* DHCP request packets to obtain a lease
* DNS queries
* HTTP and HTTPS
* IMAP
* NTP
* Ping packets
* SMTP
* SSH
* Everything else is rejected and logged


## Example configuration for multi-zone

```
zone {
  fw
  public
  home
}

public-fw {
  dhcp-client
  ping saddr_rate "5/second burst 20 packets"
  ssh saddr_rate "5/minute"
  drop log
}

home-fw {
  dhcp-client
  lsdp
  mdns
  ping
  ssdb
  ssh
  drop log
}

template outgoing_services {
  dhcp-server
  domain
  http
  https
  imap
  ntp
  ping
  smtp
  ssh
}

fw-public {
  template outgoing_services
  reject log
}

fw-home {
  template outgoing_services
  googlemeet
  igmp
  ipp
  mdns
  ssdp
  reject log
}
```

This is similar to bidirectional example, except there are two outgoing
zones:

* `public` is the default untrusted connection. Use NetworkManager to
  assign network interface to `public` zone when you're connecting to
  untrusted Wi-Fi network, for example in a cafe.
* `home` is trusted connection. Again use NetworkManager to select `home`
  zone when you're in a safe place, like at your home or office.

This example also shows you how to use `template` to avoid listing
same basic services in `fw-pubilc` and in `fw-home`.
