# Getting Started

The easiest way to install Foomuuri is to use precompiled packages.


## Fedora, RHEL9

Precompiled RPM packages are available in
[[releases page|https://github.com/FoobarOy/foomuuri/releases/latest]].

```
# Install RPM packages
dnf install ./foomuuri-0.*.noarch.rpm ./foomuuri-firewalld-0.*.noarch.rpm

# Configure Foomuuri and verify it
$EDITOR /etc/foomuuri/foomuuri.conf
foomuuri check

# Disable and stop current firewall, for example:
systemctl disable firewalld.service
systemctl disable shorewall.service
systemctl disable shorewall6.service
systemctl disable shorewall-init.service
nft flush ruleset

# Enable and start Foomuuri
systemctl enable foomuuri.service
systemctl start foomuuri.service

# Check journal log for Foomuuri logging
journalctl --follow --dmesg
```


## Debian, Ubuntu

Precompiled deb packages are available in
[[releases page|https://github.com/FoobarOy/foomuuri/releases/latest]].

```
# Install deb packages
apt install ./foomuuri-0.*.deb ./foomuuri-firewalld-0.*.deb

# Configure Foomuuri and verify it
$EDITOR /etc/foomuuri/foomuuri.conf
foomuuri check

# Disable and stop current firewall, for example:
systemctl disable firewalld.service
systemctl disable shorewall.service
systemctl disable shorewall6.service
systemctl disable shorewall-init.service
nft flush ruleset

# Enable and start Foomuuri
systemctl enable foomuuri.service
systemctl start foomuuri.service

# Check journal log for Foomuuri logging
journalctl --follow --dmesg
```


## Source code

Source code tarball is available in
[[releases page|https://github.com/FoobarOy/foomuuri/releases/latest]].

Foomuuri depends on `nftables`, `python3-systemd`, `python3-dbus` and
`python3-gobject` (called `python3-gi` in some distributions). Install
these dependencies first.

```
# Untar source
tar xf foomuuri-0.??.tar.gz
cd foomuuri-0.??

# Install it to root filesystem
sudo make install DESTDIR=/
sudo systemctl daemon-reload

# Configure Foomuuri and verify it
$EDITOR /etc/foomuuri/foomuuri.conf
foomuuri check

# Disable and stop current firewall, for example:
systemctl disable firewalld.service
systemctl disable shorewall.service
systemctl disable shorewall6.service
systemctl disable shorewall-init.service
nft flush ruleset

# Enable and start Foomuuri
systemctl enable foomuuri.service
systemctl start foomuuri.service

# Check journal log for Foomuuri logging
journalctl --follow --dmesg
```
