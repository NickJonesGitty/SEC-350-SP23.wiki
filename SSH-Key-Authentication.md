# Host Machine

On the host machine (the one you intend to SSH into other hosts from) 

_i._ Create your **public/private RSA key pair** by running the following:

- ```ssh-keygen```

_ii._ NO manual file destination

_iii._ NO passphrase

_iv._ _Your key will be generated_

### Copying the key to other hosts

_i._ Copy the created ssh public key to the client: 

- ```ssh-copy-id [username]@[host-ip]``` 

_ii._ Upon prompt, respond 'yes' and enter the password of the user on that host.

_iii._ Executing an SSH session from the parent box to the host box without a password is now possible. 