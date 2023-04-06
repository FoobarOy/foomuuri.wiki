# Router Firewall


## Example configuration for fw - public - internal

```
zone {
  fw
  public eth0
  internal eth1
}

snat {
  # Masquerade internal to public
  saddr 10.0.0.0/8 oifname eth0 masquerade
}

public-fw {
  drop log
}

internal-fw {
  reject log
}

fw-public {
  reject log
}

internal-public {
  reject log
}

public-internal {
  drop log
}

fw-internal {
  reject log
}
```


## Example configuration for fw - public - dmz - internal

```
zone {
  fw
  public eth0
  internal eth1
  dmz eth2
}

snat {
  # Masquerade internal to public
  saddr 10.0.0.0/8 oifname eth0 masquerade
}

public-fw {
  drop log
}

internal-fw {
  reject log
}

dmz-fw {
  reject log
}

fw-public {
  reject log
}

internal-public {
  reject log
}

dmz-public {
  reject log
}

public-internal {
  drop log
}

fw-internal {
  reject log
}

dmz-internal {
  reject log
}

fw-dmz {
  reject log
}

public-dmz {
  drop log
}

internal-dmz {
  reject log
}
```
