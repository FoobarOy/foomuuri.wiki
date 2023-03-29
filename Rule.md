# Rule

Each line in configuration section is a single rule. Long line can be split
to multiple lines by adding `\` to end of line. Single rule contains optional
matching part and statement part.

## tcp, udp, icmp, icmpv6, igmp, esp

Matches TCP / UDP / etc. traffic. This matcher must be followed by port
number, for example `tcp 443` matches TCP traffic on port 443 (https).

## sport, dport

Matches source / destination port, followed by port number. `dport` matcher is
usually optional: `tcp 443` is equal to `tcp dport 443`.

Port number can be:

* Single number `443`
* Multiple numbers `80 443`, matching 80 or 443
* Range `8880-9000`
* Range and number `80 443 8880-9000`
* Negative number `-443`, matching all but 443
* Multiple negative numbers `-80 -443`, matching all but 80 or 443

## saddr, daddr

Matches source / destination IPv4 or IPv6 address.

Address can be

* Single IPv4 address `10.0.0.1`
* Single IPv6 address `fd00:f00::1`
* Address with netmask `10.0.0.0/8` or `fd00:f00::/32`
* Interval `10.0.0.10-10.0.0.20` or `fd00:f00::10-fd00:f00::20`
* Multiple addresses `10.0.0.1 10.0.0.10-10.0.0.20 fd00:f00::/32`. 
  You can list both IPv4 and IPv6 addresses in same rule.
* Negative address `-10.0.0.1` or `-fd00:f00::1`, meaning all other
  addresses.
* Multiple negative addresses `-10.0.0.1 -fd00:f00::1`

This matcher is usually combined with `tcp port` matcher to allow
traffic from specific source IP only, `tcp 443 saddr 10.0.0.1`,
or to specific destination IP.

## oifname, iifname

## ipv4, ipv6

## multicast, broadcast

## src_ipsec, dst_ipsec

## accept, drop, reject, return

## masquerade, snat to, dnat to

## counter

## log

## global_rate

## saddr_rate, saddr_rate_mask, saddr_rate_name

## daddr_rate, daddr_rate_mask, daddr_rate_name

## uid, gid

## szone, dzone, new_szone, new_dzone

## helper

## mss

## template

## nft
