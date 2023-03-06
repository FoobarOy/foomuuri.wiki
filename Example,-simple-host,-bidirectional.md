# Example config for simple host, bidirectional

For bidirectional config you must list all outgoing traffic. A good starting point is:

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