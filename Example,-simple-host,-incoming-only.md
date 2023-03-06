# Example config for simple host, incoming only

The most simple config is:

    zone {
      fw
      public
    }

    public-fw {
      dhcp-client
      ping saddr_rate "5/second burst 20 packets"
      ssh
      drop log
    }

    fw-public {
      accept
    }

