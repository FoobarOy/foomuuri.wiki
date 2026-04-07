> [!IMPORTANT]
> Documentation is moved to [[https://foomuuri.foobar.fi/latest/|https://foomuuri.foobar.fi/latest/]].
> This wiki documentation is depreciated.

# Foomuuri

Foomuuri is a multizone bidirectional nftables firewall.

See [[host firewall|Host-Firewall]] or [[router firewall|Router-Firewall]]
for example configuration files.

[[Getting started|Getting-Started]] page contains quick instructions how to
install Foomuuri. Help is available via
[discussions](https://github.com/FoobarOy/foomuuri/discussions) and
IRC channel `#foomuuri` on Libera.Chat.


## Features

* Firewall [[zones|Configuration#zone]]
* [[Bidirectional|Host-Firewall#example-configuration-for-bidirectional]]
  firewalling for incoming, outgoing and forwarding traffic
* Suitable for all systems from personal [[laptop|Host-Firewall]] to
  [[corporate|Router-Firewall]] firewalls
* Rich rule language for flexible and complex [[rules|Rule]]
* Predefined list of
  [[services|https://github.com/FoobarOy/foomuuri/blob/main/etc/default.services.conf]]
  for simple rule writing
* Rule language supports [[macros|Configuration#macro]] and
  [[templates|Configuration#template]]
* IPv4 and IPv6 support with automatic rule [[splitting|Rule#saddr-daddr]]
  per protocol
* [[SNAT|Configuration#snat]], [[DNAT|Configuration#dnat]] and masquerading
  support
* [[Logging|Rule#logging]] and counting
* [[Rate|Rule#rate-limit]] limiting
* DNS hostname [[lookup|Configuration#iplist]] and IP-list support with dynamic
  IP address refreshing
* [[Country database|Configuration#iplist]] support aka geolocation
* [[Multiple ISP|Multiple-ISP]] support with internal network
  [[connectivity monitor|Monitor]]
* [[IPsec|Rule#sipsec-dipsec]] matching support
* Ability to [[map|Configuration#zonemap]] certain traffic to separate zones
* D-Bus API
* Firewalld emulation for NetworkManager's zone support
* Raw nftables [[rules|Rule#nft]] can be used
* Fresh design, written to use modern nftables's features


## Table of Contents

* [[Home|Home]]
* [[Getting Started|Getting-Started]]
* [[Host Firewall|Host-Firewall]]
* [[Router Firewall|Router-Firewall]]
* [[Configuration|Configuration]]
* [[Rule|Rule]]
* [[Connectivity Monitor|Monitor]]
* [[Multiple ISP|Multiple-ISP]]
* [[Best Practices / FAQ|Best-Practices]]
* [[ChangeLog|https://github.com/FoobarOy/foomuuri/blob/main/CHANGELOG.md]]
