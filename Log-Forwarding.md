Change your password to something memorable.

## Setting Up Auth Log Forwarding

In configuration mode run the following command: 

- ```set system syslog host 172.16.50.5 facility authpriv level info```

- ```Commit and save ```

## Testing

_i._ Initiate an **SSH** into the **VYOS machine** (fw1) and **fail your login**.

_ii._ Go to **log01** and **cd** to the following directory: ```/var/log/remote-syslog``` 

_iii._ _Run the following command:_ 

- ```tree .``` 

_iv._ This will _forward_ the directories and the _files_ within the directories.

_v._ Find the **.sshd** file, and log failures from the client should be in there