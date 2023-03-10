# Configuration

## Configuration files

Foomuuri reads configuration files from `/etc/foomuuri/*.conf` in alphabetical order, including all sub directories. Foomuuri also reads static configuration from `/usr/share/foomuuri/*.conf` which can be overwritten in `/etc/foomuuri`.

Raw `nftables` rules can be written to `/etc/foomuuri/*.nft` and they will be included to generated ruleset.

See [[best practices|Best-Practices]] for recommendations how to split different sections to multiple configuration files.

## foomuuri
## zone
## macro
## resolve
## zone-zone
## template
## zonemap
## snat
## dnat
