_This TechJournal covers any syslog-related content in lab 1.1. Rsyslog will be deployed on log01, and will have the capability to receive logs from web01 and rw01.This Journal covers syslog installation, configuration, and_

## Syslog Installation

_**Install Syslog**_ on your Linux machine: 

```sudo yum install rsyslog```

- **Confirm or say yes to the prompts asked when installing Syslog.**

- _**Enable and start rsyslog**_

## Firewall Configuration

_i._ We need to make a few configuration changes in our firewall to set up syslog logging. 

_ii._ **Allow port 514 for both TCP and UDP:** 

```sudo firewall-cmd --permanent --add-port 514/tcp``` 

_iii._ Open **514** for **UDP** as well. 

_iv._ After both ports have been opened, reload the firewall: 

```sudo firewall-cmd --reload```

_v._ Confirm these ports were opened: 

```sudo firewall-cmd --list-all``` 

**Both UDP** and **TCP 514** should appear

## Syslog Configuration

The Syslog config file is located at /etc/rsyslog.conf

Uncommenting four lines:

```module(load="imudp") & ```input(type="imudp" port="514")``` 

Restart the service

```systemctl restart rsyslog```

To check that rsyslog is working properly, run the following command:

```netstat -tupan | grep 514``` 

This should display TCP, TCP6, UDP, and UDP6 all with port 514.

## Syslog Client Setup

Install Syslog on the client. The client may be a different OS, so use the corresponding install method.

Enable and start the rsyslog service.

Create the following file, '/etc/rsyslog.d/sec350.conf'

In this file add the following, 'user.notice @172.16.50.5'

After that has been saved restart rsyslog on the client.

On the client you can send a message to the server by running, 'logger -t test TESTFROMWEB01TOLOG01' TESTFROMWEB01TOLOG01 = the message that will be sent.

To view the message you need to go to the machine hosting the server and run, 'tail -f /var/log/messages'
