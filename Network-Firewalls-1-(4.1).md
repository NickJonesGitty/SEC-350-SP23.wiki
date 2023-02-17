# Pre-Lab

- _Shut down_, then _manage_ traffic between the **LAN, DMZ, WAN, and MGMT** Networks. 

- We are walked through the configuration for **fw01**, and the corresponding commands. **FW-mgmt** will be configured on our own. 

## Firewall Zones creation

_i._ **Assign** Zone to **interface**:

```set zone-policy zone [ZONE_NAME] interface [INTERFACE_NAME]```

### Firewall Commands Pre-Rules

_i._ Lock down the firewall, by dropping **everything inbound**:

```set firewall name [ZONE_NAME_1]-to-[ZONE_NAME_2] default-action drop```

- **Commit and Save**

_ii._ Enable logging when a firewall rule is violated:

```set firewall name [ZONE_NAME_1]-to-[ZONE_NAME_2] enable-default-log```

_iii._ The above **two commands** need to be run for the **reverse zone** as well _(LAN-to-WAN would become WAN-to-LAN)_

### Assign Firewall to Zone

_i._ Command to do so:

```set zone-policy zone [ZONE_NAME_1] from [ZONE_NAME_2] firewall name [ZONE_NAME_2]-to-[ZONE_NAME_1]```

- **Commit and Save**

### Individual Firewall Rule creation

_i._ **Create a rule** using this command: (we used ACCEPT as our action. Always use ACCEPT now when creating rules.)

```set firewall name [FIREWALL_NAME] rule [RULE_NUMBER] action [DROP | REJECT | ACCEPT]```

_ii._ Add a **description**

```set firewall name [FIREWALL_NAME] rule [RULE_NUMBER] description "[DESCRIPTION]"```

_iii._ Set an IP address as the **source or destination**:

```set firewall name [FIREWALL_NAME] rule [RULE_NUMBER] **source/destination** address **address/addressRange/CIDR**```

_iv._ Set a **source/destination port**:

```set firewall name [FIREWALL_NAME] rule [RULE_NUMBER] **source/destination** port **port/portRange**```

_v._ Set a **protocol** for the firewall rule:

```set firewall name [FIREWALL_NAME] rule [RULE_NUMBER] protocol [PROTOCOL]```

_vi._ Allow all established connections through a firewall: 

```set firewall name [FIREWALL_NAME] rule [RULE_NUMBER] state established enable```

## Debugging Firewall Blocks

_i._ Run the following command to view the running logs file

```tail -f /var/log/messages```

Logs will show which firewall triggered, source and destination ports, and alert triggered. 