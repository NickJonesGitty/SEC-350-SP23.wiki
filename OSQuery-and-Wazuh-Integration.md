## Pre-Lab

- **OSQuery** is an **Open source** tool that allows you to make **logical SQL queries** about a device.

- Possible Commands: system information, users, root users, os version.

- OSQuery can be integrated with many **other logging systems**. Today we will use OSQuery with **Wazuh**. 

- Using OSQuery with Wazuh to enhance our logging efficiency on WEB01

## Prior To Installation

**Set a firewall rule**  (_rule 999_) on **DMZ-to-WAN**, to allow **all traffic through**. We need to reach the internet to install the required files:

```Set the action to accept```

```Set the source IP address to be the web server```

**Update Yum**, and **install the yum-utils** package. _Yum-utils are required_ for the installation of OSQuery.

```yum update```

```yum install yum-utils```


## OSQuery Installation

_Download OSQuery_ by running the following set of commands used to **curl the package**, _then add and enable the OSQuery repository_

```curl -L https://pkg.osquery.io/rpm/GPG | sudo tee /etc/pki/rpm-gpg/RPM-GPG-KEY-osquery```

```sudo yum-config-manager --add-repo https://pkg.osquery.io/rpm/osquery-s3-rpm.repo```

```sudo yum-config-manager --enable osquery-s3-rpm-repo```

```sudo yum install osquery```

Re-Lock down our firewall by **deleting rule 999** on **DMZ-to-WAN**. Deleting this rule will lock down the firewall and will secure your network once more.

## Basic OSQuery Configuration

Use the default configuration file for OSQuery provided by making a copy with the proper filename for an OSQuery config file,

```cp /opt/osquery/share/osquery/osquery.example.conf /etc/osquery/osquery.conf```

**Do not yet start or enable the service.** We must turn on OSQuery on **Wazuh through the GUI.**

### Enabling OSQuery for Wazuh

From your Wazuh Dashboard go to Wazuh | Settings | Modules.

Under Threat Detection and Response **enable** Osquery

Now we need to enable OSQuery on the agent (web01).

In "/var/ossec/etc/ossec.conf" edit the OSQuery section to look like the following,
  
```<!-- Osquery integration -->
  <wodle name="osquery">
    <disabled>no</disabled>
    <run_daemon>yes</run_daemon>
    <bin_path>/usr/bin</bin_path>
    <log_path>/var/log/osquery/osqueryd.results.log</log_path>
    <config_path>/etc/osquery/osquery.conf</config_path>
    <add_labels>no</add_labels>
  </wodle>```


After this has been updated you can restart the wazuh-agent service and you should then see OSQuery logs appear on Wazuh.