## Pre-Lab

Wazuh is an **open-source ELK-based SIEM**. Wazuh includes several key features such as log management, intrusion detection, file integrity monitoring, vulnerability assessment, and security incident response. Today, we will be going through the installation, configuration, and usage of wazuh. 

**_Disable syslog_** logging for **both FW01 and web01**

### Boxes to implement:

-  **WKS01** - Windows machine placed on LAN

- **FW-MGMT** - Firewall used to separate MGMT network from LAN network.

- **MGMT02** - Windows Server placed on MGMT 

- **Wazuh** - Ubuntu **server** placed on MGMT. Logging node. 

### Base Configs:

**FW-MGMT**

- Network adapter 1 = LAN, Network Adapter 2 = MGMT.

- Eth0 = LAN-172.16.150.3/24, ETH1 = MGMT-172.16.200.2/28

- Gateway and DNS = 172.16.150.2

**MGMT02**

- IP Address: 172.16.200.11, Netmask: 255.255.255.240 

- Gateway: 172.16.200.2

- DNS: 172.16.200.2

## Setup RIP on FW1 and FW-MGMT

### FW01

_Turn RIP on for eth2:_

```set protocols rip interface eth2```

_Share routes to the DMZ:_

```set protocols rip network 172.16.50.0/29```

### FW-MGMT

```set protocols rip interface eth0```

**Share routes** to the management network

```set protocols rip network '172.16.200.0/28'```

### FW01 NAT for MGMT

```set nat source rule 20 description 'NAT FROM MGMT to WAN'```

```set nat source rule 20 outbound-interface 'eth0' ```

```set nat source rule 20 source address '172.16.200.0/28' ```

```set nat source rule 20 translation address 'masquerade' ```

**FW-MGMT DNS Forwarding**

```set service dns forwarding allow-from '172.16.200.0/28'```

```set service dns forwarding listen-address '172.16.200.2'```

```set service dns forwarding system```

### Wazuh Box

Hardwiring - Network Adapter 1 = MGMT

_**Use Netplan file to configure IP, Gateway, Subnet, and DNS**_

- **IP:** 172.16.200.10/28

- **Gateway:** 172.16.200.2

- **DNS:** 172.16.200.2

## Wazuh Server

On the new Wazuh machine, run the following command to install wazuh:

```curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a```

A default username and password will be provided. Use these credentials to log into the webserver on wazuh. 

### Agent Setup

Go to the Agents tab in the Wazuh GUI

Find the agents tab, and deploy a new agent. Use these configs: 

- Redhat/CentoS 

- CentOS 6 or higher  

- x86_64, 172.16.200.10
 
- linux

_i._ Copy the command provided and run it on WEB01 (or any other agents). This will deploy the wazuh agent on the host. 

_ii._ Install, eanlbe and start wazuh-agnet. 

_iii._ The deployed agent should now be showing up within the Wazuh GUI as an active agent. 