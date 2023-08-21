# Foomuuri

Foomuuri is a multizone bidirectional nftables firewall.

See [[host firewall|Host-Firewall]] or [[router firewall|Router-Firewall]]
for example configurations.

[Releases page](https://github.com/FoobarOy/foomuuri/releases/latest)
contains tarball and precompiled packages. Help is available via
[discussions](https://github.com/FoobarOy/foomuuri/discussions).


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
* DNS hostname [[lookup|Configuration#resolve]] support with dynamic IP
  address refreshing
* [[Multi-ISP|Best-Practices#multi-isp]] support with internal network
  connectivity [[monitor|Configuration#target]]
* [[Country database|Configuration#iplist]] support aka geolocation
* [[IPsec|Rule#sipsec-dipsec]] matching support
* Ability to [[map|Configuration#zonemap]] certain traffic to separate zones
* D-Bus API
* FirewallD emulation for NetworkManager's zone support
* Raw nftables [[rules|Rule#nft]] can be used
* Fresh design, written to use modern nftables's features


## Table of Contents

* [[Home|Home]]
* [[Getting Started|Getting-Started]]
* [[Host Firewall|Host-Firewall]]
* [[Router Firewall|Router-Firewall]]
* [[Configuration|Configuration]]
  * [[Rule|Rule]]
* [[Best Practices|Best-Practices]]
* [[ChangeLog|https://github.com/FoobarOy/foomuuri/blob/main/CHANGELOG.md]]
