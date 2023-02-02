## Logging AuthPriv 

_i._ Add a line in the clients configuration file for Auth Priv. 

Configuration File Path: ```/etc/rsyslog.d/xxxx.conf```

_ii._ There should currently be one line: 

- ```user.notice @172.16.50.5```

_iii._ Edit this file and add the following line: 

- ```authpriv.* @172.16.50.5```

_iv._ Restart the rsyslog service.

## Testing

_i._ _Fail a SSH login one or two times_

_ii._ _These login failures will be logged. You can check this by cat`ing the .sshd file._