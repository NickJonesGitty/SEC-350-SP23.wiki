_Though the date is set for EST, the specific log entry that may or may not be forwarded to a log server has no indication of the timezone or the year._

_This is how you change it across Linux systems._

---

## Ubuntu

Comment out a line in the rsyslog traditional format in the /etc/rsyslog.conf file.

Comment out the following line:

```$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat``` 

_**Save the file and restart rsyslog**_

---

## Rocky

Comment out a line in the rsyslog traditional format in the /etc/rsyslog.conf file.

Comment out the following line:
```module(load="builtin:omfile" Template="RSYSLOG_TraditionalFileFormat")```

_**Save the file and restart rsyslog**_

---

- **_Timezones should now be consistent through logging throughout the environment._**