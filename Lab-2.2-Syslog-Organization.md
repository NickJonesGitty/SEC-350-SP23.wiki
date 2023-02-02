## Reconfiguring Syslog

_**Make a custom "drop-in" configuration file for syslog**_

---

Default Configuration Change

_i._ The **four lines** we uncommented out last lab are used to provide **UDP Syslog reception and TCP Syslog reception**

_ii._ We must **re-comment** these lines.

## Custom Config

_i._ Create the **custom conf** file with the following contents:

[sec350 conf script](https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf)

_ii._ Make sure you create the file in the ```/etc/rsyslog.d/``` directory. Ex. "filename.conf"

_iii._ _**Restart the rsyslog service**_

## Testing Custom Config

_i._ Send a test message from one of our clients.

_ii._ _On the Client Run:_ 

- ```logger -t SEC350 Testing web01->log01 custom rsyslog configuration``` on web01.

_iii._ _On log01  Run:_

- ```ls -lR --color /var/log/remote-syslog/``` 

**A directory and corresponding file** should appear named after the client box. 

**Cat** the log file within the client directory to check if logging is working. 

- The custom configuration should be up and running


---

## Additional Journal Entries


[SSH Key Based Auth](https://github.com/NickJonesGitty/SEC-350-SP23/wiki/SSH-Key-Authentication)

[VYOS User Password Change](https://github.com/NickJonesGitty/SEC-350-SP23/wiki/VYOS-Password-Change)

[Logging Auth Priv with rsyslog](https://github.com/NickJonesGitty/SEC-350-SP23/wiki/Logging-Auth-Priv)

[Log Forwarding](https://github.com/NickJonesGitty/SEC-350-SP23/wiki/Log-Forwarding)