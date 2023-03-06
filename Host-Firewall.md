# Host Firewall

Following examples apply for:

* Your personal laptop
* Your personal workstation
* Corporate server behind [[router firewall|Router-Firewall]]
* Corporate server on cloud

## Example configuration for incoming only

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

Above example is the simplest possible firewall. It allows incoming
(public-fw) ping and SSH traffic, plus DHCP reply packets. All outgoing
(fw-public) traffic is accepted.


## Example configuration for bidirectional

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

## Example configuration for multi-zone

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
