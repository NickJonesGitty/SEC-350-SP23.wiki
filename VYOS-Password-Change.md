## Change VYOS User Password

_i._ Enter **configuration mode** and run the following: 

- ```set system login user [username] authentication plaintext-password [password]``` 

_ii._ [username] and [password] are the respective _username_ and _password_ of the **current user**.

### Commit and Save: 

- ```commit```

- ```save```

_iv._ The password should be updated.