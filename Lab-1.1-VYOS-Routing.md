## Pre-Lab

 &nbsp; _i._ We need three network adapters. **Add another network adapter**. By default, there are two.

 &nbsp; _ii._ Network adapter 1 is our WAN network, Network adapter 2 is our DMZ network, and Network adapter 3 is our LAN network.

**Important!**

### Configure, command, commit, save, exit. Remember This!!!

 &nbsp; _i._ Jump to fw01

---

### _Setting the Hostname_

 &nbsp; _ii._ ```set system host-name fw1-nicholas. ```

### Configure, run command, commit, save, exit.

Update the hostname by exiting to the login page and logging in.

---

## Configuring Interfaces

_**Check the interfaces command:**_ ```show interfaces```

_**Important:**_ Make sure no interfaces are using or attempting DHCP connection

If they are... 

 &nbsp; _i._ Enter configure and run, 'delete interfaces ethernet eth# address dhcp' where # is the eth #(0,1,2...). Commit and then save these changes.

 &nbsp; _ii._ To add a description, configure, then run 'set interfaces ethernet eth# description DESCRIPTION', commit, and save. 

 &nbsp; _iii._ Set IP addresses of interfaces: ```set interfaces ethernet eth# address IPADDRESS/MASK```. 

 &nbsp; _iv._ Commit and save. 

 &nbsp; _v._ Repeat for all interfaces

_Confirm that this is all set properly by running_```show interfaces```

---

## Gateway and DNS Config

Set both the default gateway and DNS to 10.0.17.2 (SEC350-Gateway Firewall)

_**Set the default gateway**_ 

```configure```  

```set protocols static route 0.0.0.0/0 next-hop 10.0.17.2```

_**Set the DNS server:**_ 

```set system name-server 10.0.17.2```

### Commit and Save

_To test that everything is set up properly you should be able to ping google.com._

---

## NAT and DNS Forwarding

NAT forwarding allows for other machines going through the firewall using a different network to ping using IP addresses

To configure this run the following: 

```
configure
set nat source rule 10 description "NAT FROM DMZ to WAN"
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
```

### Commit and Save

To confirm: ```show nat source rule 10```

---

## DNS Forwarding 

_**Allows other machines to ping using the domain name.**_

```configure
set service DNS forwarding listen-address 172.16.50.2
set service DNS forwarding allow-from 172.16.50.0/29
set service DNS forwarding system
```

### Commit and Save

Confirm this worked by pinging google.com or some other domain from one of those machines on the network you forwarded.