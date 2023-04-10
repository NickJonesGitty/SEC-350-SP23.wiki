## Pre Lab
- Research and Deploy A VPN solution for a sysadmin
- Deploy it to edge01
- Employ new firewall rules and zones to enable the VPN to connect to MGMT02.
- I am utilizing Wireguard VPN.


## Setup Wireguard & Traveler

**_i._** **Install wireguard** on Traveler. Use **chrome** to do this, use the **windows** installer. 

**_ii._** Open the **Wireguard GUI**, and **create a _blank tunnel_.** Click _"Add Tunnel"_ then _"Add empty tunnel"_  

**_iii._** **Record the _public key_** of the tunnel.

## Edge01 

### Configure Edge01 with a Wireguard interface, and create key-pairs.

**_i._** Set the **IP and subnet** of the Wireguard interface: ```set interfaces wireguard wg0 address '10.0.99.1/24'```

**_ii._** Adding **Traveler as a peer** using hostname and IP: ```set interfaces wireguard wge peer traveler-chris allowed-ips '10.0.99.100/32'```

**_iii._** **Specify the IP and subnet** for our peer: ```set interfaces wireguard wg0 peer traveler-nicholas public-key **TRAVELER-PUB-KEY**```

**_iv._** Set the **wg0 Wireguard Port Number**: ```set interfaces wireguard wg0 port '51820'```

**_v._** Generate a **private and public key pair** for the interface: ```run generate pki wireguard key-pair install interface wg0```

_**Record the key provided! You Will need it!**_

```commit```

```save```

## Configuring Wireguard Tunnel 

Return to the blank tunnel you created in step 1, and using the information gathered, configure it as such:

```
[Interface]
ListenPort = 51820
PrivateKey = **public key from creation of empty tunnel**
Address = 10.0.99.100


[Peer]
PublicKey = **Peer Public Key**
AllowedIPs = 10.0.99.1/32, 172.16.200.0/28
Endpoint = 10.0.17.114:51820
```

**Save, and activate the tunnel.**

## Firewall Configuration

### Edge01

_**i.**_ Create a new zone named "Wireguard". 

**_ii._** Configure this new zone to use interface wg0

**_iii._** Create the following firewall configuration for a new Wireguard-to-LAN zone. 

```
default-action drop
enable-default-log
rule 12 {
    action accept
    destination {
        address 172.16.200.11
    }
    source {
        address 10.0.99.100
    }
}
```
**Set the Wireguard-to-LAN zone policy.**

```set zone-policy zone LAN from WGD firewall name Wireguard-to-LAN```

Configure LAN-to-Wireguard with the following configuration:

```
default-action drop
enable-default-log
rule 988 {
    action accept
    state {
        established enable
    }
}
```

**Assign the zone-policy between Wireguard and LAN:**

```set zone-policy zone WGD from LAN firewall name LAN-to-WGD```

```Commit and Save```

### FW-MGMT

Configure LAN-to-MGMT to have the following rule:
```
rule 12 {
    action accept
    destination {
        address 172.16.200.11
        port 3389
    }
    protocol tcp
    source {
        address 10.0.99.100
    }
}
```

Connect to the Wireguard Tunnel via Traveler, and attempt an RDP to mgmt02 via its IP (172.16.200.11). The RDP session should be successful. 
```Commit and Save```