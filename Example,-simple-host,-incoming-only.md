# Example config for simple host, incoming only

The most simple config is:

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

